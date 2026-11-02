# Docker Beginner Interview Questions

### 1. What is Docker?
Docker is a containerization platform used to build, package, and run applications in containers.

### 2. What is a container?
A container is an isolated environment that runs an application and its dependencies.

### 3. What is a Docker image?
A Docker image is a read-only template used to create containers.

### 4. What is a Dockerfile?
A Dockerfile contains instructions to build a Docker image.

### 5. What is Docker Hub?
Docker Hub is a registry used to store and share Docker images.

### 6. What is the difference between an image and a container?
- Image: Application template.
- Container: Running instance of an image.

### 7. What is Docker Engine?
Docker Engine is the core technology used to build and run containers.

### 8. What is the difference between Docker and a virtual machine?
- Docker containers share the host OS kernel.
- Virtual machines run their own guest operating systems.

### 9. How do you check running containers?

```bash
docker ps
```

### 10. How do you download an image?

```bash
docker pull nginx
```

### 11. How do you run a container?

```bash
docker run -d --name web nginx
```

### 12. How do you stop a container?

```bash
docker stop web
```

### 13. How do you remove a container?

```bash
docker rm web
```

### 14. How do you list images?

```bash
docker images
```

### 15. What is port mapping?

Port mapping connects a host port to a container port.

```bash
docker run -d -p 8080:80 nginx
```