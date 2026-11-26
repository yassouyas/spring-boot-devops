pipeline {
    agent any
    tools {
        jdk 'JAVA_HOME'
        maven 'M2_HOME'
    }
    environment {
        REGISTRY = 'localhost:5000'
        IMAGE = "${REGISTRY}/backend-app:latest"
    }
    stages {
        stage('Git') {
            steps {
                git branch: 'main', url: 'https://github.com/TON-COMPTE/spring-boot-devops.git'
            }
        }
        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
        }
        stage('Docker Build') {
            steps {
                sh 'docker build -t backend-app:latest .'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-registry', usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                        docker tag backend-app:latest $IMAGE
                        docker push $IMAGE
                    '''
                }
            }
        }
        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create devops-net || true
                    if [ -z "$(docker ps -q -f name=^mysql$)" ]; then
                        docker rm -f mysql || true
                        docker run -d --name mysql --network devops-net -p 3306:3306 -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=test_db -v mysql-data:/var/lib/mysql mysql:8.0
                        sleep 30
                    fi
                '''
            }
        }
        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull $IMAGE
                    docker run -d --name backend-app --network devops-net -p 8089:8080 -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/test_db?createDatabaseIfNotExist=true" -e SPRING_DATASOURCE_USERNAME=root -e SPRING_DATASOURCE_PASSWORD=root $IMAGE
                '''
            }
        }
        stage('Vérification') {
            steps {
                sh '''
                    sleep 30
                    docker ps
                    docker logs backend-app
                '''
            }
        }
    }
}
