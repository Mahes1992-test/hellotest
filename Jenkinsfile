pipeline {
    agent any

    environment {
        IMAGE_NAME = "mahes1992/hellotest"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-creds')
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Mahes1992-test/hellotest.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    echo "Building Docker image..."
                    sh 'docker build -t $IMAGE_NAME:latest .'
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    echo "Pushing image to Docker Hub..."
                    sh "echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin"
                    sh "docker push $IMAGE_NAME:latest"
                }
            }
        }

        stage('Deploy Container') {
            steps {
                script {
                    echo "Deploying container..."
                    sh "docker rm -f hellotest || true"
                    sh "docker run -d --name hellotest -p 8081:80 $IMAGE_NAME:latest"
                }
            }
        }
    }
}
