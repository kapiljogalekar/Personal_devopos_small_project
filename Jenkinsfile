pipeline {
    agent { label 'slave' }

    environment {
        IMAGE_NAME = 'northstar-website'
        CONTAINER_NAME = 'northstar-website'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t northstar-website:latest .'
            }
        }

        stage('Deploy Website') {
            steps {
                sh '''
                    docker rm -f northstar-website || true
                    docker run -d \
                      --name northstar-website \
                      --restart unless-stopped \
                      -p 80:80 \
                      northstar-website:latest
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'sleep 3 && curl -f http://localhost/'
            }
        }
    }

    post {
        success {
            echo 'Northstar website deployed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the stage logs.'
        }
    }
}
