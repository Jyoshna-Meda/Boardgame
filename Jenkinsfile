// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v3)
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
          sh 'if [ -f "settings.xml" ]; then MAVEN_SETTINGS="settings.xml"; else MAVEN_SETTINGS=$(mktemp); trap \'rm -f "$MAVEN_SETTINGS"\' EXIT; printf \'%s\\n\' \'<settings><servers><server><id>maven-releases</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server><server><id>maven-snapshots</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server></servers></settings>\' > "$MAVEN_SETTINGS"; fi; mvn -s "$MAVEN_SETTINGS" -DaltDeploymentRepository=maven-releases::default::http://nexus.tenant-sub-b344873066-nexus.svc:8081/repository/maven-releases/ deploy'
        }
      }
    }
  }

  post {
    always {
      echo "Completed infra-one on branch main (Config v3)"
    }
  }
}