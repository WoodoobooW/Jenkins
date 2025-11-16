
pipeline {
    agent any
    stages {
        stage('test') {
            steps {
                println "test stage"
            }
        }

        stage('clean up') {
            steps {
                cleanWs()
            }
        }
    }
}