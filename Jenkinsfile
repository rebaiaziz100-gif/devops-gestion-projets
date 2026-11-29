pipeline {
    agent any

    environment {
        JAVA_HOME    = '/usr/lib/jvm/java-21-openjdk-amd64'
        MAVEN_HOME   = '/usr/share/maven'
        PATH         = "${JAVA_HOME}/bin:${MAVEN_HOME}/bin:${env.PATH}"

        IMAGE        = 'backend-app:latest'
        REGISTRY     = 'localhost:5000'
        NETWORK      = 'devops-net'

        DB_NAME      = 'gestion_projets'
        DB_USER      = 'root'
        DB_PASS      = 'root'

        DOCKER_CREDS = credentials('dockerhub-creds')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE .'
            }
        }

        stage('Registre prive') {
            steps {
                sh '''
                    if ! docker start registry; then
                      mkdir -p $HOME/registry/auth
                      docker run --rm --entrypoint htpasswd httpd:2 \
                        -Bbn "$DOCKER_CREDS_USR" "$DOCKER_CREDS_PSW" \
                        > $HOME/registry/auth/htpasswd
                      docker run -d -p 5000:5000 --restart=always \
                        --name registry \
                        -v $HOME/registry/auth:/auth \
                        -e REGISTRY_AUTH=htpasswd \
                        -e REGISTRY_AUTH_HTPASSWD_REALM=Registry \
                        -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
                        registry:2
                      sleep 5
                    fi
                '''
            }
        }

        stage('Docker Push') {
            steps {
                sh '''
                    echo "$DOCKER_CREDS_PSW" | \
                      docker login $REGISTRY -u "$DOCKER_CREDS_USR" \
                      --password-stdin
                    docker tag $IMAGE $REGISTRY/$IMAGE
                    docker push $REGISTRY/$IMAGE
                '''
            }
        }

        stage('Deploiement MySQL') {
            steps {
                sh '''
                    docker network create $NETWORK || true
                    docker start mysql || docker run -d \
                      --name mysql \
                      --network $NETWORK \
                      -e MYSQL_ROOT_PASSWORD=$DB_PASS \
                      -e MYSQL_DATABASE=$DB_NAME \
                      -p 3306:3306 \
                      mysql:8.0
                    until docker exec mysql mysqladmin ping \
                      -uroot -p$DB_PASS --silent; do
                      echo "Attente MySQL..."
                      sleep 3
                    done
                '''
            }
        }

        stage('Deploiement backend-app') {
            steps {
                sh '''
                    docker stop backend-app || true
                    docker rm backend-app || true
                    docker pull $REGISTRY/$IMAGE
                    docker run -d \
                      --name backend-app \
                      --network $NETWORK \
                      -p 8089:8080 \
                      -e SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/$DB_NAME \
                      -e SPRING_DATASOURCE_USERNAME=$DB_USER \
                      -e SPRING_DATASOURCE_PASSWORD=$DB_PASS \
                      $REGISTRY/$IMAGE
                '''
            }
        }

        stage('Verification') {
            steps {
                sh 'sleep 30'
                sh 'docker ps'
                sh 'docker logs backend-app'
            }
        }
    }
}
