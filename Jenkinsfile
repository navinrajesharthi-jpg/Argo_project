
pipeline {
    agent any

    environment {
        IMAGE_NAME = 'devsecops-webapp'
        CONTAINER_NAME = 'jenkins-ci-test'
        APP_PORT = '8085'

        AWS_REGION = 'us-east-2'
        ECR_REPOSITORY = 'devsecops-webapp'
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

        // SonarQube Code Analysis
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner
                        """
                    }
                }
            }
        }

        // Trivy Filesystem Scan
        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    trivy fs \
                    --scanners vuln,misconfig,secret \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    .
                '''
            }
        }

        // Build Docker Image
        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

        // Test Docker Image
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

        // Trivy Docker Image Scan
        stage('Trivy Image Scan') {
            steps {
                sh '''
                    trivy image \
                    --severity HIGH,CRITICAL \
                    --exit-code 0 \
                    ${IMAGE_NAME}:${BUILD_NUMBER}
                '''
            }
        }

        // Push Docker Image to AWS ECR
        stage('Push Docker Image to ECR') {
            steps {
                sh '''#!/usr/bin/env bash
                    set -euo pipefail

                    AWS_ACCOUNT_ID=$(aws sts get-caller-identity \
                        --query Account --output text)

                    ECR_URI="${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com/${ECR_REPOSITORY}"

                    echo "Logging in to AWS ECR..."

                    aws ecr get-login-password \
                        --region "${AWS_REGION}" | \
                        docker login \
                        --username AWS \
                        --password-stdin \
                        "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"

                    echo "Tagging Docker image..."

                    docker tag \
                        "${IMAGE_NAME}:${BUILD_NUMBER}" \
                        "${ECR_URI}:${BUILD_NUMBER}"

                    echo "Pushing Docker image to ECR..."

                    docker push "${ECR_URI}:${BUILD_NUMBER}"

                    echo "Docker image successfully pushed to ECR"
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins DevSecOps CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Check Jenkins console output.'
        }

        always {
            sh '''
                docker rm -f jenkins-ci-test || true
            '''
        }
    }
}

