pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'SCM Checkout Done'
            }
        }

        stage('Build Backend') {
            steps {
                sh 'docker build -t mern-backend ./backend'
            }
        }

        stage('Build Frontend') {
            steps {
                sh 'docker build -t mern-frontend ./frontend'
            }
        }

        stage('Run Containers') {
            steps {
                sh '''
                docker stop backend || true
                docker rm backend || true
                docker run -d -p 5000:5000 --name backend mern-backend

                docker stop frontend || true
                docker rm frontend || true
                docker run -d -p 3000:80 --name frontend mern-frontend
                '''
            }
        }
    }
}