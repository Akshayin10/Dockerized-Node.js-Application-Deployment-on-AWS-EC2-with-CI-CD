pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "your_dockerhub_username/node-app"
    }

    stages {

        stage('Clone Repo') {
            steps {
                git 'https://github.com/Akshayin10/Dockerized-Node.js-Application-Deployment-on-AWS-EC2-with-CI-CD.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t node-app .'
            }
        }

        stage('Tag Image') {
            steps {
                sh 'docker tag node-app $DOCKER_IMAGE'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'USERNAME',
                    passwordVariable: 'PASSWORD'
                )]) {
                    sh 'echo $PASSWORD | docker login -u $USERNAME --password-stdin'
                    sh 'docker push $DOCKER_IMAGE'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                docker stop node-app || true
                docker rm node-app || true
                docker run -d -p 3000:3000 --name node-app $DOCKER_IMAGE
                '''
            }
        }
    }
}
