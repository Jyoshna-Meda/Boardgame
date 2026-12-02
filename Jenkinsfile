// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v5)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: boardgame (boardgame) | Mode: Multibranch | Branch: main
// ============================================================================

pipeline {
  agent {
    kubernetes {
      yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
    - name: kaniko
      image: gcr.io/kaniko-project/executor:debug
      command:
        - /busybox/sh
        - -c
        - "mkdir -p /bin && ln -sf /busybox/* /bin/ && while true; do /busybox/sleep 3600; done"
      tty: true
'''
    }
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
        echo 'Kaniko build configured: ci-sub-b344873066/boardgame:1.0 (dockerfile=Dockerfile, context=.) — executed in Docker Push step'
        // Step: Docker Push (DockerPush)
        container('kaniko') {
          withCredentials([usernamePassword(credentialsId: 'harbor-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh '''
              mkdir -p /kaniko/.docker
              AUTH=$(printf '%s:%s' "$DOCKER_USER" "$DOCKER_PASS" | base64 | tr -d '\n')
              printf '{"auths":{"%s":{"auth":"%s"}}}\n' "http://10.0.1.6:30083" "$AUTH" > /kaniko/.docker/config.json
              /kaniko/executor --dockerfile=Dockerfile --context=. --cache=true --destination=10.0.1.6:30083/ci-sub-b344873066/boardgame:1.0 --insecure --skip-tls-verify
            '''
          }
        }
      }
    }
  }

  post {
    always {
      echo "Completed boardgame on branch main (Config v5)"
    }
  }
}