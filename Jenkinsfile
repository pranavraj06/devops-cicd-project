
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

        stage('Package Application') {
            steps {
                echo 'Creating application ZIP artifact'
                sh 'zip -j devopspro-artifact.zip index.html style.css'
            }
        }

        stage('Upload Artifact to S3') {
            steps {
                echo 'Uploading artifact to AWS S3'
                sh '''
                    aws s3 cp devopspro-artifact.zip \
                    s3://pranav-devopspro-artifacts-2026/artifacts/devopspro-artifact.zip
                '''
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
