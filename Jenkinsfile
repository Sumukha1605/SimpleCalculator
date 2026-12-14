pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Source code checkout'
            }
        }

        stage('JUnit Testing') {
            steps {
                bat 'mvn clean test'
            }
            post {
                always {
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Build') {
            steps {
                bat 'mvn package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                bat 'docker build -t simple-calculator .'
            }
        }

        stage('Docker Run') {
            steps {
                bat 'docker run --rm simple-calculator'
            }
        }
    }
}
