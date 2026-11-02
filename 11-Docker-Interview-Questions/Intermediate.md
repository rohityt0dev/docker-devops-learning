# Docker Intermediate Interview Questions

### 1. What is Docker Compose?
A tool used to define and manage multi-container applications using YAML files.

### 2. What is Docker networking?
It allows containers to communicate with each other and external networks.

### 3. What are Docker network types?
- Bridge
- Host
- None
- Overlay
- Macvlan

### 4. What is a Docker volume?
A volume stores persistent data outside a container's writable layer.

### 5. What is a bind mount?
A bind mount connects a host directory or file to a container.

### 6. Difference between volume and bind mount?
- Volume: Managed by Docker.
- Bind mount: Uses a specific host filesystem path.

### 7. What is EXPOSE in Dockerfile?
It documents the port an application is intended to use. It does not publish the port.

### 8. Difference between CMD and ENTRYPOINT?
- CMD provides default command or arguments.
- ENTRYPOINT configures the main executable.

### 9. What is Docker Registry?
A service that stores and distributes Docker images.

### 10. What is a multi-stage build?
A Dockerfile technique that uses multiple build stages to create smaller final images.

### 11. How do you view container logs?

```bash
docker logs container-name
```

### 12. How do you enter a running container?

```bash
docker exec -it container-name bash
```

Use `sh` if Bash is unavailable.

### 13. How do you inspect a container?

```bash
docker inspect container-name
```

### 14. What is a Docker layer?
Each filesystem-changing build instruction can create a reusable image layer.

### 15. What is Docker Compose down?

```bash
docker compose down
```

It stops and removes project containers and networks.