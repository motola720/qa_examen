pipeline {
  agent any
  options { timestamps() }

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build') {
      steps {
        bat 'mvn -B -DskipTests clean package'
      }
    }
    stage('Unit Tests') {
      steps {
        bat 'mvn -B test'
      }
      post {
        always {
          junit 'target/surefire-reports/*.xml' // Publica resultados en Jenkins
          archiveArtifacts artifacts: 'target/**/*', fingerprint: true
        }
      }
    }
  }

  post {
    success { echo 'CI OK ✅' }
    failure { echo 'CI FAIL ❌' }
  }
}
