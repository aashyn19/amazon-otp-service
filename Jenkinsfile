pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git branch: 'master',
                    credentialsId: 'GitHub PAT',
                    url: 'https://github.com/aashyn19/amazon-otp-service.git'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn clean package -DskipTests'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t amazon-otp-service .'
            }
        }

        stage('Run Docker Container') {
            steps {
                bat 'docker rm -f amazon-otp-container || exit 0'
                bat 'docker run -d -p 8081:8080 --name amazon-otp-container amazon-otp-service'
            }
        }
    }
}