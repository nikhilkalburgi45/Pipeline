pipeline {
  agent any

  environment {
    DEMO_VAR = "demo-value"
  }

  options {
    timeout(time: 20, unit: 'MINUTES')
    buildDiscarder(logRotator(numToKeepStr: '10'))
  }

  stages {
    stage('Checkout') {
      steps {
        // checkout from the configured SCM in the job
        checkout scm
        echo "Checked out ${env.GIT_COMMIT ?: 'local-repo'}"
      }
    }

    stage('Prepare') {
      steps {
        echo "Preparing workspace"
        sh 'ls -la'
      }
    }

    stage('Run App') {
      steps {
        echo "Running demo app"
        sh './app.sh'
      }
    }

    stage('Test') {
      steps {
        echo "Running tests"
        sh './test.sh'
      }
    }
  }

  post {
    success {
      echo "Pipeline finished successfully"
    }
    failure {
      echo "Pipeline failed. Check console output."
    }
    always {
      echo "Cleanup or notification step"
    }
  }
}
