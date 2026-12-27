
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image'

                sh 'docker build -t jenkins-docker-app:latest .'
            }
        }

        stage('Deploy Application') {
            steps {
                echo 'Deploying application using Docker'

                sh 'docker rm -f jenkins-docker-app || true'

                sh 'docker run -d --name jenkins-docker-app --restart unless-stopped -p 8081:80 jenkins-docker-app:latest'
            }
        }

    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
