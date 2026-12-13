pipeline {
    agent any

    environment {
        APP_NAME = 'simple-cicd-app'
        CONTAINER_NAME = 'my-running-app'
    }

    stages {
        stage('Code') {
            steps {
                echo 'Cloning the repository...'
                git 'https://github.com/Thulasi30-k/Elevate_lab_second_task.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the Docker image...'
                sh "docker build -t ${APP_NAME}:latest ."
            }
        }

        stage('Test') {
            steps {
                echo 'Testing the container...'
                sh "docker run -d --name test-container -p 8081:80 ${APP_NAME}:latest"
                sleep 3
                sh "curl -f http://localhost:8081 || exit 1"
                sh "docker stop test-container && docker rm test-container"
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying to production (Port 80)...'
                sh "docker rm -f ${CONTAINER_NAME} || true"
                sh "docker run -d --name ${CONTAINER_NAME} -p 80:80 ${APP_NAME}:latest"
            }
        }
    }

    post {
        success { echo 'Pipeline succeeded! App is live.' }
        failure { echo 'Pipeline failed. Check logs.' }
    }
}
