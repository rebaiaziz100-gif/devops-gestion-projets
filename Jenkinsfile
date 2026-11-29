pipeline {
    agent any

    environment {
        JAVA_HOME  = '/usr/lib/jvm/java-21-openjdk-amd64'
        MAVEN_HOME = '/usr/share/maven'
        PATH       = "${JAVA_HOME}/bin:${MAVEN_HOME}/bin:${env.PATH}"

        IMAGE      = 'backend-app:latest'
        REGISTRY   = 'aaziz123456'
        NETWORK    = 'devops-net'

        DB_NAME    = 'gestion_projets'
        DB_USER    = 'root'
        DB_PASS    = 'root'
    }

    stages {
        stage('Checkout') {
            steps { checkout scm }
        }

        stage('Build & Test Maven') {
            steps { sh 'mvn clean package' }
        }

        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin
                        docker tag $IMAGE $REGISTRY/$IMAGE
                        docker push $REGISTRY/$IMAGE
                    '''
                }
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    docker network create $NETWORK || true
                    docker start mysql || docker run -d --name mysql --network $NETWORK \
                        -e MYSQL_ROOT_PASSWORD=$DB_PASS \
                        -e MYSQL_DATABASE=$DB_NAME \
                        -p 3306:3306 mysql:8.0

                    until docker exec mysql mysqladmin ping -uroot -p$DB_PASS --silent; do
                        echo "Attente de MySQL..."; sleep 3
                    done
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull $REGISTRY/$IMAGE
                    docker run -d --name backend-app --network $NETWORK \
                        -p 8089:8080 \
                        -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/$DB_NAME \
                        -e SPRING_DATASOURCE_USERNAME=$DB_USER \
                        -e SPRING_DATASOURCE_PASSWORD=$DB_PASS \
                        $REGISTRY/$IMAGE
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