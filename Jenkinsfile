pipeline {
    agent any

    environment {
        DOCKER_IMAGE = 'rabia09/tidepool-notesaver'
        KUBECONFIG = '/var/lib/jenkins/.kube/config'
        APP_URL = 'http://172.31.20.220:30080'
    }

    stages {
        stage('Checkout Application') {
            steps {
                checkout scm

                script {
                    env.COMMIT_EMAIL = sh(
                        script: 'git log -1 --format=%ae',
                        returnStdout: true
                    ).trim()

                    env.GIT_SHORT = sh(
                        script: 'git rev-parse --short HEAD',
                        returnStdout: true
                    ).trim()

                    env.IMAGE_TAG = "${BUILD_NUMBER}-${env.GIT_SHORT}"

                    if (env.COMMIT_EMAIL ==~ /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/ &&
                        !env.COMMIT_EMAIL.endsWith('.compute.internal')) {

                        sh "sudo /usr/local/sbin/update-alert-recipient '${env.COMMIT_EMAIL}'"
                        echo "Alertmanager recipient updated from commit author."

                    } else {
                        env.COMMIT_EMAIL = ''
                        echo "Commit author email is not usable; retaining current Alertmanager recipient."
                    }

                    echo "Docker image tag: ${env.IMAGE_TAG}"
                }
            }
        }

        stage('Build Application Image') {
            steps {
                sh '''
                    set -e
                    docker build -t ${DOCKER_IMAGE}:${IMAGE_TAG} .
                    docker tag ${DOCKER_IMAGE}:${IMAGE_TAG} ${DOCKER_IMAGE}:latest
                '''
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        set +x
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${IMAGE_TAG}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    set -e

                    kubectl set image deployment/tidepool-web \
                        tidepool-web=${DOCKER_IMAGE}:${IMAGE_TAG} \
                        --kubeconfig=${KUBECONFIG}

                    kubectl rollout status deployment/tidepool-web \
                        --timeout=300s \
                        --kubeconfig=${KUBECONFIG}

                    curl --fail --retry 10 --retry-all-errors --retry-delay 3 \
                        ${APP_URL}/health
                '''
            }
        }
    }

    post {
        always {
            script {
                if (env.COMMIT_EMAIL?.trim() &&
                    env.COMMIT_EMAIL ==~ /^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$/ &&
                    !env.COMMIT_EMAIL.endsWith('.compute.internal')) {

                    try {
                        emailext(
                            to: env.COMMIT_EMAIL,
                            subject: "Tidepool Pipeline: ${currentBuild.currentResult}",
                            body: """
Your Tidepool application repository commit has been processed.

Build: ${env.BUILD_NUMBER}
Result: ${currentBuild.currentResult}
Commit: ${env.GIT_SHORT}
Docker image: ${env.DOCKER_IMAGE}:${env.IMAGE_TAG}

Jenkins build: ${env.BUILD_URL}
"""
                        )
                    } catch (err) {
                        echo "Email notification could not be sent: ${err}"
                    }

                } else {
                    echo "No valid external commit author email; Jenkins notification skipped."
                }
            }
        }
    }
}
