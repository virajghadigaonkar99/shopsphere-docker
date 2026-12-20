pipeline {


    agent {
        label 'linux-agent'
    }


    environment {


        IMAGE_REPO = 'YOUR_DOCKERHUB_USERNAME/shopsphere'


        CONTAINER_NAME = 'shopsphere-web'


        APP_PORT = '8081'


        TEST_PORT = '18082'
    }


    stages {


        // STAGE 1: CHECKOUT SOURCE CODE


        stage('Checkout') {


            steps {


                echo 'Checking out application source code'


                checkout scm


                sh 'pwd'


                sh 'ls -la'
            }
        }




        // STAGE 2: VALIDATE APPLICATION


        stage('Validate Application') {


            steps {


                sh '''
                    set -e


                    echo "Validating application files"


                    test -f index.html


                    test -f style.css


                    test -f Dockerfile


                    echo "Application validation successful"
                '''
            }
        }




        // STAGE 3: BUILD DOCKER IMAGE


        stage('Build Docker Image') {


            steps {


                sh '''
                    set -e


                    echo "Building Docker image"


                    docker build \
                    -t ${IMAGE_REPO}:${BUILD_NUMBER} \
                    -t ${IMAGE_REPO}:latest .


                    docker images ${IMAGE_REPO}
                '''
            }
        }




        // STAGE 4: TEST DOCKER IMAGE


        stage('Test Docker Image') {


            steps {


                sh '''
                    set -eu


                    docker rm -f shopsphere-test || true


                    cleanup() {
                        docker rm -f shopsphere-test >/dev/null 2>&1 || true
                    }


                    trap cleanup EXIT


                    docker run -d \
                    --name shopsphere-test \
                    -p 127.0.0.1:${TEST_PORT}:80 \
                    ${IMAGE_REPO}:${BUILD_NUMBER}


                    sleep 3


                    echo "Testing application response"


                    curl --retry 5 --retry-delay 2 \
                    --retry-connrefused \
                    -f http://127.0.0.1:${TEST_PORT}/


                    echo "Docker image testing successful"
                '''
            }
        }




        // STAGE 5: PUSH IMAGE TO DOCKER HUB


        stage('Push Image to Docker Hub') {


            steps {


                withCredentials([


                    usernamePassword(


                        credentialsId: 'dockerhub-creds',


                        usernameVariable: 'DOCKER_USER',


                        passwordVariable: 'DOCKER_PASS'
                    )


                ]) {


                    sh '''
                        set -eu
                        set +x


                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" \
                        --password-stdin


                        docker push ${IMAGE_REPO}:${BUILD_NUMBER}


                        docker push ${IMAGE_REPO}:latest


                        docker logout
                    '''
                }
            }
        }




        // STAGE 6: DEPLOY CONTAINER


        stage('Deploy Application') {


            steps {


                withCredentials([


                    usernamePassword(


                        credentialsId: 'dockerhub-creds',


                        usernameVariable: 'DOCKER_USER',


                        passwordVariable: 'DOCKER_PASS'
                    )


                ]) {


                    sh '''
                        set -eu
                        set +x


                        echo "$DOCKER_PASS" | docker login \
                        -u "$DOCKER_USER" \
                        --password-stdin


                        docker pull ${IMAGE_REPO}:${BUILD_NUMBER}


                        docker rm -f ${CONTAINER_NAME} || true


                        docker run -d \
                        --restart unless-stopped \
                        --name ${CONTAINER_NAME} \
                        -p ${APP_PORT}:80 \
                        ${IMAGE_REPO}:${BUILD_NUMBER}


                        docker logout
                    '''
                }
            }
        }




        // STAGE 7: VERIFY DEPLOYMENT


        stage('Verify Deployment') {


            steps {


                sh '''
                    set -e


                    sleep 3


                    echo "Checking running container"


                    docker ps


                    echo "Checking application response"


                    curl --retry 5 --retry-delay 2 \
                    --retry-connrefused \
                    -f http://localhost:${APP_PORT}/


                    echo "ShopSphere deployed successfully"
                '''
            }
        }
    }




    // POST BUILD ACTIONS


    post {


        success {


            echo 'ShopSphere CI/CD Pipeline completed successfully!'


            echo 'Docker image pushed and application deployed.'
        }


        failure {


            echo 'ShopSphere CI/CD Pipeline failed!'


            echo 'Please check Jenkins Console Output.'
        }


        always {


            sh '''
                docker rm -f shopsphere-test || true


                docker image prune -f || true
            '''


            echo 'Pipeline execution completed.'
        }
    }
}
