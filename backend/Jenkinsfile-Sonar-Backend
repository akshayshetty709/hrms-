pipeline {
    agent any

    environment {
        SONAR_PROJECT_KEY = 'hrms-backend'
        SONAR_PROJECT_NAME = 'HRMS Backend'
    }

    stages {
        stage('Checkout for Sonar Scan') {
            steps {
                sshagent(['hrms-dev-key']) {
                    sh '''
                      rm -rf sonar-src
                      GIT_SSH_COMMAND="ssh -o StrictHostKeyChecking=no" \
                      git clone -b dev-testing git@github.com:HRMsOwn/Backend.git sonar-src
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('sonar-src') {
                    script {
                        def scannerHome = tool 'SonarScanner'
                        // 'SonarQube' = server name in Manage Jenkins > System > SonarQube servers
                        withSonarQubeEnv('SonarQube') {
                            sh """
                              ${scannerHome}/bin/sonar-scanner \
                                -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                                -Dsonar.projectName='${SONAR_PROJECT_NAME}' \
                                -Dsonar.sources=. \
                                -Dsonar.exclusions=**/node_modules/**,**/dist/**,**/build/**,**/*.spec.*,**/*.test.*
                            """
                        }
                    }
                }
            }
        }

        stage('Quality Gate') {
            steps {
                // Needs a SonarQube webhook: <JENKINS_URL>/sonarqube-webhook/
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Clone Repository') {
            steps {
                sshagent(['hrms-dev-key']) {
                    sh '''
                      ssh -A -o StrictHostKeyChecking=no ubuntu@3.220.205.180 "
                      set -e
                      rm -rf /home/ubuntu/Backend
                      git clone -b dev-testing git@github.com:HRMsOwn/Backend.git /home/ubuntu/Backend
                      "
                    '''
                }
            }
        }

        stage('Add Environment File') {
            steps {
                sshagent(['hrms-dev-key']) {
                    withCredentials([
                        file(credentialsId: 'env-hrms', variable: 'ENV_FILE')
                    ]) {
                        sh '''
                            scp -o StrictHostKeyChecking=no "$ENV_FILE" ubuntu@3.220.205.180:/home/ubuntu/Backend/.env
                            ssh -o StrictHostKeyChecking=no ubuntu@3.220.205.180 "chmod 600 /home/ubuntu/Backend/.env"
                        '''
                    }
                }
            }
        }

        stage('Deploy with Docker Compose') {
            steps {
                sshagent(['hrms-dev-key']) {
                    sh '''
                      ssh -A -o StrictHostKeyChecking=no ubuntu@3.220.205.180 "
                            set -e && \
                            cd /home/ubuntu/Backend && \
                            docker-compose down || true && \
                            docker system prune -f && \
                            docker-compose up --build -d
                        "
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'rm -rf sonar-src || true'
        }
    }
}
