pipeline {
  agent any

  /*
    If later you configure Maven in Jenkins GUI:
    Manage Jenkins → Tools → Maven → Add Maven → Name: Maven 3.8.1
    then you can uncomment this:

    tools {
      maven 'Maven 3.8.1'
    }
  */

  environment {
    // image that will be pushed to Docker Hub
    DOCKER_IMAGE = "bharatmishra45/sample-java-app:${BUILD_NUMBER}"

    // your AWS/EKS details
    AWS_REGION  = "ap-south-1"
    EKS_CLUSTER = "demo-eks"

    // optional: helps in logs
    APP_DEPLOYMENT = "sample-app-deployment"
    APP_CONTAINER  = "sample-app"
  }

  stages {

    stage('Checkout') {
      steps {
        // public repo – no creds needed
        git branch: 'main', url: 'https://github.com/bharatmishra45/sample-java-app.git'
      }
    }

    stage('Build with Maven') {
      steps {
        // uses system maven (already installed on EC2)
        sh 'mvn -version'
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Docker Build') {
      steps {
        // build image tag from env
        sh 'docker build -t $DOCKER_IMAGE .'
      }
    }

    stage('Docker Login & Push') {
      steps {
        // docker-hub-creds must exist in Jenkins
        withDockerRegistry([credentialsId: 'docker-hub-creds', url: 'https://index.docker.io/v1/']) {
          sh 'docker push $DOCKER_IMAGE'
        }
      }
    }

    stage('Configure kubectl') {
      steps {
        // aws-creds must exist in Jenkins (username = AWS_ACCESS_KEY_ID, password = AWS_SECRET_ACCESS_KEY)
        withCredentials([usernamePassword(
            credentialsId: 'aws-creds',
            usernameVariable: 'AWS_ACCESS_KEY_ID',
            passwordVariable: 'AWS_SECRET_ACCESS_KEY'
        )]) {
          sh '''
            set -e
            aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
            aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
            aws configure set default.region ${AWS_REGION}
            aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}
            kubectl get nodes
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        // assumes you've already applied k8s/deployment.yaml once
        sh '''
          set -e
          kubectl set image deployment/${APP_DEPLOYMENT} ${APP_CONTAINER}=$DOCKER_IMAGE --record
          kubectl rollout status deployment/${APP_DEPLOYMENT}
        '''
      }
    }
  }

  post {
    success {
      echo "✅ Deployment succeeded: $DOCKER_IMAGE"
    }
    failure {
      echo "❌ Pipeline failed. Check which stage errored."
    }
  }
}
