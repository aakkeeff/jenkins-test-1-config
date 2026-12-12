pipeline {
    agent any


    stages {


        stage('update the image tag') {
            steps {
                sh 'cat deployment.yaml'
                sh 'sed -i 's/frontend-demo.*/frontend-demo:$IMAGE_TAG/g' deployment.yaml'
                sh 'cat deployment.yaml'
            }
        }

        stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }
    }
}
