pipeline {
  agent any
  stages {
    stage('Build') { steps { sh 'docker compose build' } }
    stage('Scan') { steps { sh 'trivy image --severity HIGH,CRITICAL insightaibackend:latest || true' } }
    stage('Deploy') { steps { sh 'docker compose up -d' } }
  }
}