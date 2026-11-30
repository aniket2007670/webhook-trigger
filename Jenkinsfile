
pipeline {
    agent any

    stages {

        stage('Checkout Code') {
            steps {
                echo 'Getting latest code from GitHub'
                checkout scm
            }
        }

        stage('Check Python') {
            steps {
                bat 'python --version'
            }
        }

        stage('Run test.py') {
            steps {
                echo 'Executing Python file...'
                bat 'python test.py'
            }
        }

        stage('Build Completed') {
            steps {
                echo 'Jenkins pipeline executed successfully!'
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
    }
}
