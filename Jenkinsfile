
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/nahasvn/flask-app-jenki-home.git'
            }
        }

        stage('Check Python') {
            steps {
                bat 'python --version'
                bat 'python -m pip --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install --upgrade pip'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'python -m pytest'
            }
        }

        stage('Build Verification') {
            steps {
                bat 'python -m compileall .'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline executed successfully!'
        }

        failure {
            echo 'FAILURE: Jenkins pipeline execution failed!'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}

