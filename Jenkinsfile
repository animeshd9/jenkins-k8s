
pipeline {
    agent {
        kubernetes {
            defaultContainer 'node'
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: node
      image: node:22-bookworm
      command:
        - sleep
      args:
        - 99d
      tty: true
'''
        }
    }

    stages {
        stage('Check Agent') {
            steps {
                sh '''
                    echo "Running inside Kubernetes agent!"
                    hostname
                    node --version
                    npm --version
                '''
            }
        }

        stage('Check Kubernetes') {
            steps {
                sh 'echo "Agent pod: $HOSTNAME"'
            }
        }
    }
}
