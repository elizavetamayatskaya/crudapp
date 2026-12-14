pipeline {
    agent {
        docker {
            label 'docker-agent'
            image 'elmtsk/my-jenkins-agent:latest'
            args '-v /var/run/docker.sock:/var/run/docker.sock'
        }
    }
    environment {
        DOCKER_HUB_USER = 'elmtsk'
        APP_NAME = 'crudapp'
    }
    stages {
        stage('Build') {
            steps {
                echo 'Сборка образов...'
                sh 'docker compose -f docker-compose.yaml build'
            }
        }
        stage('Push') {
            steps {
                echo 'Отправка образов в DockerHub...'
                sh 'docker compose -f docker-compose.yaml push'
            }
        }
        stage('Deploy Canary') {
            steps {
                echo 'Развертывание canary-версии...'
                sh 'docker stack deploy --with-registry-auth -c docker-compose_canary.yaml canary'
            }
        }
        stage('Test Canary') {
            steps {
                echo 'Тестирование canary-версии...'
                sh 'sleep 30'
                sh 'curl -f http://192.168.0.1:8081 || exit 1'
            }
        }
        stage('Promote') {
            steps {
                echo 'Продвижение в основную среду...'
                sh 'docker stack deploy --with-registry-auth -c docker-compose.yaml app'
            }
        }
    }
    post {
        always {
            echo 'Очистка canary-стека...'
            sh 'docker stack rm canary || true'
        }
    }
}
