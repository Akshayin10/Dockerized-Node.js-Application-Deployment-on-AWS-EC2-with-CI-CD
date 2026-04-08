# Node Docker AWS App

A simple Dockerized Node.js application with a Jenkins-based CI/CD pipeline intended for deployment on AWS.

## Project Overview

- `app.js`: Express application serving a basic response on port `3000`.
- `Dockerfile`: Builds a Docker image for the Node.js app using Node 18.
- `Jenkinsfile`: Example pipeline that clones the repo, builds and tags a Docker image, pushes it to Docker Hub, and deploys the container.
- `package.json`: Node.js metadata and dependencies.

## Prerequisites

- Node.js 18+ and npm
- Docker
- Jenkins with Docker access
- Docker Hub account
- AWS EC2 instance or other environment to run Docker containers

## Run Locally

1. Install dependencies:
   ```bash
   npm install
   ```

2. Start the app:
   ```bash
   npm start
   ```

3. Open your browser at `http://localhost:3000`

## Build and Run with Docker

1. Build the Docker image:
   ```bash
   docker build -t node-docker-aws-app .
   ```

2. Run the container:
   ```bash
   docker run -p 3000:3000 --name node-docker-aws-app node-docker-aws-app
   ```

3. Visit `http://localhost:3000`

## Jenkins CI/CD Notes

The provided `Jenkinsfile` includes stages for:

- cloning the Git repository
- building the Docker image
- tagging the image for Docker Hub
- pushing the image to Docker Hub
- deploying the container

### Configuration

- Update `DOCKER_IMAGE` in `Jenkinsfile` with your Docker Hub repository.
- Create Jenkins credentials named `dockerhub-credentials` with your Docker Hub username and password.
- Ensure Jenkins can run Docker commands on the build agent.

## AWS Deployment

This repository does not include AWS-specific infrastructure code, but the intended flow is:

1. Push the Docker image to Docker Hub.
2. Pull and run the image on an AWS EC2 instance with Docker installed.
3. Expose port `3000` and verify the app.

## Project Structure

- `app.js` - Node.js application entry point
- `package.json` - project dependencies and start script
- `Dockerfile` - Docker image definition
- `Jenkinsfile` - CI/CD pipeline definition

## Notes

- The app listens on port `3000`.
- Replace placeholders in `Jenkinsfile` with your actual repository and Docker Hub details.
- Use this repository as a starting point for a Docker + AWS + Jenkins workflow.
