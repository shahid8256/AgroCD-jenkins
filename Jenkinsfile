
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Verify Source') {
            steps {
                sh '''
                    test -s index.html
                    test -f Dockerfile
                    echo "Source files verified successfully"
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t agrocd-jenkins:${BUILD_NUMBER} .
                '''
            }
        }
    }
}
