pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub...'
            }
        }
        stage('Build') {
            steps {
                echo 'Building GLA-Pratiksha-Portal...'
                sh 'ls -l index.html'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing index.html content...'
                sh 'grep "Student Portal" index.html'
            }
        }
    }
}
