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
    - name: trivy
      image: aquasec/trivy:latest
      workingDir: /home/jenkins/agent
      command:
        - sleep
        - "8640000"
      tty: true
'''
    }
  }

  options {
    timestamps()
    disableConcurrentBuilds()
    timeout(time: 1500, unit: 'MINUTES')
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
        container('maven') {
          withCredentials([usernamePassword(credentialsId: 'nexus-credentials', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
            sh 'MAVEN_SETTINGS=$(mktemp); trap \'rm -f "$MAVEN_SETTINGS"\' EXIT; printf \'%s\\n\' \'<settings><servers><server><id>maven-releases</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server><server><id>maven-snapshots</id><username>${env.NEXUS_USER}</username><password>${env.NEXUS_PASS}</password></server></servers></settings>\' > "$MAVEN_SETTINGS"; mvn -s "$MAVEN_SETTINGS" -DaltReleaseDeploymentRepository=maven-releases::default::http://nexus.tenant-sub-726208eefc-nexus.svc:8081/repository/maven-releases/ -DaltSnapshotDeploymentRepository=maven-snapshots::default::http://nexus.tenant-sub-726208eefc-nexus.svc:8081/repository/maven-snapshots/ clean deploy'
          }
        }
      }
    }

    // Branch Stage for "main"
    stage('Containerization') {
      steps {
        // Step: Docker Push (DockerPush)
        container('kaniko') {
          withCredentials([usernamePassword(credentialsId: 'harbor-robot-sub-726208eefc', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
            sh '''
              mkdir -p /kaniko/.docker
              trap 'rm -f /kaniko/.docker/config.json' EXIT
              AUTH=$(printf '%s:%s' "$DOCKER_USER" "$DOCKER_PASS" | base64 | tr -d '\n')
              printf '{"auths":{"%s":{"auth":"%s"}}}\n' "10.0.1.18:30083" "$AUTH" > /kaniko/.docker/config.json
              /kaniko/executor --dockerfile=Dockerfile --context=. --cache=true --destination=10.0.1.18:30083/ci-sub-726208eefc/myapp:1.0 --insecure
            '''
          }
        }
      }
    }

    // Branch Stage for "main"
    stage('Security-imagescan') {
      steps {
        // Step: Trivy Image Scan (TrivyImageScan)
        container('trivy') {
          sh 'trivy image --format table -o trivy-image-report.html myapp:1.0'
          sh 'trivy image --format json --output trivy-image-report.json myapp:1.0'
        }
        archiveArtifacts artifacts: 'trivy-image-report.json,trivy-image-report.html', allowEmptyArchive: true
      }
    }

    // Branch Stage for "main"
    stage('Approval') {
      steps {
        // Step: Manual Approval (ManualApproval)
        catchError(buildResult: null, stageResult: 'UNSTABLE') {
          emailext(
            to: 'medajyoshna5@gmail.com',
            subject: "Approval Required - Manual Release Sign-off - ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            mimeType: 'text/html',
            body: """
        <p>Pipeline <b>${env.JOB_NAME}</b> build <b>#${env.BUILD_NUMBER}</b> on branch <b>${env.BRANCH_NAME ?: env.TARGET_BRANCH}</b> requires approval.</p>
        <p>Please review upstream build &amp; security results before proceeding.</p>
        <p><a href="https://filing-festival-shriek.ngrok-free.dev/approvals/review?pipeline=pipe_93814438ae0345&branch=${env.BRANCH_NAME ?: env.TARGET_BRANCH ?: env.GIT_BRANCH ?: ''}&build=${env.BUILD_NUMBER}&stage=Approval&gate=approval">Review and Approve / Reject</a></p>
      """
          )
        }
        timeout(time: 24, unit: 'HOURS') {
          input(
            message: 'Please review upstream build & security results before proceeding.',
            ok: 'Approve',
            submitter: 'ciuser'
          )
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