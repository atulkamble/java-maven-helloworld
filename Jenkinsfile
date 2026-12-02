pipeline {
    agent any

    tools {
        maven 'myMaven'
    }

    stages {
        stage('Validate Maven') {
            steps {
                sh 'mvn --version'
                sh 'mvn validate'
            }
        }

        stage('Compile Maven') {
            steps {
                sh 'mvn compile'
            }
        }

        stage('Test') {
            steps {
                sh 'mvn test'
            }
        }

        stage('Maven Package') {
            steps {
                sh 'mvn package'
            }
        }

        stage('Deploy') {
            steps {
                sh 'mvn deploy'
            }
        }

        stage('Maven Run') {
            steps {
                sh 'mvn exec:java'
            }
        }

        stage('Maven Clean') {
            steps {
                sh 'mvn clean'
            }
        }
    }
}