pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
                git 'https://github.com/JOSHNARAMIGANDLA/simple_website.git'
            }
        }

        stage('Build') {
            steps {
                echo "Build Successful"
            }
        }

        stage('Deploy') {
            steps {
                bat 'mkdir C:\\deploy-folder'
                bat 'copy index.html C:\\deploy-folder'
                bat 'copy style.css C:\\deploy-folder'
            }
        }

    }
}
