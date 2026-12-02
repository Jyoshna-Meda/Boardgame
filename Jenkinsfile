// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v6)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: test (test) | Mode: SingleBranch | Branch: main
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
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    PIPELINE_NAME = "test"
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
          sh 'MAVEN_SETTINGS=$(mktemp); trap \'rm -f "$MAVEN_SETTINGS"\' EXIT; printf \'%s\\n\' \'<settings><servers><server><id>maven-releases</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server><server><id>maven-snapshots</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server></servers></settings>\' > "$MAVEN_SETTINGS"; mvn -s "$MAVEN_SETTINGS" -DaltReleaseDeploymentRepository=maven-releases::default::http://nexus.tenant-sub-b344873066-nexus.svc:8081/repository/maven-releases/ -DaltSnapshotDeploymentRepository=maven-snapshots::default::http://nexus.tenant-sub-b344873066-nexus.svc:8081/repository/maven-snapshots/ clean deploy'
        }
      }
    }
  }

  post {
    always {
      echo "Completed test on branch main (Config v6)"
    }
  }
}