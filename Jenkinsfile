pipeline {
    agent any
    
    environment {
        DOCKER_HUB_CREDENTIALS_ID = 'docker-hub-credentials'
        DOCKER_HUB_USERNAME = 'ethnan545'
        REPO_NAME = 'my-app-cicd'
    }
    
    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning from GitHub...'
                checkout scm
            }
        }
        
        stage('Build Frontend') {
            steps {
                echo 'Building frontend Docker image...'
                sh "docker build -t ${DOCKER_HUB_USERNAME}/${REPO_NAME}:frontend-latest ./frontend"
            }
        }
        
        stage('Build Backend') {
            steps {
                echo 'Building backend Docker image...'
                sh "docker build -t ${DOCKER_HUB_USERNAME}/${REPO_NAME}:backend-latest ./backend"
            }
        }
        
        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing images to Docker Hub...'
                withCredentials([usernamePassword(credentialsId: "${DOCKER_HUB_CREDENTIALS_ID}", usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh "echo ${DOCKER_PASS} | docker login -u ${DOCKER_USER} --password-stdin"
                    sh "docker push ${DOCKER_HUB_USERNAME}/${REPO_NAME}:frontend-latest"
                    sh "docker push ${DOCKER_HUB_USERNAME}/${REPO_NAME}:backend-latest"
                }
            }
        }
        
        stage('Deploy to EC2') {
            steps {
                echo 'Deploying to production server...'
                sh """
                    scp -o StrictHostKeyChecking=no docker-compose.yml ubuntu@34.230.70.81:~/app/
                    ssh -o StrictHostKeyChecking=no ubuntu@34.230.70.81 "
                        cd ~/app && \\
                        docker-compose down && \\
                        docker-compose pull && \\
                        docker-compose up -d
                    "
                """
            }
        }
    }
    
    post {
        success {
            echo '✅ Pipeline executed successfully!'
        }
        failure {
            echo '❌ Pipeline failed. Check the console output.'
        }
    }
}
