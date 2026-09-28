# Full-Stack CI/CD Application

A full-stack application organised into frontend, backend and Nginx services, with Docker-based packaging and Jenkins CI/CD automation.

## Architecture

- frontend/ — client application
- backend/ — server-side application
- nginx/ — reverse-proxy configuration
- docker-compose.yml — local multi-service orchestration
- Dockerfile — container build definition
- Jenkinsfile — automated CI/CD workflow

## CI/CD workflow

1. Source changes are pushed to GitHub.
2. Jenkins builds the application and creates an updated Docker image.
3. The image is pushed to the configured Docker registry.
4. Docker Compose runs the frontend, backend and proxy services together.

## Local development

Install Nodemon globally if it is not already available:

    npm install -g nodemon

Install the root development dependencies:

    npm install concurrently --save-dev

Install frontend dependencies if required:

    cd frontend
    npm install

Return to the project root and start the frontend and backend together:

    npm start

## Technology stack

- JavaScript and Node.js
- Docker and Docker Compose
- Nginx
- Jenkins
