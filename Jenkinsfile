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
            steps { sh 'mvn clean package -DskipTests' }
        }

        stage('Docker Build') {
            steps { sh 'docker build -t $IMAGE .' }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {