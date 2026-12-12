
pipeline {
    agent any

    tools {
        jdk 'JDK17'
        maven 'Maven3'
    }

    environment {
        APP_NAME = 'javawebapp'
        DEPLOY_DIR = '/opt/javaapp'
        JAR_FILE = 'target/*.jar'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Building Java application'
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests'
                sh 'mvn test'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying application'

                sh '''
                    set -e

                    sudo mkdir -p /opt/javaapp

                    sudo cp target/*.jar /opt/javaapp/javawebapp.jar

                    sudo systemctl restart javawebapp

                    echo "Deployment completed"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    sleep 10
                    sudo systemctl status javawebapp --no-pager
                '''
                echo 'Deployment verification completed'
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline Completed Successfully!'
        }

        failure {
            echo 'CI/CD Pipeline Failed. Check Console Output.'
        }
    }
}
