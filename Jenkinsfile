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
        sh '''
            id
            whoami
            ls -l /var/run/docker.sock
            docker ps || true
            docker build -t boldoctor:latest .
        '''
    }
}
        stage('3. Test App is Running') {
            steps {
                echo 'Testing BolDoctor app...'
                sh 'docker run -d --name boldoctor-test -p 8081:80 boldoctor:latest || true'
                sh 'sleep 3'
                sh 'curl -f http://localhost:8081 || exit 1'
                sh 'docker stop boldoctor-test || true'
                sh 'docker rm boldoctor-test || true'
            }
        }
        stage('4. Success') {
            steps {
                echo '✅ BolDoctor pipeline SUCCESS! Docker image built and tested.'
            }
        }
    }
    post {
        failure {
            echo '❌ BolDoctor pipeline failed. Check logs.'
        }
    }
}
