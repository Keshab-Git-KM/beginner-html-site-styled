pipeline {
  agent { label 'docker-agent' }
  stages {
    stage('Build image') {
      steps { sh 'docker build -t beginner-html-site:latest .' }
    }
    stage('Deploy website') {
      steps {
        sh '''
          docker rm -f beginner-html-site || true
          docker run -d --name beginner-html-site --restart unless-stopped -p 99:80 beginner-html-site:latest
        '''
      }
    }
  }
}
