# DevOps Product

A Flask API with a full CI/CD pipeline.

## What's built
- Flask REST API (`/health`, `/items`)
- Docker and docker-compose
- GitHub Actions CI: runs tests, builds and pushes the image to Docker Hub

## Run locally
    docker compose up --build

Then open http://localhost:5000/health