# Microservices Web App

A React and Express coursework app with MongoDB persistence, a Docker Compose setup and Jenkins deployment automation.

## Architecture

```mermaid
flowchart LR
    Browser[Browser] -->|Compose app on port 5001| Express
    Browser -.->|Optional proxy| Nginx
    Nginx -.->|Serve static frontend| Frontend
    Nginx -.->|Proxy API requests| Express
    subgraph App[Compose app container]
        Frontend[React build]
        Express[Node.js and Express API]
        Express -->|Serve static assets| Frontend
    end
    Express -->|Internal Compose network| Mongo[(MongoDB)]
```

The default Compose setup builds React into the application image. Express serves the frontend and API on the same port. The repository also includes an Nginx configuration for a separate proxy deployment. Nginx is outside the default Compose configuration. If you use that configuration, check the upstream address and whether your Express routes need the `/api` prefix preserved.

## Jenkins pipeline

| Stage | Action |
|---|---|
| Build Docker Image | Builds the image defined in Docker Compose. |
| Push to Docker Hub | Uses Jenkins credentials to sign in and push the configured image tag. |
| Deploy Updated App | Stops the Compose stack, pulls the image and starts the stack again on the Jenkins target. |

Configure the Jenkins agent with the Docker Compose plugin, a provisioned `backend/.env` in the workspace, and `DOCKER_REGISTRY_CREDS` set to the Jenkins credential ID for Docker Hub. The pipeline runs from the checkout root.

## Run locally

Install Docker with the Compose plugin. Copy the example environment file, set a fresh JWT secret and start the stack.

```bash
cp backend/.env.example backend/.env
# Set JWT_SECRET in backend/.env, for example with a value from openssl rand -hex 32.
docker compose up --build -d
docker compose ps
curl -fsS http://localhost:5001/api/health
```

Open http://localhost:5001. Compose supplies the internal MongoDB URL, app port and frontend origin. The backend environment file supplies the JWT secret at runtime, and `.dockerignore` keeps environment files out of the image.

| Setting in `backend/.env.example` | Purpose |
|---|---|
| `MONGO_URI` | MongoDB connection string. Compose sets its service URL and keeps MongoDB on the internal network. |
| `JWT_SECRET` | Secret used to sign authentication tokens. Generate a fresh value. |
| `PORT` | Express port. Compose uses port 5001. |
| `FRONTEND_URL` | Browser origin used by the backend. Compose sets it for local use. |

Stop containers with `docker compose down`. The named MongoDB volume preserves local records.

## Scope

This is coursework for local development. Before running on a shared host, review dependency audit findings, TLS and the Jenkins deployment downtime.
