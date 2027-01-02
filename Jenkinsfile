
pipeline {
    agent any

    environment {
        PYTHON = "C:/Users/ryant/AppData/Local/Programs/Python/Python312/python.exe"
        DOCKER = "C:/Users/ryant/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe"

        IMAGE_NAME = "rockdebug/jenkins-flask-app"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Check Python') {
            steps {
                bat '"%PYTHON%" --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat '"%PYTHON%" -m pip install -r requirements.txt'
                bat '"%PYTHON%" -m pip install bandit'
            }
        }

        stage('Test Application') {
            steps {
                bat '"%PYTHON%" -m py_compile app.py'
            }
        }

        stage('Security Scan') {
            steps {
                bat '"%PYTHON%" -m bandit -c bandit.yaml -r app.py -f json -o bandit-report.json'
            }
        }

        stage('Check Docker') {
            steps {
                bat '"%DOCKER%" version'
            }
        }

        stage('Build Docker Image') {
            steps {
                bat '"%DOCKER%" build -t %IMAGE_NAME%:%IMAGE_TAG% .'
                bat '"%DOCKER%" tag %IMAGE_NAME%:%IMAGE_TAG% %IMAGE_NAME%:latest'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {

                    powershell '''
                        $ErrorActionPreference = "Stop"

                        $env:DOCKER_PASS | & $env:DOCKER login `
                            --username $env:DOCKER_USER `
                            --password-stdin

                        if ($LASTEXITCODE -ne 0) {
                            exit $LASTEXITCODE
                        }
                    '''

                    bat '"%DOCKER%" push %IMAGE_NAME%:%IMAGE_TAG%'
                    bat '"%DOCKER%" push %IMAGE_NAME%:latest'
                    bat '"%DOCKER%" logout'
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
            echo 'CI/CD Pipeline failed. Check the console output.'
        }
    }
}
