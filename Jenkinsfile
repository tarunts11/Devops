
pipeline {
    agent any

    stages {

        stage('Compile') {
            steps {
                echo 'Compiling Java application...'
                bat 'javac App.java'
            }
        }

        stage('Run Application') {
            steps {
                echo 'Executing Java application...'
                bat 'java App'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Test stage reached successfully.'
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
