pipeline {
    agent any

    environment {
        // !! IMPORTANT: Replace these with your actual values !!
        DOCKER_HUB_CREDENTIALS_ID = 'docker-hub-credentials' // ID from Jenkins
        DOCKER_HUB_USERNAME = 'your-dockerhub-username'
        REPO_NAME = 'your-repo-name' // Your Docker Hub repo name
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Cloning the application code from GitHub...'
                checkout scm
            }
        }

        stage('Build Docker Images') {
            steps {
                echo 'Building Docker images for frontend and backend...'
                sh "docker build -t ${DOCKER_HUB_USERNAME}/${REPO_NAME}:frontend-latest ./frontend"
                sh "docker build -t ${DOCKER_HUB_USERNAME}/${REPO_NAME}:backend-latest ./backend"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                echo 'Pushing Docker images to Docker Hub...'
                withCredentials([usernamePassword(credentialsId: "${DOCKER_HUB_CREDENTIALS_ID}", usernameVariable: 'DOCKER_HUB_USER', passwordVariable: 'DOCKER_HUB_PASS')]) {
                    sh "echo ${DOCKER_HUB_PASS} | docker login -u ${DOCKER_HUB_USER} --password-stdin"
                    sh "docker push ${DOCKER_HUB_USERNAME}/${REPO_NAME}:frontend-latest"
                    sh "docker push ${DOCKER_HUB_USERNAME}/${REPO_NAME}:backend-latest"
                }
            }
        }

        stage('Deploy to EC2') {
            steps {
                echo 'Deploying latest containers on the production server...'
                // This copies your docker-compose.yml file to the EC2 instance and runs it.
                sh """
                    scp -o StrictHostKeyChecking=no docker-compose.yml ubuntu@<your-production-ec2-public-ip>:~/app/
                    ssh -o StrictHostKeyChecking=no ubuntu@<your-production-ec2-public-ip> "
                        cd ~/app &&
                        docker-compose down &&
                        docker-compose pull &&
                        docker-compose up -d
                    "
                """
            }
        }
    }

    post {
        success {
            echo 'Pipeline executed successfully! Application has been deployed.'
        }
        failure {
            echo 'Pipeline execution failed. Please check the console output.'
        }
    }
}
