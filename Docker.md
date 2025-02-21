 
#### 📌 Docker Cleanup Commands  

| Command | Description |
|---------|-------------|
| `docker builder prune -a` | Remove all build cache |
| `docker image prune -a` | Delete all unused images |
| `docker rmi <IMAGE_ID>` | Remove a specific image |
| `docker container prune` | Delete all stopped containers |
| `docker system prune -a --volumes` | Remove everything (images, containers, volumes) |

