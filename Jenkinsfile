// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v2)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: infra-one (infra_one) | Mode: SingleBranch | Branch: main
// ============================================================================

pipeline {
  agent any

  tools {
    maven 'maven3'
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    PIPELINE_NAME = "infra-one"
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
    stage('Artifact Management') {
      steps {
        // Step: Maven Deploy to Nexus (MavenDeployNexus)
        withCredentials([usernamePassword(credentialsId: 'nexus-credentials', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
          sh 'mvn -s settings.xml -DaltDeploymentRepository=maven-releases::default::https://nexus.acme-internal.io/repository/maven-releases/ deploy'
        }
      }
    }
  }

  post {
    always {
      echo "Completed infra-one on branch main (Config v2)"
    }
  }
}