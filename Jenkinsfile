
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
                echo 'Inspecting Docker Image'
                sh 'docker image inspect devopspro:latest'
            }
        }

        stage('Automated Application Test') {
            steps {
                echo 'Testing application HTTP response'

                sh '''
                    docker rm -f devopspro-app-test || true

                    docker run -d \
                        --name devopspro-app-test \
                        -p 127.0.0.1:18080:80 \
                        devopspro:latest

                    sleep 3

                    curl -f http://127.0.0.1:18080/

                    docker rm -f devopspro-app-test
                '''
            }
        }

        stage('Package Application') {
            steps {
                echo 'Creating application ZIP artifact'
                sh 'zip -j -FS devopspro-artifact.zip index.html style.css'
            }
        }

        stage('Upload Artifact to S3') {
            steps {
                echo 'Uploading artifact to AWS S3'

                sh '''
                    aws s3 cp devopspro-artifact.zip \
                    s3://pranav-devopspro-artifacts-2026/artifacts/devopspro-artifact.zip \
                    --region us-east-1
                '''
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application backend containers'

                sh '''
                    docker rm -f devopspro-backend devopspro-backend-2 || true

                    docker run -d \
                        --name devopspro-backend \
                        --network devopspro-network \
                        --restart unless-stopped \
                        devopspro:latest

                    docker run -d \
                        --name devopspro-backend-2 \
                        --network devopspro-network \
                        --restart unless-stopped \
                        devopspro:latest

                    sleep 3

                    docker exec devopspro-proxy nginx -t
                    docker exec devopspro-proxy nginx -s reload

                    curl -f http://localhost/
                '''
            }
        }

        // TEMPORARY TEST STAGE
        stage('Failure Monitoring Test') {
            steps {
                echo 'Testing Jenkins failure monitoring'
                error 'Intentional failure test'
            }
        }
    }

    post {
        failure {
            echo 'Pipeline failed! Sending alert metric to CloudWatch.'

            script {
                def metricStatus = sh(
                    returnStatus: true,
                    script: '''
                        aws cloudwatch put-metric-data \
                            --namespace "DevOpsPro/Pipeline" \
                            --metric-data '[{"MetricName":"PipelineFailure","Value":1,"Unit":"Count"}]' \
                            --region us-east-1
                    '''
                )

                if (metricStatus == 0) {
                    echo 'CloudWatch failure metric published successfully.'
                } else {
                    echo "WARNING: CloudWatch metric publishing failed. Exit code: ${metricStatus}"
                }
            }
        }
    }
}
