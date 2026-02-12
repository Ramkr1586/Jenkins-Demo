pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git 'https://github.com/Ramkr1586/Jenkins-Demo.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-demo:latest .'
            }
        }

        stage('Run Container') {
            steps {
                sh '''
                docker rm -f jenkins-demo || true
                docker run -d -p 8081:80 --name jenkins-demo jenkins-demo:latest
                '''
            }
        }
    }
}
