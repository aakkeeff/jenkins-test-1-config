pipeline {
    agent any


    stages {


        stage('docker build') {
            steps {
                sh 'echo $IMAGE_TAG'
            }
        }

        stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }
    }
}
