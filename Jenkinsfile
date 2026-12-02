// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v3)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: boardgame (boardgame) | Mode: Multibranch | Branch: main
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
    APP_ENV = "production"
    IMAGE_NAME = "ci-sub-b344873066/boardgame"
    IMAGE_TAG = "1.0"
    HARBOR_URL = "http://10.0.1.6:30083"
    HARBOR_CREDENTIALS = "harbor-credentials"
    PIPELINE_NAME = "boardgame"
    PIPELINE_MODE = "Multibranch"
    TARGET_BRANCH = "main"
    SONARQUBE_SERVER = "sonar-server"
    SONAR_TOKEN = credentials('sonarqube-token')
    APP_LANGUAGE = "Java"
    BUILD_TOOL = "Maven"
    RUNTIME_VERSION = "21"
    DEPLOY_ENV = "Production US-East"
    DOCKER_IMAGE_TAG = "main-${BUILD_NUMBER}"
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
      }
    }

    // Branch Stage for "main"
    stage('Containerization') {
      steps {
        // Step: Docker Build & Tag (DockerBuildAndTag)
        sh "echo 'Kaniko build configured: ci-sub-b344873066/boardgame:1.0 (dockerfile=${DOCKERFILE_PATH}, context=.)'"
        // Step: Docker Push (DockerPush)
        withCredentials([usernamePassword(credentialsId: 'harbor-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh 'echo "$DOCKER_PASS" | docker login http://10.0.1.6:30083 -u "$DOCKER_USER" --password-stdin'
          sh "/kaniko/executor ${DOCKERFILE_FLAG} --context=${BUILD_CONTEXT} ${TARGET_STAGE_FLAG} ${CACHE_FLAG} ${BUILD_ARGS_FLAGS} --destination=http://10.0.1.6:30083/ci-sub-b344873066/boardgame:1.0 --insecure --skip-tls-verify"
        }
      }
    }
  }

  post {
    always {
      echo "Completed boardgame on branch main (Config v3)"
    }
  }
}