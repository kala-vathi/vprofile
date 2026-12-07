pipeline {
    agent any

    parameters {
        string(
            name: 'IMAGE_TAG',
            defaultValue: '7',
            description: 'Enter ECR image tag'
        )
    }

    environment {
        AWS_REGION = 'ap-south-1'
        AWS_ACCOUNT_ID = '090072210807'
        ECR_REPO = 'vprofile'

        IMAGE = '090072210807.dkr.ecr.ap-south-1.amazonaws.com/vprofile'
    }

    stages {

        stage('ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region $AWS_REGION | \
                    docker login \
                    --username AWS \
                    --password-stdin \
                    $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
                '''
            }
        }

        stage('Pull Docker Image') {
            steps {
                sh '''
                    docker pull $IMAGE:$IMAGE_TAG
                '''
            }
        }

        stage('Stop Old Container') {
            steps {
                sh '''
                    docker rm -f profile || true
                '''
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker run -d \
                    --name profile \
                    --restart unless-stopped \
                    -p 8082:8080 \
                    $IMAGE:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    docker ps
                    docker logs --tail 30 profile
                '''
            }
        }
    }

    post {
        success {
            echo 'Application deployed successfully!'
        }

        failure {
            echo 'CD Deployment Failed!'
        }
    }
}
