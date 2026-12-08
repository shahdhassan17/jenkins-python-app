pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Build Image') {
            steps { sh 'docker build -t demo-python:latest .' }
        }
        stage('Run Container') {
            steps {
                sh '''
                    docker rm -f python-container || true
                    docker network create demo-net || true
                    docker run -d --name python-container --network demo-net -p 5000:5000 demo-python:latest
                '''
            }
        }
        stage('Verify') {
            steps {
                sh '''
                    sleep 5
                    docker ps --filter "name=python-container"
                    docker run --rm --network demo-net curlimages/curl -s http://python-container:5000
                '''
            }
        }
    }
}
