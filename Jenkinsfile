pipeline {
    agent any

    environment {
        // --- Image Docker ---
        IMAGE_NAME   = 'backend-app'
        IMAGE_TAG    = 'latest'

        // --- Registre Docker privé local ---
        REGISTRY     = 'localhost:5000'
        DOCKER_CREDS = 'registry-credentials'   // ID du credential Jenkins (Username with password)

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
                    url: 'https://github.com/rebaiaziz100-gif/devops-gestion-projets.git'
            }
        }

        stage('Build & Test Maven') {
            steps {
                dir('backend') {
                    sh 'mvn clean package -DskipTests'
                    sh 'ls -l target/*.jar'
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    # Dockerfile dans backend/ ou à la racine du dépôt
                    if [ -f backend/Dockerfile ]; then DF=backend/Dockerfile; else DF=Dockerfile; fi
                    docker build -t $IMAGE_NAME:$IMAGE_TAG -f $DF backend
                '''
                sh 'docker images | grep $IMAGE_NAME'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: env.DOCKER_CREDS,
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        # Démarrer le registre privé s'il n'est pas lancé
                        if [ -z "$(docker ps -q -f name=^registry$)" ]; then
                            docker start registry 2>/dev/null || \
                            docker run -d -p 5000:5000 --restart=always --name registry registry:2
                            sleep 3
                        fi
                        echo "$REG_PASS" | docker login $REGISTRY -u "$REG_USER" --password-stdin
                        docker tag  $IMAGE_NAME:$IMAGE_TAG $REGISTRY/$IMAGE_NAME:$IMAGE_TAG
                        docker push $REGISTRY/$IMAGE_NAME:$IMAGE_TAG
                    '''
                }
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
                        docker pull $REGISTRY/$IMAGE_NAME:$IMAGE_TAG

                        # 3. Lancer le nouveau conteneur
                        docker run -d --name backend-app \
                            --network $NETWORK \
                            -p $APP_PORT:8080 \
                            -e SPRING_DATASOURCE_URL="jdbc:mysql://mysql:3306/$MYSQL_DB?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true" \
                            -e SPRING_DATASOURCE_USERNAME=root \
                            -e SPRING_DATASOURCE_PASSWORD=$MYSQL_ROOT_PWD \
                            $REGISTRY/$IMAGE_NAME:$IMAGE_TAG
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
}