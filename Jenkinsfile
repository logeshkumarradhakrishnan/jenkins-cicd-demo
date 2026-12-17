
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
                sh 'python3 --version'
                sh 'python3 -m venv --help'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Creating virtual environment...'
                sh 'python3 -m venv .venv'

                echo 'Installing dependencies...'
                sh '.venv/bin/python -m pip install --upgrade pip'
                sh '.venv/bin/python -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running application tests...'
                sh '.venv/bin/python -m pytest test_app.py -v'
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
            echo 'SUCCESS: CI pipeline completed!'
        }

        failure {
            echo 'FAILURE: Check the failed stage in Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
