// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v1)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: approve (approve) | Mode: SingleBranch | Branch: main
// ============================================================================

pipeline {
  agent {
    label 'java-agent'
  }

  tools {
    maven 'maven3'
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
    stage('Build') {
      steps {
        // Step: Maven Build (MavenBuild)
        sh 'mvn package'
      }
    }

    // Branch Stage for "main"
    stage('Approval') {
      steps {
        // Step: Manual Approval (ManualApproval)
        catchError(buildResult: null, stageResult: 'UNSTABLE') {
          emailext(
            to: 'medajyoshna28@gmail.com',
            cc: 'medajyoshna28@gmail.com',
            subject: "could u please approve this stage - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            mimeType: 'text/html',
            body: """
        <p>Pipeline <b>${env.JOB_NAME}</b> build <b>#${env.BUILD_NUMBER}</b> on branch <b>${env.BRANCH_NAME ?: env.TARGET_BRANCH}</b> requires approval.</p>
        <p>approval permisiion</p>
        <p><a href="${env.BUILD_URL}input/">Review and Approve / Reject</a></p>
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
  }

  post {
    always {
      echo "Completed approve on branch main (Config v1)"
    }
  }
}