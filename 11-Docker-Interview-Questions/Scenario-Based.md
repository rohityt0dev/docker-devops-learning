# Docker Scenario-Based Interview Questions

### 1. Your container exits immediately after starting. How do you fix it?

**Answer:**
- Check container logs.
- Check the exit code.
- Verify CMD and ENTRYPOINT.
- Ensure the main application process stays running.

```bash
docker logs container-name
docker inspect container-name
```

### 2. Your application needs a database. How do you connect them?

**Answer:**
- Create a Docker network.
- Run application and database containers on the same network.
- Use the database container or service name as the hostname.

### 3. You need to preserve database data after container removal. What do you do?

**Answer:**
Use a Docker named volume.

```bash
docker volume create db-data
```

### 4. Your Docker image is too large. How do you reduce it?

**Answer:**
- Use lightweight base images.
- Use multi-stage builds.
- Remove unnecessary dependencies.
- Optimize build layers.

### 5. Your application is accessible inside the container but not from outside. What do you check?

**Answer:**
- Verify application listening address.
- Check port mapping.
- Check host firewall and cloud security rules.

```bash
docker run -d -p 8080:80 nginx
```

### 6. You need to run multiple containers together. What do you use?

**Answer:**
Use Docker Compose.

```bash
docker compose up -d
```

### 7. Your container consumes too much memory. What do you do?

**Answer:**
Monitor resource usage and apply limits.

```bash
docker stats
docker run -d --memory=512m nginx
```

### 8. You need to update an application without changing its source code. What can you do?

**Answer:**
Build and tag a new image version, then recreate the container using the updated image.

### 9. Your application container cannot resolve the database hostname. What do you check?

**Answer:**
- Verify both services share a network.
- Check the database service name.
- Inspect Docker network configuration.

### 10. You want to make your container more secure. What do you do?

**Answer:**
- Run as a non-root user.
- Use trusted and updated images.
- Avoid exposing unnecessary ports.
- Store secrets securely.
- Apply CPU and memory limits.