pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/YOUR_USERNAME/YOUR_REPO.git'
            }
        }

        stage('Build Backend Image') {
            steps {
                sh 'docker build -t mern-backend ./backend'
            }
        }

        stage('Build Frontend Image') {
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