pipeline {
  agent any

  stages {
    stage('Validate static site') {
      steps {
        sh '''
          test -f index.html
          test -f styles.css
          test -f script.js
          test -f Dockerfile
        '''
      }
    }

    stage('Trivy filesystem scan') {
      steps {
        sh '''
          trivy fs \
            --scanners vuln,secret,misconfig \
            --severity HIGH,CRITICAL \
            --exit-code 1 \
            .
        '''
      }
    }

    stage('Build Docker image') {
      steps {
        script {
          app = docker.build("horizon-institute:${env.BUILD_NUMBER}")
        }
      }
    }

    stage('Smoke test') {
      steps {
        sh 'docker run --rm --entrypoint /bin/sh horizon-institute:${BUILD_NUMBER} -c "test -f /usr/share/nginx/html/index.html"'
      }
    }
  }
}
