
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        APP_NAME = 'java-web-app'
        DEPLOY_HOST = '50.16.144.66'
        INSTANCE_ID = 'i-0c0639a28bbc95c64'
        S3_BUCKET = 'javawebapp-artifacts'
        DEPLOY_DIR = '/home/ubuntu/javawebapp'
        AWS_DEFAULT_REGION = 'us-east-1'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn -B clean verify'
            }
        }

        stage('Upload Artifact') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-deploy-credentials']]) {
                    sh '''
                        aws s3 cp target/${APP_NAME}.jar \
                        s3://${S3_BUCKET}/${APP_NAME}.jar
                    '''
                }
            }
        }

        stage('Deploy to Cloud Server') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-deploy-credentials']]) {
                    sh '''
                        aws ssm send-command \
                          --instance-ids "$INSTANCE_ID" \
                          --document-name "AWS-RunShellScript" \
                          --parameters '{"commands":["mkdir -p /home/ubuntu/javawebapp","aws s3 cp s3://'${S3_BUCKET}'/'${APP_NAME}'.jar /home/ubuntu/javawebapp/app.jar","systemctl restart javawebapp","systemctl is-active javawebapp"]}' \
                          --region "$AWS_DEFAULT_REGION" \
                          --query "Command.CommandId" \
                          --output text > command-id.txt

                        COMMAND_ID=$(cat command-id.txt)

                        sleep 10

                        aws ssm get-command-invocation \
                          --command-id "$COMMAND_ID" \
                          --instance-id "$INSTANCE_ID" \
                          --region "$AWS_DEFAULT_REGION"
                    '''
                }
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    curl --fail --retry 10 --retry-delay 3 \
                    http://${DEPLOY_HOST}:8080/api/health
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD completed successfully!'
        }
        failure {
            echo 'Deployment failed. Check console output.'
        }
    }
}
