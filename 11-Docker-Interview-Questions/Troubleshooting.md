# Docker Troubleshooting Interview Questions

### 1. Container exits immediately. What do you check?
Check logs, exit code, and the container's main process.

```bash
docker logs container-name
docker inspect container-name
```

### 2. Container cannot access the internet. What do you check?
Check Docker networking, DNS, firewall rules, and host connectivity.

```bash
docker network ls
docker network inspect bridge
```

### 3. Application is not accessible from a browser. What do you check?
Check port mapping and application listening ports.

```bash
docker port container-name
docker ps
```

### 4. Container is running but application is not responding. What do you do?
Check logs, health status, application configuration, and listening ports.

### 5. Docker image build fails. How do you troubleshoot?

```bash
docker build --no-cache -t my-app .
```

Check Dockerfile instructions, build context, and dependencies.

### 6. Container has insufficient disk space. What do you check?

```bash
docker system df
docker system prune
```

### 7. Container cannot communicate with another container. What do you check?
Verify that both containers share a suitable network.

```bash
docker network inspect app-network
```

### 8. Database data disappears after container removal. Why?
Data may have been stored in the container's writable layer instead of a persistent volume.

### 9. Port is already allocated. How do you fix it?
Use another available host port or stop the process using the conflicting port.

### 10. How do you check container resource usage?

```bash
docker stats
```