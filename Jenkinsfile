pipeline {
    agent any

    environment {
        APP_NAME = 'my-app'
    }

    stages {
        stage('Build') {
            steps {
                echo "Builززززززززززززززززding ${APP_NAME}"
                bat 'dir'
            }
        }
        stage('Test') {
            steps {
                echo 'Running tests...'
            }
        }
    }

    post {
        success { echo 'All good ✅' }
        failure { echo 'Something failed ❌' }
    }
}
