# Docker Learning Notes

Personal notes while learning Docker (and eventually Kubernetes).

## Writing a Dockerfile

1. Create a file named `Dockerfile` in the project root (in VS Code, no extension).
2. `FROM node` (or `java`, or any existing base image) — sets the base image to build on top of.
3. `WORKDIR /app` — tells Docker where subsequent commands should actually run inside the container/image. All following instructions execute relative to this directory.
4. `COPY package.json /app` — copies the dependency manifest into the image first (before the rest of the source code).
5. `RUN npm install` — installs dependencies **inside the image** at build time.
6. `COPY . ./` — copies the rest of the project files from the host into the image.
   - **Good practice:** use `COPY . ./` instead of `COPY . /app`, so it copies relative to the `WORKDIR` already set, rather than hardcoding the path again.
7. `EXPOSE 4200` — Docker containers are isolated with their own internal network, so we need to explicitly declare which port the app listens on inside the container.
8. `CMD ["node", "server.js"]` (or equivalent start command) — this only runs when the **container starts**, not when the image is built.

### Example Dockerfile
```dockerfile
FROM node
WORKDIR /app
COPY package.json /app
RUN npm install
COPY . ./
EXPOSE 4200
CMD ["node", "server.js"]
```

## Important Concepts

- **Rebuilding after changes:** If you change your code after building an image, you must rebuild it — the new build gets a completely new image ID.
- **Layer-based architecture:** Docker builds images in layers (one per instruction). On rebuild, Docker reuses cached layers for instructions that haven't changed, which speeds up the build significantly.
  - However, once **one layer changes**, every layer **after** it is re-executed (cache is invalidated from that point onward). This is why `COPY package.json` + `RUN npm install` are placed *before* `COPY . ./` — dependencies don't get reinstalled every time source code changes, only when `package.json` itself changes.

## Common Commands

```bash
# Build an image from the Dockerfile in the current directory
docker build -t my-app .

# Run a container, mapping local port 3000 to the container's exposed port 4200
# -p = publish  →  -p <local_port>:<container_port>
docker run -p 3000:4200 my-app

# List running containers
docker ps

# Stop a running container (by name or ID)
docker stop <container_name_or_id>

# List all containers, including stopped ones
docker ps -a
```

## Kubernetes

*(notes to be added as learning progresses)*
