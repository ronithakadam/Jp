pipeline {
    agent any

    environment {
        REGISTRY = "localhost:5000"
        IMAGE_NAME = "student-demo-app"
        PATH = "C:\\Users\\Ronitha\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;C:\\Users\\Ronitha\\AppData\\Local\\Programs\\Python\\Python313;${env.PATH}"
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }
        stage('Test') {
            steps { bat 'python -m py_compile app.py' }
        }
        stage('Build') {
            steps {
                bat "docker build -t ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} ."
            }
        }
        stage('Push') {
            steps {
                bat "docker push ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
            }
        }
    }
}
