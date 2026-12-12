pipeline {
    agent any


    stages {


        stage('update the image tag') {
            steps {
                sh 'cat deployment.yaml'
                sh "sed -i 's/frontend-demo.*/frontend-demo:$IMAGE_TAG/g' deployment.yaml"
                sh 'cat deployment.yaml'
            }
        }
        stage('push to github') {
            steps {
                sh 'git config --global user.email akeef@piit.us'
                sh 'git config --global user.name "aakkeeff"'
                
                sh 'git add deployment.yaml'
                sh 'git commit -m "update image tag to $IMAGE_TAG"'

                withCredentials([usernamePassword(credentialsId: 'github', passwordVariable: 'pswd', usernameVariable: 'uname')]) {
                    sh 'git push https://$uname:$pswd@github.com/aakkeeff/jenkins-test-1-config.git HEAD:main'
                }
            }
        }


        stage('cleaning workspace') {
            steps {
                cleanWs()
            }
        }
    }
}
