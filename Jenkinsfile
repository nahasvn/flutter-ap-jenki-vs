
pipeline {
    agent any

    environment {
        PYTHON = 'C:\\Users\\test\\AppData\\Local\\Python\\bin\\python.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/nahasvn/flask-app-jenki-home.git'
            }
        }

        stage('Check Python') {
            steps {
                bat '"%PYTHON%" --version'
                bat '"%PYTHON%" -m pip --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"%PYTHON%" -m pip install --upgrade pip'
                bat '"%PYTHON%" -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                bat '"%PYTHON%" -m pytest'
            }
        }

        stage('Build Verification') {
            steps {
                bat '"%PYTHON%" -m compileall .'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins pipeline executed successfully!'
        }

        failure {
            echo 'FAILURE: Jenkins pipeline failed!'
        }

        always {
            echo 'Jenkins pipeline execution finished.'
        }
    }
}
