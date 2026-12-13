pipeline {
    agent any
    stages {
        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }
        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }
        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
        stage('Build & Push to Docker Hub') {
            steps {
                echo '🐳 Building and pushing image to Docker Hub...'
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    bat """
                        echo %DOCKER_PASS% | docker login -u %DOCKER_USER% --password-stdin
                        docker build -t %DOCKER_USER%/spl_calci_jenkins:%BUILD_NUMBER% -t %DOCKER_USER%/spl_calci_jenkins:latest .
                        docker push %DOCKER_USER%/spl_calci_jenkins:%BUILD_NUMBER%
                        docker push %DOCKER_USER%/spl_calci_jenkins:latest
                    """
                }
            }
        }
    }
    post {
        success {
            echo '✅ Pipeline & Docker Hub push succeeded!'
        }
        failure {
            echo '❌ Pipeline failed. Check console logs for details.'
        }
    }
}
