pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        disableConcurrentBuilds()
    }

    environment {
        DOCKERHUB_REPO = 'pratheeksha21/springboot-cicd'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Code Quality Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    sh 'mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:5.9.0.7382:sonar -Dsonar.projectKey=springboot-cicd'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${DOCKERHUB_REPO}:${BUILD_NUMBER} .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-cred',
                    usernameVariable: 'DOCKERHUB_USER',
                    passwordVariable: 'DOCKERHUB_TOKEN'
                )]) {
                    sh '''
                        echo "$DOCKERHUB_TOKEN" | docker login -u "$DOCKERHUB_USER" --password-stdin
                        docker push ${DOCKERHUB_REPO}:${BUILD_NUMBER}
                        docker logout
                    '''
                }
            }
        }

        stage('Update GitOps Repository') {
            steps {
                dir('gitops') {
                    deleteDir()

                    git branch: 'main',
                        credentialsId: 'github-gitops-cred',
                        url: 'https://github.com/pratheeksha29-20/springboot-cicd-gitops.git'

                    sh '''
                        set -e

                        sed -i "s|image: .*|image: ${DOCKERHUB_REPO}:${BUILD_NUMBER}|" k8s/deployment.yaml

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@localhost"

                        git add k8s/deployment.yaml
                        git commit -m "Deploy ${DOCKERHUB_REPO}:${BUILD_NUMBER}"
                    '''

                    withCredentials([usernamePassword(
                        credentialsId: 'github-gitops-cred',
                        usernameVariable: 'GIT_USERNAME',
                        passwordVariable: 'GIT_TOKEN'
                    )]) {
                        sh '''
                            set +x

                            cat > .git-askpass <<'ASKPASS'
#!/bin/sh
case "$1" in
    *Username*) printf '%s\\n' "$GIT_USERNAME" ;;
    *Password*) printf '%s\\n' "$GIT_TOKEN" ;;
    *) exit 1 ;;
esac
ASKPASS

                            chmod 700 .git-askpass
                            trap 'rm -f .git-askpass' EXIT

                            export GIT_ASKPASS="$PWD/.git-askpass"
                            export GIT_TERMINAL_PROMPT=0

                            git push origin HEAD:main
                        '''
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed! Docker image pushed and GitOps repository updated.'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
    }
}
