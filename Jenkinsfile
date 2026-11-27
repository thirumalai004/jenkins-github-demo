
pipeline {

    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Pulling code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t github-jenkins-app:${BUILD_NUMBER} .'
            }
        }

       
stage('Deploy Application') {
    steps {
        sh '''
            docker rm -f jenkins-github-app || true

            docker run -d \
              --name jenkins-github-app \
              -p 8085:80 \
              github-jenkins-app:${BUILD_NUMBER}

            sleep 3

            docker ps -a
        '''
    }
}

stage('Verify Deployment') {
    steps {
        sh '''
            docker inspect -f '{{.State.Status}}' jenkins-github-app

            curl -f http://localhost:8085
        '''
        echo 'Application deployment completed'
    }
}
