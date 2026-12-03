pipeline {
    agent any
    stages {
        stage('Checkout') {
            steps {
                echo 'Checkout GLA-Nitika-Portal'
            }
        }
        stage('Build') {
            steps {
                echo 'Building Student Portal'
                sh 'test -f index.html'
            }
        }
        stage('Test') {
            steps {
                echo 'Testing Student Portal'
                sh 'grep -q "GLA Tech Solutions" index.html'
                sh 'grep -q "Student Portal" index.html'
            }
        }
    }
}
