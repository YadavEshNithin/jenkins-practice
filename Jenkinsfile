pipeline {
    agent {
        label "AGENT-1"
    }
    environment {
        COURSE = "JENKINS"
    }

    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo 'Building..'
                        env
                    """
                }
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
            deleteDir()
        }
        success {
            echo " success hello"
        }
        failure {
            echo " failure hello"
        }
    }
}