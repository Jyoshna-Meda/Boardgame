// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v3)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: java-pipeline (java_pipeline) | Mode: SingleBranch | Branch: main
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
    - name: kaniko
      image: gcr.io/kaniko-project/executor:debug
      workingDir: /home/jenkins/agent
      command:
        - /busybox/sh
        - -c
        - "mkdir -p /bin && ln -sf /busybox/* /bin/ && while true; do /busybox/sleep 3600; done"
      tty: true
'''
    }
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 60, unit: 'MINUTES')
  }

  environment {
    IMAGE_NAME = "myapp"
    IMAGE_TAG = "1.0"
    PIPELINE_NAME = "java-pipeline"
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
        container('maven') {
          sh 'mvn clean test package'
        }
      }
    }

    // Branch Stage for "main"
    stage('Security') {
      steps {
        // Step: SonarQube Scan (SonarQubeScan)
        container('maven') {
          withSonarQubeEnv('sonar-server') {
            sh 'mvn sonar:sonar -Dsonar.projectKey=java_pipeline -Dsonar.projectName="java-pipeline" -Dsonar.sources=src/main/java -Dsonar.tests=src/test/java -Dsonar.java.binaries=target/classes -Dsonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml'
          }
        }
      }
    }

    // Branch Stage for "main"
    stage('Containerization') {
      steps {
        // Step: Docker Build & Tag (DockerBuildAndTag)
        container('kaniko') {
          sh '/kaniko/executor --dockerfile=Dockerfile --context=. --destination=myapp:1.0 --no-push'
        }
      }
    }
  }

  post {
    always {
      echo "Completed java-pipeline on branch main (Config v3)"
    }
  }
}