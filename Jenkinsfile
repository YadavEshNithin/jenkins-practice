pipeline {
    agent {
        label "AGENT-1"
    }

    stages {
        stage('Build') {
            steps {
                echo 'Building..'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing..'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying....'
            }
        }
    }

    post {
        always {
            echo " always hello"
        }
        success {
            echo " success hello"
        }
        failure {
            echo " failure hello"
        }
    }
}