pipeline {
    agent any

    environment {
        PATH = "C:/Users/DELL/AppData/Local/Programs/DockerDesktop/resources/bin;${env.PATH}"
        DOCKER_IMAGE = 'my-python-app3'
        IMAGE_TAG = 'latest'
        CONTAINER_NAME = 'my-python-container'
        APP_PORT = '5000'
    }

    stages {

        // Stage 1: Build Docker Image
        stage('Build Docker Image') {
            steps {
                bat '''
                    docker build -t %DOCKER_IMAGE%:%IMAGE_TAG% .
                '''
            }
        }

        // Stage 2: Docker Environment Check
        stage('Docker Environment Check') {
            steps {
                powershell '''
                    Write-Host "Windows User:"
                    whoami

                    Write-Host "Docker Version:"
                    docker --version

                    Write-Host "Docker Engine:"
                    docker info --format "{{.ServerVersion}}"
                '''
            }
        }

        // Stage 3: Deploy Container Locally
        stage('Deploy Container') {
            steps {
                bat '''
                    docker stop %CONTAINER_NAME% 2>NUL
                    docker rm %CONTAINER_NAME% 2>NUL

                    docker run -d ^
                        --name %CONTAINER_NAME% ^
                        -p %APP_PORT%:%APP_PORT% ^
                        %DOCKER_IMAGE%:%IMAGE_TAG%

                    docker ps
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'Docker image built locally.'
            echo 'Application deployed successfully.'
            echo 'Application URL: http://localhost:5000'
        }

        failure {
            echo 'CI/CD Pipeline failed. Check the Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
