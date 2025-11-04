pipeline {
    agent any

    environment {
        PATH = "/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-login') 
        USER_SERVICE = "user-service"
        ORDER_SERVICE = "order-service"
        DOCKER_USER = "samy19191"
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/SamyuktaNair/Microservices.git'
            }
        }

        stage('Build Docker Images') {
            steps {
                sh "docker build -t ${DOCKER_USER}/${USER_SERVICE}:latest ${USER_SERVICE}"
                sh "docker build -t ${DOCKER_USER}/${ORDER_SERVICE}:latest ${ORDER_SERVICE}"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                sh "echo ${DOCKERHUB_CREDENTIALS_PSW} | docker login -u ${DOCKERHUB_CREDENTIALS_USR} --password-stdin"
                sh "docker push ${DOCKER_USER}/${USER_SERVICE}:latest"
                sh "docker push ${DOCKER_USER}/${ORDER_SERVICE}:latest"
            }
        }

        stage('Deploy Containers') {
            steps {
                sh "docker rm -f user-service || true"
                sh "docker rm -f order-service || true"
                sh "docker run -d -p 5000:5000 --name user-service ${DOCKER_USER}/${USER_SERVICE}:latest"
                sh "docker run -d -p 6000:6000 --name order-service ${DOCKER_USER}/${ORDER_SERVICE}:latest"
            }
        }
    }

    post {
        success {
            echo '✅ Deployment Successful!'
        }
        failure {
            echo '❌ Pipeline Failed!'
        }
    }
}
