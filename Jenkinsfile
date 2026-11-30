
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out latest GitHub code'
                checkout scm
            }
        }

        stage('Check Python Installation') {
            steps {
                bat 'python --version'
            }
        }

        stage('Run Python Script') {
            steps {
                echo 'Executing first.py...'
                bat 'python first.py'
            }
        }

        stage('Build Success') {
            steps {
                echo 'first.py executed successfully!'
            }
        }
    }

    post {
        success {
            echo 'BUILD SUCCESSFUL!'
        }

        failure {
            echo 'BUILD FAILED! Check Console Output.'
        }
    }
}
