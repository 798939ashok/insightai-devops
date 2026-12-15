pipeline {
  agent any
  stages {
    stage('Build') {
      steps {
        sh 'docker build -t insightaibackend:latest ./insightai-backend'
        sh 'docker build -t insightai-frontend:latest ./insightai-frontend'
      }
    }
    stage('Scan') {
      steps {
        echo 'Skipping Trivy Scan for fast build'
      }
    }
    stage('Cleanup') {
      steps {
        sh 'docker network create insightainetwork || true'
        sh 'docker stop insightaidb || true'
        sh 'docker rm insightaidb || true'
        sh 'docker stop insightaibackend || true'
        sh 'docker rm insightaibackend || true'
        sh 'docker stop insightai-frontend || true'
        sh 'docker rm insightai-frontend || true'
      }
    }
    stage('DB Container') {
      steps {
        sh 'docker run -d --name insightaidb --network insightainetwork -p 3307:3306 -e MARIADB_ROOT_PASSWORD=root123 -e MARIADB_DATABASE=insightai -e MARIADB_USER=insightai -e MARIADB_PASSWORD=insightai123 mariadb:latest'
        sh 'sleep 15'
      }
    }
    stage('Backend Container') {
      steps {
        sh 'docker run -d --network insightainetwork -p 8000:8000 --name insightaibackend     -e FRONTEND_ORIGIN=http://localhost:3004   -e MYSQL_HOST=insightaidb -e MYSQL_PORT=3306 -e MYSQL_DATABASE=insightai -e MYSQL_USER=insightai -e MYSQL_PASSWORD=insightai123 insightaibackend:latest'
      }
    }
    stage('Frontend Container') {
      steps {
        sh 'docker run -d --name insightai-frontend --network insightainetwork -p 3004:80 insightai-frontend:latest'
      }
    }
  }
}