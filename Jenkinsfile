pipeline {
  agent any

  environment {
    DOCKERHUB_CREDS = 'dockerhub-creds'     // Jenkins credential ID
    EC2_SSH_CRED = 'ec2-ssh-key'            // SSH private key credential ID
    DOCKER_IMAGE = "yourdockerhubusername/obul_profile"
    EC2_HOST = "ec2-public-ip-or-dns"
    EC2_USER = "ubuntu"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build') {
      steps {
        sh "docker build -t ${DOCKER_IMAGE}:latest ."
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: "${DOCKERHUB_CREDS}", usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker tag ${DOCKER_IMAGE}:latest ${DOCKER_IMAGE}:latest
            docker push ${DOCKER_IMAGE}:latest
          '''
        }
      }
    }

    stage('Deploy to EC2') {
      steps {
        sshagent (credentials: ["${EC2_SSH_CRED}"]) {
          sh """
            ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} \\
              'docker pull ${DOCKER_IMAGE}:latest && \\
               docker stop obul_profile || true && \\
               docker rm obul_profile || true && \\
               docker run -d --name obul_profile -p 5000:5000 --restart unless-stopped \\
                 -e MONGO_URI="mongodb://localhost:27017/" ${DOCKER_IMAGE}:latest'
          """
        }
      }
    }
  }
}
