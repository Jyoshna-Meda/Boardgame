// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v6)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: approve (approve) | Mode: SingleBranch | Branch: main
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
    PIPELINE_NAME = "approve"
    PIPELINE_MODE = "SingleBranch"
    TARGET_BRANCH = "main"
  }

  stages {
    // Branch Stage for "main"
    stage('Approval') {
      steps {
        // Step: Manual Approval (ManualApproval)
        catchError(buildResult: null, stageResult: 'UNSTABLE') {
          emailext(
            to: 'nagothunandini77@gmail.com',
            subject: "Approval Required - Manual Release Sign-off - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            mimeType: 'text/html',
            body: """
        <p>Pipeline <b>${env.JOB_NAME}</b> build <b>#${env.BUILD_NUMBER}</b> on branch <b>${env.BRANCH_NAME ?: env.TARGET_BRANCH}</b> requires approval.</p>
        <p>Please review upstream build &amp; security results before proceeding.</p>
        <p><a href="https://filing-festival-shriek.ngrok-free.dev/approvals/review?pipeline=pipe_cbff28984ddf40&branch=${env.BRANCH_NAME ?: env.TARGET_BRANCH ?: env.GIT_BRANCH ?: ''}&build=${env.BUILD_NUMBER}&stage=Approval&gate=approval">Review and Approve / Reject</a></p>
      """
          )
        }
        timeout(time: 24, unit: 'HOURS') {
          input(
            message: 'Please review upstream build & security results before proceeding.',
            ok: 'Approve',
            submitter: 'sre-lead'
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
      echo "Completed approve on branch main (Config v6)"
    }
  }
}