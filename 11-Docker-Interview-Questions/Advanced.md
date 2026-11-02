# Docker Advanced Interview Questions

### 1. Explain Docker Architecture.
Docker uses a client-server architecture consisting of Docker CLI, Docker daemon, APIs, images, containers, and registries.

### 2. What is Docker Daemon?
The Docker daemon manages Docker objects such as images, containers, networks, and volumes.

### 3. What is BuildKit?
BuildKit is Docker's modern build engine that improves build performance and flexibility.

### 4. What is Docker Swarm?
Docker Swarm is Docker's native container orchestration solution.

### 5. What is an Overlay Network?
An overlay network connects containers across multiple Docker hosts.

### 6. What is a Health Check?
A health check determines whether an application inside a container is functioning correctly.

### 7. What is Container Isolation?
Containers use Linux namespaces and cgroups to provide process isolation and resource management.

### 8. What are Linux namespaces?
Namespaces isolate resources such as processes, networking, and mount points.

### 9. What are cgroups?
Control groups limit and monitor resource usage such as CPU and memory.

### 10. How do you reduce Docker image size?
- Use lightweight base images.
- Use multi-stage builds.
- Remove unnecessary packages.
- Use `.dockerignore`.
- Optimize Dockerfile layers.

### 11. How do you secure Docker containers?
- Run as a non-root user.
- Use trusted images.
- Avoid storing secrets in images.
- Apply resource limits.
- Keep images updated.

### 12. What is a Docker Content Trust?
A feature that helps verify image publisher authenticity using digital signatures.

### 13. What is the difference between COPY and ADD?
- COPY copies files and directories.
- ADD also supports remote URLs and automatic extraction of local tar archives.

### 14. What is a read-only container?
A container whose root filesystem is mounted read-only.

```bash
docker run --read-only nginx
```

### 15. What is Docker resource limitation?

```bash
docker run -d --memory=512m --cpus=1 nginx
```

It limits the container's memory and CPU resources.