pipeline {
    agent any

    environment {
        // --- Image Docker ---
        IMAGE_NAME   = 'backend-app'
        IMAGE_TAG    = 'latest'

        // --- Registre Docker privé local ---
        REGISTRY     = 'localhost:5000'
        DOCKER_CREDS = 'registry-credentials'   // ID du credential Jenkins (Username with password)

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

        stage('Déploiement Docker Compose') {
            steps {
                sh '''
                    # Supprimer les anciens conteneurs lancés avec docker run (évite le conflit de noms)
                    docker rm -f mysql backend-app 2>/dev/null || true

                    # Redéployer MySQL + backend-app avec docker-compose
                    docker-compose down || true
                    docker-compose pull backend-app
                    docker-compose up -d
                    docker-compose ps
                '''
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