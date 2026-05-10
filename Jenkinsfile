pipeline {
    agent { label 'node-agent' }

    environment {
        AWS_REGION = 'us-east-1'
        ECR_URI = '855647970694.dkr.ecr.us-east-1.amazonaws.com/jenkins-lab'
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/habibamegahed/production-grade-jenkins-ci-cd.git'
            }
        }

        stage('Install & Test') {
            steps {
                sh '''
                    npm install
                    npm test
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t $ECR_URI:$IMAGE_TAG .
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                withCredentials([[
                    $class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-ecr-creds'
                ]]) {
                    sh '''
                        aws ecr get-login-password --region $AWS_REGION | docker login --username AWS --password-stdin $ECR_URI
                        docker push $ECR_URI:$IMAGE_TAG
                    '''
                }
            }
        }
    }

    post {
        success {
            echo "✅ Image pushed to ECR: ${ECR_URI}:${IMAGE_TAG}"
        }
        failure {
            echo "❌ Lab 4 failed"
        }
        always {
            cleanWs()
        }
    }
}