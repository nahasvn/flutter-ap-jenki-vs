
pipeline {
    agent any

    environment {
        FLUTTER_HOME = 'C:\\src\\flutter'
        ANDROID_HOME = 'C:\\Users\\test\\AppData\\Local\\Android\\Sdk'
        ANDROID_SDK_ROOT = 'C:\\Users\\test\\AppData\\Local\\Android\\Sdk'
        PATH = "${FLUTTER_HOME}\\bin;${ANDROID_HOME}\\platform-tools;${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master',
                    url: 'https://github.com/nahasvn/flutter-ap-jenki-vs.git'
            }
        }

        stage('Configure Git') {
            steps {
                bat 'git config --global --add safe.directory C:/src/flutter'
            }
        }

        stage('Check Flutter') {
            steps {
                bat 'flutter --version'
                bat 'flutter doctor'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'flutter pub get'
            }
        }

        stage('Run Tests') {
            steps {
                bat 'flutter test'
            }
        }

        stage('Build APK') {
            steps {
                bat 'flutter build apk --release'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Flutter APK built successfully!'

            archiveArtifacts artifacts: 'build/app/outputs/flutter-apk/*.apk',
                             fingerprint: true
        }

        failure {
            echo 'FAILURE: Flutter pipeline failed!'
        }

        always {
            echo 'Flutter Jenkins pipeline execution finished.'
        }
    }
}

