
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker Image'
                sh 'docker build -t devopspro:latest .'
            }
        }

        stage('Test Docker Image') {
            steps {
                echo 'Testing Docker Image'
                sh 'docker image inspect devopspro:latest'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Application'

                sh '''
                    docker rm -f devopspro-web || true

                    docker run -d \
                        --name devopspro-web \
                        -p 80:80 \
                        --restart unless-stopped \
                        devopspro:latest
                '''
            }
        }
    }
}

