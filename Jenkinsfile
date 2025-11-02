pipeline {
  agent any

  // Make sure in Jenkins → Manage Jenkins → Global Tool Configuration
  // you have a Maven install named exactly: Maven 3.8.1
  tools {
    maven 'Maven 3.8.1'
  }

  environment {
    // image that will be pushed to Docker Hub
    DOCKER_IMAGE = "bharatmishra45/sample-java-app:${BUILD_NUMBER}"
    // your AWS/EKS details
    AWS_REGION   = "ap-south-1"
    EKS_CLUSTER  = "demo-eks"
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
        sh 'mvn clean package -DskipTests'
      }
    }

    stage('Docker Build') {
      steps {
        sh 'docker build -t $DOCKER_IMAGE .'
      }
    }

    stage('Docker Login & Push') {
      steps {
        // docker-hub-creds must exist in Jenkins (username = your Docker Hub, password = token)
        withDockerRegistry([credentialsId: 'docker-hub-creds', url: 'https://index.docker.io/v1/']) {
          sh 'docker push $DOCKER_IMAGE'
        }
      }
    }

    stage('Configure kubectl') {
      steps {
        // aws-creds must exist in Jenkins (username = AWS_ACCESS_KEY_ID, password = AWS_SECRET_ACCESS_KEY)
        withCredentials([usernamePassword(credentialsId: 'aws-creds', usernameVariable: 'AWS_ACCESS_KEY_ID', passwordVariable: 'AWS_SECRET_ACCESS_KEY')]) {
          sh '''
            aws configure set aws_access_key_id $AWS_ACCESS_KEY_ID
            aws configure set aws_secret_access_key $AWS_SECRET_ACCESS_KEY
            aws configure set default.region ${AWS_REGION}
            aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}
          '''
        }
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        // this assumes you already did: kubectl apply -f k8s/deployment.yaml
        sh '''
          kubectl set image deployment/sample-app-deployment sample-app=$DOCKER_IMAGE --record
          kubectl rollout status deployment/sample-app-deployment
        '''
      }
    }
  }
}
