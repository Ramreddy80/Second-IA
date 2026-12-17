
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven'
    }

    environment {
        IMAGE_NAME = 'ramreddy80/combined-ci-cd-project'
        IMAGE_TAG = '1.0'
        SONAR_PROJECT_KEY = 'Combined-CI-CD-Project'
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                echo 'GitHub source code downloaded successfully'
            }
        }

        stage('Build') {
            steps {
                bat 'mvn -B clean compile'
            }
        }

        stage('JUnit Testing') {
            steps {
                bat 'mvn -B test'
                junit 'target/surefire-reports/*.xml'
            }
        }

        stage('Package') {
            steps {
                bat 'mvn -B package -DskipTests'
                echo 'JAR package created successfully'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Local') {
                    withCredentials([
                        string(
                            credentialsId: 'sonar-token55',
                            variable: 'SONAR_TOKEN'
                        )
                    ]) {
                        bat '''
                            mvn -B sonar:sonar ^
                            -Dsonar.projectKey=%SONAR_PROJECT_KEY% ^
                            -Dsonar.token=%SONAR_TOKEN%
                        '''
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                bat '''
                    docker build -t %IMAGE_NAME%:%IMAGE_TAG% .
                '''
                echo 'Docker image created successfully'
            }
        }

        stage('Docker Hub Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    bat '''
                        @echo off

                        docker logout

                        echo %DOCKER_TOKEN% | docker login -u %DOCKER_USER% --password-stdin

                        if errorlevel 1 (
                            echo Docker Hub login failed!
                            exit /b 1
                        )

                        echo Docker Hub login successful!

                        docker push %IMAGE_NAME%:%IMAGE_TAG%

                        if errorlevel 1 (
                            echo Docker Hub push failed!
                            docker logout
                            exit /b 1
                        )

                        docker logout

                        echo Docker image pushed successfully!
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Build, JUnit Tests, SonarQube Analysis and Docker Hub Push completed!'
        }

        failure {
            echo 'FAILED: Check Jenkins Console Output.'
        }

        always {
            echo 'Pipeline execution completed.'
        }
    }
}
