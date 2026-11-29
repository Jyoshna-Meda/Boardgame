// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v11)
// Shared Library: https://github.com/Jyoshna-Meda/jenkins-shared (Jenkins-shared-Library)
// Pipeline: single-infra (single_infra) | Mode: SingleBranch | Branch: main
// ============================================================================
@Library('Jenkins-shared-Library') _

pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    PIPELINE_NAME = "single-infra"
    PIPELINE_MODE = "SingleBranch"
    TARGET_BRANCH = "main"
  }

  stages {
    // Branch Stage for "main"
    stage('Build') {
      steps {
        // Step: Maven Build (MavenBuild)
        setupTool('maven')
        buildApp('maven')
      }
    }

    // Branch Stage for "main"
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        SonarAnalysis(projectName: 'My Service', projectKey: 'my-service-key')
      }
    }
  }

  post {
    always {
      echo "Completed single-infra on branch main (Config v11)"
    }
  }
}