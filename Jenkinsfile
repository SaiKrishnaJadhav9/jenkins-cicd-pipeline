pipeline {
  agent any
  environment {
    IMAGE = "your-docker-registry/demo-api:${env.BUILD_NUMBER}"
    KUBECONFIG = credentials('kubeconfig-cred-id')
  }
  stages {
    stage('Checkout') { steps { checkout scm } }
    stage('Build') { steps { sh 'docker build -t $IMAGE ./app' } }
    stage('Test')  { steps { sh 'echo "Run unit tests here"' } }
    stage('Push')  { steps { sh 'echo "docker login && docker push $IMAGE"' } }
    stage('Deploy'){ steps { sh 'kubectl apply -f kubernetes/deploy.yaml' } }
  }
}
