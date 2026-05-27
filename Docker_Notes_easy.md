# Docker Notes - Easy to Understand

## What is Docker?

Docker is a tool that lets you package your application and everything it needs (code, libraries, dependencies) into a single unit called a **container**. Think of it like a shipping container—you pack your app once, and it runs the same way on anyone's computer.

**Why Docker?**
- **Consistency**: Code works the same on your laptop, your colleague's machine, and in production
- **Easy deployment**: Ship containers instead of dealing with dependency issues
- **Isolation**: Each container is independent and doesn't interfere with others
- **Efficiency**: Containers are lightweight compared to virtual machines

---

## Key Concepts

### 1. **Container**
A lightweight, standalone package that includes:
- Your application code
- Runtime (Python, Node.js, Java, etc.)
- Dependencies and libraries
- Environment variables

Think of it as a mini-computer running just your app.

### 2. **Image**
A blueprint or template for creating containers. An image is like a snapshot that contains:
- Base operating system (Alpine, Ubuntu, etc.)
- Software you need installed
- Your application files
- Configuration details

**Image → Container** is like **Recipe → Cooked Meal**

### 3. **Dockerfile**
A text file with instructions to build an image. It's like a recipe that tells Docker how to create your image.

**Example Dockerfile:**
```dockerfile
FROM python:3.9

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["python", "app.py"]
```

What each line means:
- `FROM`: Start with a base image
- `WORKDIR`: Set the working directory inside the container
- `COPY`: Copy files from your computer into the container
- `RUN`: Execute a command (like installing packages)
- `CMD`: The default command to run when the container starts

### 4. **Docker Registry (Docker Hub)**
A repository where pre-built images are stored. Think of it like GitHub but for Docker images. You can pull (download) images from Docker Hub to use them.

**Example:**
```bash
docker pull ubuntu
```

---

## Basic Docker Commands

### Building Images

**Build an image from a Dockerfile:**
```bash
docker build -t myapp:1.0 .
```
- `-t` = tag (name) for your image
- `.` = look for Dockerfile in current directory

### Running Containers

**Start a container from an image:**
```bash
docker run -d --name mycontainer myapp:1.0
```
- `-d` = run in the background
- `--name` = give your container a name
- `myapp:1.0` = the image to use

**Interactive container (see output):**
```bash
docker run -it python:3.9 bash
```
- `-i` = interactive
- `-t` = allocate a terminal
- `bash` = open a bash shell

### Checking Containers

**See running containers:**
```bash
docker ps
```

**See all containers (including stopped ones):**
```bash
docker ps -a
```

**See all images:**
```bash
docker images
```

### Stopping & Removing

**Stop a container:**
```bash
docker stop mycontainer
```

**Remove a container:**
```bash
docker rm mycontainer
```

**Remove an image:**
```bash
docker rmi myapp:1.0
```

### Viewing Logs

**See what your container is doing:**
```bash
docker logs mycontainer
```

**Follow logs in real-time:**
```bash
docker logs -f mycontainer
```

---

## Practical Example: Simple Web App

Let's create a simple Python Flask app in Docker.

### Step 1: Create your app

**app.py:**
```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def hello():
    return 'Hello from Docker!'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**requirements.txt:**
```
Flask==2.0.1
```

### Step 2: Create a Dockerfile

```dockerfile
FROM python:3.9

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY app.py .

CMD ["python", "app.py"]
```

### Step 3: Build the image

```bash
docker build -t my-flask-app .
```

### Step 4: Run the container

```bash
docker run -p 5000:5000 my-flask-app
```

Now visit `http://localhost:5000` in your browser and see your containerized app!

---

## Port Mapping

When you run a container, you need to map ports from your computer to the container.

```bash
docker run -p 8080:5000 myapp
```

This means:
- `8080` = port on your computer
- `5000` = port inside the container

So traffic to `localhost:8080` goes to port 5000 inside the container.

---

## Docker Compose (Multiple Containers)

For apps with multiple services (like a web app + database), use Docker Compose.

**docker-compose.yml:**
```yaml
version: '3'

services:
  web:
    build: .
    ports:
      - "5000:5000"
    depends_on:
      - db
  
  db:
    image: postgres:13
    environment:
      POSTGRES_PASSWORD: secret
```

**Run everything:**
```bash
docker-compose up
```

**Stop everything:**
```bash
docker-compose down
```

---

## Environment Variables

Pass configuration to your container without changing code.

```bash
docker run -e DATABASE_URL="postgres://..." -e DEBUG=True myapp
```

Or in docker-compose.yml:
```yaml
services:
  web:
    environment:
      DATABASE_URL: postgres://...
      DEBUG: "True"
```

---

## Volumes (Persistent Data)

By default, data inside containers is lost when they stop. Volumes store data persistently.

**Mount a folder:**
```bash
docker run -v /home/user/data:/app/data myapp
```

This means:
- `/home/user/data` = folder on your computer
- `/app/data` = folder inside the container

Data in `/app/data` gets saved to your computer.

---

## Common Workflow

1. **Write your code** → Create files like app.py

2. **Create Dockerfile** → Define how to build your image

3. **Build image** → `docker build -t myapp .`

4. **Run container** → `docker run -p 8080:5000 myapp`

5. **Test** → Visit `localhost:8080` and check if it works

6. **Debug** → Use `docker logs myapp` to see errors

7. **Push to registry** → Share your image on Docker Hub

---

## Useful Tips

### 1. Use .dockerignore
Like .gitignore but for Docker. Exclude files you don't need:
```
.git
node_modules
.env
```

### 2. Use Alpine for smaller images
Instead of `FROM ubuntu`, use:
```dockerfile
FROM python:3.9-alpine
```

Alpine images are much smaller (~50MB vs 500MB).

### 3. Layer caching
Docker caches each line in a Dockerfile. Order matters:
```dockerfile
COPY requirements.txt .     # This line changes less often
RUN pip install -r requirements.txt

COPY app.py .              # This line changes more often
```

Put stable stuff first, changing stuff later.

### 4. Clean up space
```bash
docker system prune        # Remove unused containers and images
```

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Container stops immediately | Check logs: `docker logs myapp` |
| Port already in use | Change port mapping: `docker run -p 9000:5000 myapp` |
| Container can't reach database | Use `docker-compose` or ensure network is set up |
| Image too large | Use Alpine base image, delete unnecessary files |
| "No such file" error | Check paths in Dockerfile, use `COPY` not `cp` |

---

## Quick Reference

```bash
# Build & Run
docker build -t myapp .
docker run -p 8080:5000 myapp

# Check status
docker ps
docker logs myapp

# Clean up
docker stop myapp
docker rm myapp
docker rmi myapp

# Docker Compose
docker-compose up
docker-compose down
```

---

## Learning Resources

- **Official docs**: docker.com/docs
- **Docker Hub**: hub.docker.com (free public images)
- **Play with Docker**: play-with-docker.com (practice online)

---

Good luck with Docker! Start small, build simple containers first, and gradually level up. Happy containerizing! 🐳
