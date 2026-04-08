pipeline {
    agent any

    environment {
        KUBECONFIG = '/home/rgukt-basar/.kube/config'
        MINIKUBE_HOME = '/home/rgukt-basar/.minikube'
    }

    stages {

        stage('Checkout from GitHub') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Aravind-Mamidala/node-docker-app-kubernetes.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                docker build -t my-k8s-application:${BUILD_NUMBER} .
                docker tag my-k8s-application:${BUILD_NUMBER} bunny1007/my-k8s-application:latest
                '''
            }
        }

        stage('Push Docker Image') {
            steps {
                sh 'docker push bunny1007/my-k8s-application:latest'
            }
        }



        stage('Start Minikube') {
            steps {
                sh '''
                echo "Checking Minikube under rgukt-basar..."

                sudo -u rgukt-basar bash -c '
                if ! minikube status | grep -q "apiserver: Running"; then
                    echo "Starting Minikube..."
                    minikube start --driver=docker --memory=2048 --cpus=2
                else
                    echo "Minikube already running"
                fi
                '
                '''
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                # Load latest image into Minikube
                minikube image load bunny1007/my-k8s-application:latest
                '''
            }
        }

        stage('Verify Kubernetes Access') {
            steps {
                sh '''
                echo "Using kubeconfig: $KUBECONFIG"
                kubectl get nodes
                '''
            }
        }

        stage('Update Kubernetes') {
            steps {
                sh '''
                # Update deployment image
                sed -i "s|image:.*|image: bunny1007/my-k8s-application:latest|g" k8s/deployment.yaml
                '''
            }
        }


        stage('Apply Kubernetes Resources') {
            steps {
                sh '''
                kubectl apply -f k8s/deployment.yaml
                kubectl apply -f k8s/service.yaml
                kubectl rollout status deployment/my-k8s-app-deployment
                echo "Resources applied successfully"
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                echo "Fetching service URL..."
                URL=$(minikube service my-k8s-app-service --url)

                echo "Service URL: $URL"

                echo "Checking application health..."
                curl -f $URL || exit 1
                '''
            }
        }
    }
}