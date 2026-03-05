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
                echo 'Build Successful'
            }
        }

        stage('Deploy') {
            steps {
                bat 'if not exist C:\\deploy-folder mkdir C:\\deploy-folder'
                bat 'xcopy /E /I /Y * C:\\deploy-folder'
            }
        }

    }
}
