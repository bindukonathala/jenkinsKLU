pipeline {
    agent any 

    stages {
        stage('Build stage') {
            steps {
                sh 'mvn clean install'
                echo 'this is my build stage modified'
            }
        }
        stage('Code analysis') {
            steps {
                echo 'this is my code analysis stage'
            }
        }
        stage('Unit testing') {
            steps {
                echo 'unit testing'
            }
        }
        stage('Automation testing') {
            steps {
                echo 'unit testing'
            }
        }
    }
    
}
