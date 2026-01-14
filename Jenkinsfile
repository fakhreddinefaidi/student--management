pipeline {
  agent any

  tools {
    maven 'Maven3'   // le nom doit exister dans Manage Jenkins > Tools
    jdk 'JDK17'      // pareil
  }

  stages {
    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/TON_USER/TON_REPO.git'
      }
    }

    stage('Build') {
      steps {
        sh 'mvn -B clean verify'
      }
    }

    stage('SonarQube Analysis') {
      steps {
        withSonarQubeEnv('sonarqube') {
          sh """
            mvn -B sonar:sonar \
              -Dsonar.login=${SONAR_AUTH_TOKEN} \
              -Dsonar.projectKey=student-management \
              -Dsonar.host.url=$SONAR_HOST_URL
          """
        }
      }
    }
  }
}
