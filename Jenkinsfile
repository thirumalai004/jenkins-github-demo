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
                bat 'docker build -t github-jenkins-app:%BUILD_NUMBER% .'
            }
        }

        stage('Deploy Application') {
            steps {
                bat 'docker rm -f jenkins-github-app 2>NUL || exit /b 0'

                bat 'docker run -d --name jenkins-github-app -p 8085:80 github-jenkins-app:%BUILD_NUMBER%'
            }
        }

        stage('Verify Deployment') {
            steps {
                bat 'docker ps'
                echo 'Application deployment completed'
            }
        }
    }
}