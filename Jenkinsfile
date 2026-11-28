pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                echo 'Build completed after GitHub push'
                sh 'echo Build complet'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
                sh 'echo Tests passed'
            }
        }
    }
}
