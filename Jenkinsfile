pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Running sample script'
                sh 'chmod +x hello.sh'
                sh './hello.sh'
            }
        }
    }

    post {
        success {
            echo '🎉 Build triggered successfully via GitHub webhook!'
        }
        failure {
            echo '❌ Build failed'
        }
    }
}
