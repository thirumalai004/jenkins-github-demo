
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
                sh 'docker rm -f jenkins-github-app || true'

                sh 'docker run -d --name jenkins-github-app -p 8085:80 github-jenkins-app:${BUILD_NUMBER}'
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps'
                echo 'Application deployment completed'
            }
        }
    }
}
