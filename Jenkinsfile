pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "https://hub.docker.com/repository/docker/ramkr15/jenkins-demo:latest"
    }

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE .'
            }
        }

        stage('Login to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                }
            }
        }

        stage('Push Image') {
            steps {
                sh 'docker push $DOCKER_IMAGE'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f jenkins-demo || true
                docker run -d -p 8081:80 --name jenkins-demo $DOCKER_IMAGE
                '''
            }
        }
    }
}
