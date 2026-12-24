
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

        stage('Workspace Validation') {
            steps {
                sh '''
                    set -e
                    echo "Current workspace:"
                    pwd
                    ls -la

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

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                    -t ${IMAGE_NAME}:${BUILD_NUMBER} .
                '''
            }
        }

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
            echo 'SUCCESS: DevSecOps CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Check Jenkins Console Output.'
        }

        always {
            sh 'docker rm -f jenkins-ci-test || true'
        }
    }
}

