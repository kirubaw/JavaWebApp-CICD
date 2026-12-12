
pipeline {
    agent any

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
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

                    echo "Checking generated JAR..."
                    ls -lh target/java-web-app.jar

                    cp target/java-web-app.jar /opt/javaapp/javawebapp.jar

                    sudo /usr/bin/systemctl restart javawebapp

                    echo "Deployment completed successfully"
                '''
            }
        }

        stage('Verify') {
            steps {
                echo 'Checking application service'

                sh '''
                    sleep 10
                    sudo /usr/bin/systemctl status javawebapp --no-pager
                '''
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


