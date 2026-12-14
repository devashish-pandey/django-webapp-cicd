pipeline {
    agent any

    stages {
        stage('Git Checkout') {
            steps {
                git url: "https://github.com/devashish-pandey/Three-tier-notesapp.git", branch: "main"
            }
        }

        stage('Build') {
            steps {
                sh "docker build -t notesapp ."
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }
        stage('Push to dockerhub'){
            steps{
                withCredentials([usernamePassword(
                    credentialsId:"dockerHub",
                    passwordVariable: "dHpass",
                    usernameVariable: "dHuser"
                    )]){
                    sh "docker login -u ${env.dHuser} -p ${env.dHpass}"
                    sh "docker image tag notesapp ${env.dHuser}/notesapp"
                    sh "docker push ${env.dHuser}/notesapp:latest"
                }
            }
        }
        stage('Deploy') {
            steps {
                sh "docker compose up -d --build"
            }
        }
    }
}
