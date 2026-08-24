pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }
        stage('Security Scan — OWASP DC') {
            steps {
                withCredentials([string(credentialsId: 'nvd-api-key', variable: 'NVD_KEY')]) {
                    sh 'mvn org.owasp:dependency-check-maven:check -DfailBuildOnCVSS=0 -DnvdApiKey=$NVD_KEY -DautoUpdate=false || true'
                }
            }
        }
        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('sonarqube-local') {
                    script {
                        def scannerHome = tool 'sonar-scanner'
                        sh "${scannerHome}/bin/sonar-scanner"
                    }
                }
            }
        }
        stage('Deploy') {
            steps {
                sh '''
                    scp -o StrictHostKeyChecking=no target/springboot-service-0.0.1-SNAPSHOT.jar jojo@192.168.100.107:/opt/springboot-service/
                    ssh -o StrictHostKeyChecking=no jojo@192.168.100.107 "sudo systemctl restart springboot-service"
                '''
            }
        }
    }
    post {
        always { cleanWs() }
    }
}
