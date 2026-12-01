pipeline {
    agent any

    environment {
        // --- Image Docker ---
        IMAGE_NAME   = 'backend-app'
        IMAGE_TAG    = 'latest'

<<<<<<< HEAD
        IMAGE        = 'backend-app:latest'
        REGISTRY     = 'localhost:5000'
        NETWORK      = 'devops-net'
=======
        // --- Registre Docker privé (Docker Hub par défaut) ---
        REGISTRY     = 'docker.io'
        DOCKER_CREDS = 'dockerhub-credentials'   // ID du credential Jenkins (Username with password)
>>>>>>> 6bc0bcf (Pipeline CD Docker)

        // --- MySQL ---
        NETWORK        = 'devops-net'
        MYSQL_DB       = 'springdb'
        MYSQL_ROOT_PWD = 'root'

        // Port exposé sur la VM (8080 est déjà pris par Jenkins)
        APP_PORT     = '8089'
    }

    stages {

        stage('Git') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/rebaiaziz100-gif/spring-boot-devops.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                sh 'mvn clean package'
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$IMAGE_TAG .'
                sh 'docker images | grep $IMAGE_NAME'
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
<<<<<<< HEAD
                sh '''
                    echo "$DOCKER_CREDS_PSW" | \
                      docker login $REGISTRY -u "$DOCKER_CREDS_USR" \
                      --password-stdin
                    docker tag $IMAGE $REGISTRY/$IMAGE
                    docker push $REGISTRY/$IMAGE
                '''
=======
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDS,
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                        docker tag  $IMAGE_NAME:$IMAGE_TAG $REGISTRY/$REG_USER/$IMAGE_NAME:$IMAGE_TAG
                        docker push $REGISTRY/$REG_USER/$IMAGE_NAME:$IMAGE_TAG
                    '''
                }
>>>>>>> 6bc0bcf (Pipeline CD Docker)
            }
        }

        stage('Déploiement MySQL') {
            steps {
                sh '''
                    # Réseau commun mysql <-> backend-app
                    docker network inspect $NETWORK >/dev/null 2>&1 || docker network create $NETWORK

                    # Lancer MySQL (ou le redémarrer s'il existe déjà, pour garder les données)
                    if [ -n "$(docker ps -aq -f name=^mysql$)" ]; then
                        docker start mysql
                        docker network connect $NETWORK mysql 2>/dev/null || true
                    else
                        docker run -d --name mysql \
                            --network $NETWORK \
                            -e MYSQL_ROOT_PASSWORD=$MYSQL_ROOT_PWD \
                            -e MYSQL_DATABASE=$MYSQL_DB \
                            -v mysql-data:/var/lib/mysql \
                            mysql:8.0
                    fi

                    # Attendre que MySQL soit prêt
                    for i in $(seq 1 30); do
                        if docker exec mysql mysqladmin ping -h localhost -uroot -p"$MYSQL_ROOT_PWD" --silent; then
                            echo "MySQL est prêt"
                            exit 0
                        fi
                        sleep 2
                    done
                    echo "MySQL n'a pas démarré à temps"
                    exit 1
                '''
            }
        }

        stage('Déploiement backend-app') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDS,
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        # 1. Arrêter et supprimer l'ancien conteneur s'il existe
                        docker stop backend-app 2>/dev/null || true
                        docker rm   backend-app 2>/dev/null || true

                        # 2. Récupérer l'image publiée
                        docker pull $REGISTRY/$REG_USER/$IMAGE_NAME:$IMAGE_TAG

                        # 3. Lancer le nouveau conteneur
                        docker run -d --name backend-app \
                            --network $NETWORK \
                            -p $APP_PORT:8080 \
                            -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/$MYSQL_DB?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
                            -e SPRING_DATASOURCE_USERNAME=root \
                            -e SPRING_DATASOURCE_PASSWORD=$MYSQL_ROOT_PWD \
                            $REGISTRY/$REG_USER/$IMAGE_NAME:$IMAGE_TAG
                    '''
                }
            }
        }

        stage('Vérification') {
            steps {
                sh '''
                    # Attendre le démarrage de Spring Boot (max 2 min)
                    for i in $(seq 1 24); do
                        if docker logs backend-app 2>&1 | grep -q "Started"; then
                            break
                        fi
                        sleep 5
                    done

                    echo "===== docker ps ====="
                    docker ps

                    echo "===== docker logs backend-app ====="
                    docker logs backend-app

                    # Échec du pipeline si un conteneur n'est pas lancé ou si le backend n'a pas démarré
                    docker ps --filter "name=^mysql$"       --filter "status=running" | grep -q mysql
                    docker ps --filter "name=^backend-app$" --filter "status=running" | grep -q backend-app
                    docker logs backend-app 2>&1 | grep -q "Started"
                '''
            }
        }
    }
<<<<<<< HEAD
=======

    post {
        always {
            sh 'docker logout $REGISTRY || true'
        }
        success {
            echo "Pipeline CD terminé avec succès : backend-app accessible sur le port ${APP_PORT}"
        }
        failure {
            echo 'Le pipeline a échoué, voir les logs ci-dessus.'
        }
    }
>>>>>>> 6bc0bcf (Pipeline CD Docker)
}
