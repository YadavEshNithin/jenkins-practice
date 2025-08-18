pipeline {
    agent {
        label "AGENT-1"
    }
    environment {
        COURSE = "JENKINS"
    }
    options {
        timeout(time: 10, unit: 'SECONDS') 
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo 'Building..'
                        env
                        sleep 10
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