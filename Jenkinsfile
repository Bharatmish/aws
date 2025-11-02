pipeline {
  agent any

  tools {
    maven 'Maven 3.8.1'
  }

  environment {
    // image will look like: docker.io/bharatmishra45/aws:17
    DOCKER_IMAGE = "bharatmishra45/aws:${BUILD_NUMBER}"
    AWS_REGION   = "ap-south-1"
    EKS_CLUSTER  = "demo-eks"
  }

  stages {

    stage('Checkout') {
      steps {
        git branch: 'main', url: 'https://github.com/Bharatmish/aws.git'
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
        withDockerRegistry([credentialsId: 'docker-hub-creds', url: 'https://index.docker.io/v1/']) {
          sh 'docker push $DOCKER_IMAGE'
        }
      }
    }

    stage('Configure kubectl') {
      steps {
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
        sh '''
          kubectl set image deployment/sample-app-deployment sample-app=$DOCKER_IMAGE --record
          kubectl rollout status deployment/sample-app-deployment
        '''
      }
    }
  }
}
