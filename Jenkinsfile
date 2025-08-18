pipeline {
    agent {
        label "AGENT-1"
    }
    environment {
        COURSE = "JENKINS"
    }
    options {
        timeout(time: 30, unit: 'MINUTES') 
        // disableConcurrentBuilds()
    }
    stages {
        stage('Build') {
            steps {
                script {
                    sh """
                        echo 'Building..'
                        env
                        sleep 8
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