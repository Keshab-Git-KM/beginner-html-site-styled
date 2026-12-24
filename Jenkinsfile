pipeline {
  agent { label 'kubernetes-master' }

  triggers {
    githubPush()
  }

  environment {
    IMAGE_NAME = 'keshab07/beginner-html-site:latest'
  }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build image') {
      steps { sh 'docker build -t $IMAGE_NAME .' }
    }
    stage('Push image to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKERHUB_USERNAME', passwordVariable: 'DOCKERHUB_TOKEN')]) {
          sh 'echo "$DOCKERHUB_TOKEN" | docker login --username "$DOCKERHUB_USERNAME" --password-stdin && docker push $IMAGE_NAME'
        }
      }
    }
    stage('Deploy to Kubernetes') {
      steps {
        sh 'kubectl apply -f k8s/ && kubectl rollout status deployment/beginner-html-site --timeout=180s'
      }
    }
  }
}
