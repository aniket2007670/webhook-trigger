
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out GitHub repository'
                checkout scm
            }
        }

        stage('Run Python') {
            steps {
                echo 'Executing test.py'

                bat 'python test.py'
            }
        }

        stage('Build Complete') {
            steps {
                echo 'test.py executed successfully!'
            }
        }
    }
}
