// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v1)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: qwertyuio (qwertyuio) | Mode: Multibranch | Branch: main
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
    APP_ENV = "production"
    IMAGE_NAME = "myapp"
    IMAGE_TAG = "1.0"
    HARBOR_URL = "registry.example.com"
    HARBOR_CREDENTIALS = "harbor-credentials"
    PIPELINE_NAME = "qwertyuio"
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
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        withSonarQubeEnv('sonar-server') {
          withEnv(["PATH+SONAR=${tool 'SonarScanner'}/bin"]) {
            sh 'sonar-scanner -Dsonar.projectKey=my-service-key -Dsonar.projectName="My Service" -Dsonar.sources=src/'
          }
        }
        // Step: Trivy Filesystem Scan (TrivyFSScan)
        container('trivy') {
          sh 'trivy fs --format table -o trivy-fs-report.html .'
          sh 'trivy fs --format json --output trivy-fs-report.json .'
        }
        archiveArtifacts artifacts: 'trivy-fs-report.json,trivy-fs-report.html', allowEmptyArchive: true
        // Step: SonarQube Quality Gate (QualityGate)
        timeout(time: 5, unit: 'MINUTES') {
          waitForQualityGate abortPipeline: true
        }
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

    // Branch Stage for "main"
    stage('Containerization') {
      steps {
        // Step: Docker Build & Tag (DockerBuildAndTag)
        echo 'Kaniko build configured: myapp:1.0 (dockerfile=Dockerfile, context=.) — executed in Docker Push step'
        // Step: Docker Push (DockerPush)
        container('kaniko') {
          withCredentials([usernamePassword(credentialsId: 'harbor-credentials', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh '''
              mkdir -p /kaniko/.docker
              AUTH=$(printf '%s:%s' "$DOCKER_USER" "$DOCKER_PASS" | base64 | tr -d '\n')
              printf '{"auths":{"%s":{"auth":"%s"}}}\n' "registry.example.com" "$AUTH" > /kaniko/.docker/config.json
              /kaniko/executor --dockerfile=Dockerfile --context=. --cache=true --destination=registry.example.com/myapp:1.0 --insecure --skip-tls-verify
            '''
          }
        }
      }
    }

    // Branch Stage for "main"
    stage('Build') {
      steps {
        // Step: Maven Build (MavenBuild)
        sh 'mvn package'
      }
    }
  }

  post {
    always {
      echo "Completed qwertyuio on branch main (Config v1)"
    }
  }
}