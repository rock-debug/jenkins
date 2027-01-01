
pipeline {

    agent any

    environment {
        IMAGE_NAME = "]rockdebug/jenkins-flask-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
        PYTHON = 'C:/Users/ryant/AppData/Local/Programs/Python/Python312/python.exe'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }
        stage('Check Environment') {
            steps {
            bat 'echo %PATH%'
            bat 'where python'
            bat 'where py'
            bat 'where docker'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'python -m pip install -r requirements.txt'
                bat 'python -m pip install bandit'
            }
        }

        stage('Test Application') {
            steps {
                bat 'python -m py_compile app.py'
                echo 'Python syntax check passed'
            }
        }

        stage('Security Scan') {
            steps {
                bat 'python -m bandit -c bandit.yaml -r app.py -f json -o bandit-report.json'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                bat 'docker tag %IMAGE_NAME%:%IMAGE_TAG% %IMAGE_NAME%:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    bat '''
                    @echo off
                    echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                    docker push %IMAGE_NAME%:%IMAGE_TAG%
                    docker push %IMAGE_NAME%:latest
                    docker logout
                    '''
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'bandit-report.json',
                             allowEmptyArchive: true
        }

        success {
            echo 'CI/CD Pipeline completed successfully!'
        }

        failure {
            echo 'CI/CD Pipeline failed!'
        }
    }
}
