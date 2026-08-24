pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/singhuttkarsh16/jenkins.git'
            }
        }

        stage('Build') {
            steps {
                bat 'echo Building website...'
                bat 'dir'
            }
        }

        stage('Test') {
            steps {
                bat 'if exist index.html (echo index.html found) else (exit /b 1)'
            }
        }

        stage('Deploy') {
            steps {
                bat 'echo Deploying website...'
            }
        }
    }

    post {
        success {
            echo 'Website pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
