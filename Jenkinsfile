pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub...'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing Python dependencies...'
                bat 'python -m pip install -r requirements.txt'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running automated tests...'
                bat 'python -m pytest test_app.py -v'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application...'
                bat 'python -m py_compile app.py'
            }
        }
    }

    post {

        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED!'
        }

        always {
            echo 'Jenkins pipeline execution completed.'
        }
    }
}