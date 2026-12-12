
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

