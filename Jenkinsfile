pipeline {
    agent any

    stages {
        stage('Run API Tests') {
            steps {
                bat 'newman run "API testing.postman_collection.json"'
            }
        }
    }
}
