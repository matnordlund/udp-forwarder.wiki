When you access the `/api` endpoint of the UDP forwarder, it returns a JSON object containing real-time statistics about the forwarded logs and connected clients. Below is a detailed breakdown of the JSON output:

## JSON Output Structure

```json
{
  "clients": [
    {
      "ip": "192.168.0.2",
      "average_logs_per_second": 314,
      "total_messages": 18854
    },
    {
      "ip": "192.168.0.254",
      "average_logs_per_second": 33,
      "total_messages": 2014
    },
    {
      "ip": "192.168.0.3",
      "average_logs_per_second": 0,
      "total_messages": 11
    }
  ],
  "total_logs_per_second": 347,
  "total_logs_per_hour": 20879,
  "forward_ip": "10.223.11.12",
  "listen_port": 514,
  "remote_port": 514,
  "http_port": 8514,
  "num_clients": 3
}
```

### Breakdown of the JSON Fields

1. **clients**: An array containing information about each connected client that is sending logs.
   - Each client object has the following properties:
     - **ip**: The IP address of the client.
     - **average_logs_per_second**: The average number of log messages received from this client per second.
     - **total_messages**: The total number of log messages sent by this client the last hour.

   **Example Client Data**:
   ```json
   {
     "ip": "192.168.0.2",
     "average_logs_per_second": 314,
     "total_messages": 18854
   }
   ```

2. **total_logs_per_second**: The total number of log messages being received per second from all clients combined.

3. **total_logs_per_hour**: The total number of log messages received in the last hour.

4. **forward_ip**: The IP address of the destination where logs are being forwarded.

5. **listen_port**: The UDP port on which the forwarder is listening for incoming log messages.

6. **remote_port**: The UDP port to which logs are being forwarded.

7. **http_port**: The port on which the HTTP stats server is running.

8. **num_clients**: The total number of unique clients currently connected to the forwarder.

### Example Interpretation

Using the provided JSON output as an example, we can interpret the following:

- There are **3 clients** currently connected to the forwarder.
- The client at IP address **192.168.0.2** is sending an average of **314 logs per second**, with a total of **18,854 messages** sent the last hour.
- The client at IP address **192.168.0.254** is sending an average of **33 logs per second**, totaling **2,014 messages** sent the last hour.
- The client at IP address **192.168.0.3** has sent a total of **11 messages** sent the last hour but is currently not sending any logs (average is **0**).
- The forwarder is receiving a total of **347 logs per second** from all clients combined and has recorded **20,879 logs** in the last hour.
- Logs are being forwarded to **10.223.11.12**, and the forwarder is listening on UDP port **514**.

This JSON output provides crucial real-time insights into the performance and activity of the UDP forwarder and the connected clients, allowing for effective monitoring and troubleshooting.