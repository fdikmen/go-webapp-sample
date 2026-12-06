pipeline {
    agent any

    stages {
        stage('Verify Project & Build') {
            steps {
                sh 'go version && go mod tidy && go build -v ./...'
            }
        }
        stage('Run Tests') {
            steps {
                sh 'go test -v ./...'
            }
        }
    }
}
