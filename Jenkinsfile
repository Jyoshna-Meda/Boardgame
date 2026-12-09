// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v13)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: approve (approve) | Mode: Multibranch | Branch: main
// ============================================================================

pipeline {
  agent {
    kubernetes {
      defaultContainer 'jnlp'
      yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: jnlp
      image: jenkins/inbound-agent:latest
      workingDir: /home/jenkins/agent
    - name: maven
      image: maven:3.9-eclipse-temurin-21
      workingDir: /home/jenkins/agent
      command:
        - /bin/sh
        - -c
        - "sleep 8640000"
      tty: true
'''
    }
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 1500, unit: 'MINUTES')
  }

  environment {
    APP_ENV = "production"
    PIPELINE_NAME = "approve"
    PIPELINE_MODE = "Multibranch"
    TARGET_BRANCH = "main"
    APP_LANGUAGE = "Java"
    BUILD_TOOL = "Maven"
    RUNTIME_VERSION = "21"
    DEPLOY_ENV = "Production US-East"
    DOCKER_IMAGE_TAG = "main-${BUILD_NUMBER}"
  }

  stages {
    // Branch Stage for "main"
    stage('Approval') {
      steps {
        // Step: Manual Approval (ManualApproval)
        catchError(buildResult: null, stageResult: 'UNSTABLE') {
          emailext(
            to: 'medajyoshna5@gmail.com',
            subject: "Approval Required - Manual Release Sign-off - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            mimeType: 'text/html',
            body: """
        <p>Pipeline <b>${env.JOB_NAME}</b> build <b>#${env.BUILD_NUMBER}</b> on branch <b>${env.BRANCH_NAME ?: env.TARGET_BRANCH}</b> requires approval.</p>
        <p>Please review upstream build &amp; security results before proceeding.</p>
        <p><a href="https://filing-festival-shriek.ngrok-free.dev/approvals/review?pipeline=pipe_a1dccf2bf40643&branch=${env.BRANCH_NAME ?: env.TARGET_BRANCH ?: env.GIT_BRANCH ?: ''}&build=${env.BUILD_NUMBER}&stage=Approval&gate=approval">Review and Approve / Reject</a></p>
      """
          )
        }
        timeout(time: 24, unit: 'HOURS') {
          input(
            message: 'Please review upstream build & security results before proceeding.',
            ok: 'Approve',
            submitter: 'ciuser'
          )
        }
      }
    }

    // Branch Stage for "main"
    stage('Build') {
      steps {
        // Step: Maven Build (MavenBuild)
        container('maven') {
          sh 'mvn package'
        }
      }
    }
  }

  post {
    always {
      echo "Completed approve on branch main (Config v13)"
    }
  }
}