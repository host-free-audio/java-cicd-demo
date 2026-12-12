
pipeline {
    agent any

    environment {
        IMAGE_NAME = "java-cicd-demo"
        IMAGE_TAG = "3.0"
        DEPLOYMENT_NAME = "java-apps"
        CONTAINER_NAME = "javaapp-cont"
        KUBECONFIG = "/var/jenkins_home/jenkins-kubeconfig.yaml"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/host-free-audio/java-cicd-demo.git'
            }
        }

        stage('Build with Maven') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${IMAGE_TAG} .'
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl --kubeconfig=$KUBECONFIG \
                    set image deployment/$DEPLOYMENT_NAME \
                    $CONTAINER_NAME=$IMAGE_NAME:$IMAGE_TAG
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl --kubeconfig=$KUBECONFIG \
                    rollout status deployment/$DEPLOYMENT_NAME

                    kubectl --kubeconfig=$KUBECONFIG \
                    get pods -l app=java-apps
                '''
            }
        }
    }
}
