pipeline {
    agent any


    stages {


        stage('docker build') {
            steps {
                sh 'ls'
            }
        }

        stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }
    }
}
