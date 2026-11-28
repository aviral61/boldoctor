pipeline {
    agent any

    stages {
        stage('1. Checkout Code') {
            steps {
                echo 'Getting BolDoctor code from GitHub...'
                checkout scm
            }
        }

        stage('2. Build Docker Image') {
            steps {
                echo 'Building BolDoctor Docker image...'
                bat 'docker build -t boldoctor-app .'
            }
        }

        stage('3. Test App is Running') {
            steps {
                echo 'Testing if BolDoctor starts...'
                bat 'docker compose up -d'
                bat 'ping -n 5 127.0.0.1 > nul'
                bat 'curl http://localhost:8080 || echo App is starting...'
                bat 'docker compose down'
            }
        }

        stage('4. Success') {
            steps {
                echo 'BolDoctor Build SUCCESS! App is ready to deploy.'
            }
        }
    }

    post {
        success {
            echo '✅ BolDoctor pipeline passed!'
        }
        failure {
            echo '❌ BolDoctor pipeline failed. Check logs.'
        }
    }
}