pipeline {
    agent any


    stages {


        stage('docker build') {t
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
