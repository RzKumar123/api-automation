pipeline {
    agent any

    stages {
        stage('Clone Repo') {
            steps {
                git 'https://github.com/RzKumar123/api-automation.git'
            }
        }

        stage('Install Newman') {
            steps {
                bat 'npm install -g newman'
            }
        }

        stage('Run API Tests') {
            steps {
                bat 'newman run "API testing.postman_collection.json"'
            }
        }

        stage('Generate Report') {
            steps {
                bat 'newman run "API testing.postman_collection.json" -r html --reporter-html-export report.html'
            }
        }
    }
}
