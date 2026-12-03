// ============================================================================
// Auto-Generated Jenkinsfile by Self-Service CI/CD PaaS (Config v15)
// Command Templates: inline-commands.json (Direct Inline CLI Execution)
// Pipeline: boardgame (boardgame) | Mode: Multibranch | Branch: main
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
            sh '''
            REPORT_DIR="${WORKSPACE:-.}/.devforge/reports/sonar"
            mkdir -p "$REPORT_DIR"
            SONAR_START_MS=$(date +%s000 2>/dev/null || echo 0)
            SONAR_EXIT=0
            sonar-scanner -Dsonar.projectKey=my-service-key -Dsonar.projectName="My Service" -Dsonar.sources=. -Dsonar.working.directory=.scannerwork/step_3zepno0gz4 || SONAR_EXIT=$?
            SONAR_END_MS=$(date +%s000 2>/dev/null || echo 0)
            REPORT_TASK_FILE=""
            for cand in ".scannerwork/step_3zepno0gz4/report-task.txt" ".scannerwork/report-task.txt" "target/sonar/report-task.txt" "build/sonar/report-task.txt"; do
              if [ -f "$cand" ]; then REPORT_TASK_FILE="$cand"; break; fi
            done
            CE_TASK_ID=""
            CE_TASK_URL=""
            SERVER_URL="${SONAR_HOST_URL:-}"
            DASHBOARD_URL=""
            RESOLVED_KEY="my-service-key"
            REPORT_B64=""
            if [ -n "$REPORT_TASK_FILE" ]; then
              CE_TASK_ID=$(awk -F= '$1=="ceTaskId"{print substr($0,index($0,"=")+1)}' "$REPORT_TASK_FILE" | head -n1 | tr -d "\r")
              CE_TASK_URL=$(awk -F= '$1=="ceTaskUrl"{print substr($0,index($0,"=")+1)}' "$REPORT_TASK_FILE" | head -n1 | tr -d "\r")
              FOUND_SERVER=$(awk -F= '$1=="serverUrl"{print substr($0,index($0,"=")+1)}' "$REPORT_TASK_FILE" | head -n1 | tr -d "\r")
              [ -n "$FOUND_SERVER" ] && SERVER_URL="$FOUND_SERVER"
              DASHBOARD_URL=$(awk -F= '$1=="dashboardUrl"{print substr($0,index($0,"=")+1)}' "$REPORT_TASK_FILE" | head -n1 | tr -d "\r")
              FOUND_KEY=$(awk -F= '$1=="projectKey"{print substr($0,index($0,"=")+1)}' "$REPORT_TASK_FILE" | head -n1 | tr -d "\r")
              [ -n "$FOUND_KEY" ] && RESOLVED_KEY="$FOUND_KEY"
              REPORT_B64=$(base64 < "$REPORT_TASK_FILE" 2>/dev/null | tr -d "\n\r" || true)
            fi
            SCANNER_STATUS="SUCCESS"
            [ "$SONAR_EXIT" -ne 0 ] && SCANNER_STATUS="FAILED"
            printf '{"stepKey":"%s","stepIndex":%s,"stepName":"%s","stageName":"%s","projectKey":"%s","projectName":"%s","branch":"%s","buildNumber":"%s","commitId":"%s","scannerWorkDir":"%s","scannerExitCode":%s,"scannerStatus":"%s","startedAtMs":%s,"endedAtMs":%s,"ceTaskId":"%s","ceTaskUrl":"%s","serverUrl":"%s","dashboardUrl":"%s","reportTaskB64":"%s"}\n' \
              "step_3zepno0gz4" "0" "SonarQube Scan" "Security" "$RESOLVED_KEY" "My Service" "main" "${BUILD_NUMBER:-0}" "${GIT_COMMIT:-}" ".scannerwork/step_3zepno0gz4" "$SONAR_EXIT" "$SCANNER_STATUS" "$SONAR_START_MS" "$SONAR_END_MS" "$CE_TASK_ID" "$CE_TASK_URL" "$SERVER_URL" "$DASHBOARD_URL" "$REPORT_B64" > "$REPORT_DIR/step_3zepno0gz4.json"
            if [ "$SONAR_EXIT" -ne 0 ]; then exit "$SONAR_EXIT"; fi
            '''
          }
        }
        // Step: SonarQube Quality Gate (QualityGate)
        timeout(time: 5, unit: 'MINUTES') {
          script {
            def qgResult = waitForQualityGate abortPipeline: false
            def qgStatus = (qgResult?.status ?: 'UNKNOWN').toString()
            def qgAbort = true
            sh '''mkdir -p "${WORKSPACE:-.}/.devforge/reports/sonar" && printf '{"stepKey":"step_3zepno0gz4","qgEvaluatedStatus":"'"$qgStatus"'","abortPipeline":'"$qgAbort"',"timeoutMinutes":5}\n' > "${WORKSPACE:-.}/.devforge/reports/sonar/qg-step_3zepno0gz4.json"'''
            if (qgAbort && qgStatus != 'OK') {
              error("SonarQube Quality Gate failed with status: ${qgStatus}")
            }
          }
        }
      }
    }
  }

  post {
    always {
      echo "Completed boardgame on branch main (Config v15)"
      archiveArtifacts artifacts: '.devforge/reports/sonar/**', allowEmptyArchive: true
    }
  }
}