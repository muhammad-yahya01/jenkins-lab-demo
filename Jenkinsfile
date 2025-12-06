pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Building the application...'
                // In a real project, you might run: sh 'mvn clean package'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing the application...'
                // In a real project: sh 'npm test'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying application...'
                echo 'Deploy step complete!'
            }
        }
    }
}