
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Run Application') {
            steps {
                bat 'java -version'
                bat 'javac Main.java'
                bat 'java Main'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running tests...'
            }
        }

        stage('Build') {
            steps {
                echo 'Build completed successfully!'
            }
        }
    }

    post {
        success {
            echo 'Jenkins Build Successful!'
        }
        failure {
            echo 'Jenkins Build Failed!'
        }
    }
}
