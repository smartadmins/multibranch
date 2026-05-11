pipeline {
    agent any

    environment {
        DOCKERHUB_CREDS = credentials('docker-hub-ksudhy')
        IMAGE_NAME = "ksudhy/thesysprosite"
        IMAGE_TAG = "${BUILD_NUMBER}"
    }

    stages {

        stage('Checkout Code') {
            steps {
		git branch: 'main', url: 'https://github.com/smartadmins/multibranch.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh """
                docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .
                docker tag ${IMAGE_NAME}:${IMAGE_TAG} ${IMAGE_NAME}:${IMAGE_TAG}
                """
            }
        }

         stage('Trivy Filesystem Scan') {
            steps {
                sh """
                    trivy fs --format table --severity HIGH,CRITICAL .
                """
            }
        }

        stage('Login to DockerHub') {
            steps {
                sh """
                echo ${DOCKERHUB_CREDS_PSW} | docker login \
                -u ${DOCKERHUB_CREDS_USR} --password-stdin
                """
            }
        }

        stage('Push Docker Image') {
            steps {
                sh """
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                docker push ${IMAGE_NAME}:${IMAGE_TAG}
                """
	    }
        }
	stage('Deploy application') {
            steps {
                sh """
                echo "deploying application . . . " 
                """
            }
        }
<<<<<<< HEAD
	stage('Deploy application in main branch') {
            steps {
                sh """
                echo "deploying application . . . " 
                """
 	   }
       }
}
=======
   }
 
>>>>>>> 3817dc55b566553bf71a90a3e19629ab95159d10
    post {
        always {
            sh 'docker logout || true'
            sh 'docker system prune -f || true'
        }

        success {
            echo "Image pushed successfully: ${IMAGE_NAME}:${IMAGE_TAG}"
        }

        failure {
            echo "Pipeline failed. Check logs."
        }
    }
}
