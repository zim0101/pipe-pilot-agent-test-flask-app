pipeline {
    agent any

    environment {
        PYTHON_VERSION = '3.11'
        DOCKER_REGISTRY = 'dockerhub.com/zim0101'
        APP_NAME = 'pipe-pilot-flask-app'
        GITHUB_CREDENTIALS = 'github-ssh-key'
    }

    parameters {
        choice(name: 'DEPLOY_ENV', choices: ['development', 'staging', 'production'], description: 'Deployment Environment')
        booleanParam(name: 'RUN_TESTS', defaultValue: true, description: 'Run unit tests')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        buildDiscarder(logRotator(numToKeepStr: '10'))
        disableConcurrentBuilds()
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', 
                    credentialsId: "${GITHUB_CREDENTIALS}", 
                    url: 'git@github.com:zim0101/pipe-pilot-agent-test-flask-app.git'
            }
        }

        stage('Setup') {
            steps {
                script {
                    sh 'python3 -m pip install --upgrade pip'
                    sh 'pip install -r requirements.txt'
                }
            }
        }

        stage('Lint') {
            steps {
                script {
                    sh 'pip install flake8'
                    sh 'flake8 .'
                }
            }
        }

        stage('Test') {
            when {
                expression { params.RUN_TESTS }
            }
            steps {
                script {
                    sh 'pip install pytest pytest-flask'
                    sh 'python3 -m pytest tests/'
                }
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    docker.build("${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}")
                }
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
                expression { params.DEPLOY_ENV == 'production' }
            }
            steps {
                script {
                    docker.withRegistry('https://dockerhub.com', 'docker-hub-credentials') {
                        docker.image("${DOCKER_REGISTRY}/${APP_NAME}:${env.BUILD_NUMBER}").push()
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
            slackSend(
                color: 'good', 
                message: "Build ${env.BUILD_NUMBER} succeeded for ${APP_NAME}"
            )
        }
        failure {
            echo 'Pipeline failed!'
            slackSend(
                color: 'danger', 
                message: "Build ${env.BUILD_NUMBER} failed for ${APP_NAME}"
            )
        }
        always {
            cleanWs()
        }
    }
}