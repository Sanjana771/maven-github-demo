cat > Jenkinsfile <<'EOF'
pipeline {
    agent any

    tools {
        jdk 'jdk25'
        maven 'Maven-3.10.2'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                bat 'mvn -B clean verify'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')
                ]) {
                    withSonarQubeEnv('SonarQube-Local') {
                        bat 'mvn -B sonar:sonar'
                    }
                }
            }
        }
    }

    post {
        success {
            echo 'Build and SonarQube analysis completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check the console output.'
        }
        always {
            junit testResults: 'target/surefire-reports/*.xml',
                allowEmptyResults: true
            archiveArtifacts artifacts: 'target/*.jar',
                allowEmptyArchive: true
        }
    }
}
EOF