pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t manideep0004/my-flask-app:v1 .'
            }
        }

    }
}