This guide provides step-by-step instructions to set up the `udp_forwarder` to forward logs from Clavister NetWall firewalls to the Clavister Cloud Log & Analytics service using Docker.

```mermaid
graph TD
    A[Clavister NetWall 1] -->|Syslog| B(UDP Forwarder)
    A2[Clavister NetWall 2] -->|Syslog| B(UDP Forwarder)
    A3[Clavister NetWall 3] -->|Syslog| B(UDP Forwarder)
    B -.->|Syslog via IKEv2 VPN Tunnel| C[Clavister Cloud Log Receiver]

    subgraph Docker Container
        B
    end
```

## Step 1: Clone the Repository

Clone the repository containing the `Dockerfile` for the `udp_forwarder`.

```bash
git clone https://github.com/matnordlund/udp-forwarder.git
cd udp-forwarder
```

## Step 2: Build the Docker Image

In the directory where the `Dockerfile` is located, build the Docker image. Replace `<image name>` with a name of your choice, such as `cloud-forwarder`.

```bash
docker build -t cloud-forwarder .
```

## Step 3: Create Configuration Files

You need to create two configuration files: `config.ini` for the `udp_forwarder` and `swanctl.conf` for StrongSwan.

### Example `config.ini`

Create a file named `config.ini` with the following content:

```ini
listen_port=514
remote_port=514
http_port=8514
forward_ip=10.223.11.12
```

### Example `swanctl.conf`

Create a file named `swanctl.conf` with the following content:

```conf
connections {
    sase_logging_tunnel {
        remote_addrs = logging01.sase.eu
        version = 2
        proposals = aes256-sha256-ecp384
        mobike = no
        fragmentation = yes

        local {
            auth = psk
            id = %any
        }
        remote {
            auth = psk
            id = %any
        }

        children {
            sase_logging_net {
                local_ts = 10.223.11.1/32
                remote_ts = 10.223.11.12/32
                esp_proposals = aes256-sha256
                rekey_time = 1h
                start_action = trap
            }
        }
        dpd_delay = 30s
        rekey_time = 8h
    }
}

secrets {
    ike-sase_logging_tunnel {
        secret = HEX-PSK
    }
}
```

> **Note:** Ensure that the `remote_ts` IP and `forward_ip` in `config.ini` are the same.

## Step 4: Place Configuration Files

Place the `config.ini` and `swanctl.conf` files in a directory on your host machine. For this example, create a `data` directory:

```bash
mkdir -p data
mv config.ini data/
mv swanctl.conf data/
```
## Step 5: Start the Docker Container

### Steap 5.1 Using `docker compose`

#### Step 5.1.1: Create `docker-compose.yaml`

Create a `docker-compose.yaml` file with the following content:

```yaml
version: '3.8'
services:
  cloud_forwarder:
    image: cloud-forwarder      # The name of the Docker image you built
    container_name: cloud_forwarder
    privileged: true
    ports:
      - "514:514/udp"         # Expose UDP port 514 on the host to the container
      - "8514:8514/tcp"       # Expose HTTP stats port 8514 on the host to the container
    volumes:
      - ./data/config.ini:/data/config.ini  
      - ./data/swanctl.conf:/etc/swanctl/swanctl.conf  
    restart: unless-stopped   # Automatically restart the container unless stopped manually
```

#### Step 5.1.2: Start the Docker Container

In the directory where your `docker-compose.yaml` file is located, run the following command to start the container:

```bash
docker-compose up -d
```
### Step 5.2: Using Docker CLI

Alternatively, you can start the container directly using the Docker CLI without Docker Compose. First, run the following command:

```bash
docker run -d \
  --name cloud_forwarder \
  --privileged \
  -p 514:514/udp \
  -p 8514:8514/tcp \
  -v $(pwd)/data/config.ini:/data/config.ini \
  -v $(pwd)/data/swanctl.conf:/etc/swanctl/swanctl.conf \
  cloud-forwarder
```

## Step 6: Verify the Setup

1. Check the status of the container to ensure it's running:

   ```bash
   docker ps
   ```

2. You can access the HTTP stats via a web browser or curl:

   ```bash
   curl http://localhost:8514
   ```

## Conclusion

You should now have the `udp_forwarder` set up to forward logs from Clavister NetWall firewalls to the Clavister Cloud Log & Analytics service. If you need to troubleshoot, check the logs of the Docker container with:

```bash
docker logs cloud_forwarder
```

Feel free to reach out if you have any further questions!
```
