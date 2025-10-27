To **delete everything** related to your FastAPI Docker app (containers, images, volumes, networks), you can run the following commands safely **from your terminal**:

---

### 🧹 **Delete all containers** (running or stopped):

```bash
docker rm -f $(docker ps -aq)
```

### 🧹 **Delete all images**:

```bash
docker rmi -f $(docker images -aq)
```

### 🧹 **Delete all volumes** (optional):

```bash
docker volume rm $(docker volume ls -q)
```

### 🧹 **Delete all networks** (optional, avoid default ones):

```bash
docker network rm $(docker network ls | grep -v "bridge\|host\|none" | awk '{print $1}')
```

---

### 🚨 WARNING

These commands will **delete all Docker resources** on your machine. If you only want to delete the FastAPI app resources, you can filter like this:

---

### ✅ Delete only FastAPI containers & images:

```bash
# Remove containers that use secure-fastapi image
docker ps -a --filter ancestor=secure-fastapi -q | xargs -r docker rm

# Remove the image
docker rmi secure-fastapi:latest
```

Let me know which scope you want: **just FastAPI**, or **everything Docker-related**.
