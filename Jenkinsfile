pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devsecops-webapp'
        CONTAINER_NAME = 'jenkins-ci-test'
        APP_PORT = '8085'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code'
                checkout scm
            }
        }

        stage('Workspace') {
            steps {
                sh '''
                    echo "Current workspace:"
                    pwd
                    ls -la
                '''
            }
        }

        stage('Validate Source') {
            steps {
                sh '''
                    set -e
                    test -f index.html
                    test -f Dockerfile
                    echo "Source validation successful"
                '''
            }
        }

        stage('Docker Version') {
            steps {
                sh 'docker --version'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        stage('Test Docker Image') {
            steps {
                sh '''
                    set -e

                    docker rm -f ${CONTAINER_NAME} || true

                    docker run -d \
                    --name ${CONTAINER_NAME} \
                    -p ${APP_PORT}:80 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}

                    trap 'docker rm -f ${CONTAINER_NAME} || true' EXIT

                    for i in $(seq 1 15); do
                        if curl -fsS http://localhost:${APP_PORT}/; then
                            echo "Application test passed"
                            exit 0
                        fi
                        sleep 2
                    done

                    echo "Application test failed"
                    exit 1
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Check Jenkins console output.'
        }

        always {
            sh 'docker rm -f jenkins-ci-test || true'
        }
    }
}
