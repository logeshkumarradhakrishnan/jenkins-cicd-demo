
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
                checkout scm
            }
        }

        stage('Check Environment') {
            steps {
                echo 'Checking Python installation...'
                sh 'python3 --version'
                sh 'python3 -m pip --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing application dependencies...'
                sh 'python3 -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running application tests...'
                sh 'python3 -m pytest test_app.py -v'
            }
        }

        stage('Build Docker Image') {
            steps {
                echo 'Building Docker image...'
                sh 'docker build -t jenkins-cicd-demo:latest .'
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Jenkins CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Jenkins CI pipeline failed. Check console output.'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}
