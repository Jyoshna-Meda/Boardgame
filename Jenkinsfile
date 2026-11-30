// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v19)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: single-infra (single_infra) | Mode: SingleBranch | Branch: main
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
    PIPELINE_NAME = "single-infra"
    PIPELINE_MODE = "SingleBranch"
    TARGET_BRANCH = "main"
    SONARQUBE_SERVER = "sonar-server"
    SONAR_TOKEN = credentials('sonarqube-token')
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
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        withSonarQubeEnv('sonar-server') {
          withEnv(["PATH+SONAR=${tool 'SonarScanner'}/bin"]) {
            sh 'sonar-scanner -Dsonar.projectKey=my-service-key -Dsonar.projectName="My Service" -Dsonar.sources=.'
          }
        }
        // Step: SonarQube Quality Gate (QualityGate)
        timeout(time: 15, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
      }
    }

    // Branch Stage for "main"
    stage('Artifact Management') {
      steps {
        // Step: Maven Deploy to Nexus (MavenDeployNexus)
        withCredentials([usernamePassword(credentialsId: 'nexus_publish_pwd', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
          sh 'mvn -s settings.xml -DaltDeploymentRepository=maven-releases::default::https://nexus.tenant-sub-b344873066-nexus.svc/repository/maven-releases/ deploy'
        }
      }
    }
  }

  post {
    always {
      echo "Completed single-infra on branch main (Config v19)"
    }
  }
}