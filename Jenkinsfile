pipeline {
  agent any

  environment {
    AWS_REGION        = 'ap-south-1'
    EKS_CLUSTER_NAME  = 'blogapp-eks'
    K8S_NAMESPACE     = 'blogapp'
    IMAGE_TAG         = "${BUILD_NUMBER}"
    ECR_REGISTRY      = "${env.AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
    BACKEND_REPO      = 'blogapp-backend'
    FRONTEND_REPO     = 'blogapp-frontend'
    SONAR_PROJECT_KEY = 'blogapp'
  }

  stages {
    stage('1. Checkout') {
      steps {
        checkout scm
      }
    }

    stage('2. Build') {
      steps {
        sh '''
          cd backend && npm install
          cd ../frontend && npm ci && npm run build
        '''
      }
    }

    stage('3. Test') {
      steps {
        sh '''
          cd backend && npm test || true
        '''
      }
    }

    stage('4. SonarQube Analysis') {
      steps {
        withSonarQubeEnv('SonarQube') {
          sh '''
            sonar-scanner \
              -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
              -Dsonar.sources=frontend/src,backend/src
          '''
        }
      }
    }

    stage('5. Quality Gate') {
      steps {
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: false
        }
      }
    }

    stage('6. Docker Build') {
      steps {
        sh '''
          docker build -t ${BACKEND_REPO}:${IMAGE_TAG} ./backend
          docker build -t ${FRONTEND_REPO}:${IMAGE_TAG} ./frontend
        '''
      }
    }

    stage('7. Trivy Scan') {
      steps {
        sh '''
          trivy image --severity HIGH,CRITICAL --exit-code 0 ${BACKEND_REPO}:${IMAGE_TAG}
          trivy image --severity HIGH,CRITICAL --exit-code 0 ${FRONTEND_REPO}:${IMAGE_TAG}
        '''
      }
    }

    stage('8. Image Versioning') {
      steps {
        sh '''
          docker tag ${BACKEND_REPO}:${IMAGE_TAG} ${ECR_REGISTRY}/${BACKEND_REPO}:${IMAGE_TAG}
          docker tag ${FRONTEND_REPO}:${IMAGE_TAG} ${ECR_REGISTRY}/${FRONTEND_REPO}:${IMAGE_TAG}
        '''
      }
    }

    stage('9. Push to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}
          docker push ${ECR_REGISTRY}/${BACKEND_REPO}:${IMAGE_TAG}
          docker push ${ECR_REGISTRY}/${FRONTEND_REPO}:${IMAGE_TAG}
        '''
      }
    }

    stage('10. EKS Deployment') {
      steps {
        sh '''
          aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER_NAME}
          sed -i "s|BACKEND_IMAGE_PLACEHOLDER|${ECR_REGISTRY}/${BACKEND_REPO}:${IMAGE_TAG}|g" k8s/03-backend.yaml
          sed -i "s|FRONTEND_IMAGE_PLACEHOLDER|${ECR_REGISTRY}/${FRONTEND_REPO}:${IMAGE_TAG}|g" k8s/04-frontend.yaml
          kubectl apply -f k8s/00-namespace-config.yaml
          kubectl apply -f k8s/02-mysql-statefulset.yaml
          kubectl apply -f k8s/03-backend.yaml
          kubectl apply -f k8s/04-frontend.yaml
        '''
      }
    }

    stage('11. Deployment Validation') {
      steps {
        sh '''
          kubectl rollout status statefulset/mysql -n ${K8S_NAMESPACE} --timeout=180s
          kubectl rollout status deployment/backend -n ${K8S_NAMESPACE} --timeout=180s
          kubectl rollout status deployment/frontend -n ${K8S_NAMESPACE} --timeout=180s
          kubectl get all -n ${K8S_NAMESPACE}
        '''
      }
    }
  }
}