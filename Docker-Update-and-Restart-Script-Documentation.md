## Overview

This script automates the process of updating a Docker container to the latest version by pulling the latest code from a Git repository, rebuilding the Docker image, and restarting the services.

## Prerequisites

- Ensure you have Git and Docker installed on your machine.
- You should have a Docker Compose file (`docker-compose.yml`) in your project directory.
- Your Dockerfile must be set up to create the desired image.

## Script Usage

1. **Save the Script**: 
   - Copy the script provided below into a file named `update_and_restart.sh`.

   ```bash
   #!/bin/bash

   # Pull the latest changes from the main branch
   git pull origin main

   # Build the Docker image with the tag 'cloud-forwarder'
   docker build -t cloud-forwarder .

   # Restart the services using Docker Compose, removing any orphaned containers
   docker compose up -d --remove-orphans

   # Remove old and unused Docker images to free up space
   docker image prune -f
   ```

2. **Make the Script Executable**: 
   - Run the following command in your terminal to give the script executable permissions:
     ```bash
     chmod +x update_and_restart.sh
     ```

3. **Run the Script**: 
   - Execute the script by running:
     ```bash
     ./update_and_restart.sh
     ```

## What the Script Does

- **Pull Latest Changes**: Fetches the latest code from the `main` branch of your Git repository.
- **Build Docker Image**: Creates or updates the Docker image tagged as `cloud-forwarder`.
- **Restart Services**: Uses Docker Compose to restart the containerized services in detached mode, cleaning up any orphaned containers.
- **Clean Up Old Images**: Frees up disk space by removing unused Docker images.

## Notes

- Ensure you are in the correct directory where your Dockerfile and `docker-compose.yml` are located before running the script.
- Review the output messages after running the script for any errors or important information.