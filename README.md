# jenkins-cicd-pipeline

Declarative Jenkins pipeline: build Docker image, push to registry, deploy to Kubernetes.

## Pipeline stages
- Checkout
- Build
- Test (placeholder)
- Docker push (placeholder)
- Deploy to Kubernetes

## Usage
- Configure Jenkins with Docker, Kubernetes credentials, and a Kubernetes context.
- Update registry/repo names in `Jenkinsfile`.
