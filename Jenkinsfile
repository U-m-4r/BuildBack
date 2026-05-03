// Jenkinsfile — BuildBack CI Pipeline
// ─────────────────────────────────────────────────────────────────────────────
// Stages:
//   1. Checkout   — pull this repo from SCM
//   2. Docker Build — build the Docker image from the checked-out commit
//   3. Docker Run   — run the container, capture exit code
//   4. Notify Backend — POST result to the BuildBack /api/record endpoint
//
// Prerequisites on the Jenkins agent:
//   • Docker available on PATH
//   • curl available on PATH
//   • Node.js 18+ available on PATH (only if you want npm steps)
//   • BuildBack backend running at BUILDBACK_URL (default: http://localhost:3000)
//
// Usage:
//   1. Create a new Jenkins Pipeline job.
//   2. Set "Pipeline script from SCM" → point to this repo.
//   3. Set BUILDBACK_URL env var in Jenkins → Manage Jenkins → Configure System.
//   4. Run the job — each run records a build in BuildBack's dashboard.
// ─────────────────────────────────────────────────────────────────────────────

pipeline {
  agent any

  // ── Environment ──────────────────────────────────────────────────────────
  environment {
    // Override via Jenkins → Configure System → Global properties → Env variables
    BUILDBACK_URL = "${env.BUILDBACK_URL ?: 'http://localhost:3000'}"
    IMAGE_NAME    = "buildback-jenkins-${env.BUILD_NUMBER}"
  }

  // ── Options ──────────────────────────────────────────────────────────────
  options {
    timeout(time: 15, unit: 'MINUTES')
    disableConcurrentBuilds()
    timestamps()
  }

  stages {

    // ── Stage 1: Checkout ─────────────────────────────────────────────────
    stage('Checkout') {
      steps {
        script {
          echo "==> Checking out source code…"
          checkout scm
          // Capture the current commit info for the notification payload
          env.COMMIT_HASH = sh(script: 'git rev-parse HEAD', returnStdout: true).trim()
          env.COMMIT_MSG  = sh(
            script: 'git log -1 --pretty=%s',
            returnStdout: true
          ).trim().replaceAll('"', '\\"')    // escape double-quotes for JSON
          env.REPO_NAME   = sh(
            script: 'basename `git rev-parse --show-toplevel`',
            returnStdout: true
          ).trim()
          echo "Repo   : ${env.REPO_NAME}"
          echo "Commit : ${env.COMMIT_HASH.take(7)} — ${env.COMMIT_MSG}"
        }
      }
    }

    // ── Stage 2: Docker Build ─────────────────────────────────────────────
    stage('Docker Build') {
      steps {
        script {
          echo "==> Building Docker image: ${env.IMAGE_NAME}"
          // Capture logs; script{} lets us check the exit code manually
          env.BUILD_LOG = sh(
            script: "docker build -t ${env.IMAGE_NAME} . 2>&1",
            returnStdout: true
          )
          echo env.BUILD_LOG
        }
      }
      post {
        failure {
          script {
            env.BUILD_STATUS = 'failed'
            echo "Docker build FAILED."
          }
        }
        success {
          script {
            env.BUILD_STATUS = 'success'  // may be overridden by run stage
            echo "Docker build SUCCEEDED."
          }
        }
      }
    }

    // ── Stage 3: Docker Run ───────────────────────────────────────────────
    stage('Docker Run') {
      when {
        // Only attempt a run if the build succeeded
        expression { return env.BUILD_STATUS == 'success' }
      }
      steps {
        script {
          echo "==> Running container: ${env.IMAGE_NAME}"
          def runLog = sh(
            script: "docker run --rm ${env.IMAGE_NAME} 2>&1",
            returnStdout: true,
            returnStatus: false
          )
          env.BUILD_LOG = env.BUILD_LOG + "\n--- docker run ---\n" + runLog
          echo runLog
        }
      }
      post {
        failure {
          script {
            env.BUILD_STATUS = 'failed'
            echo "Docker run FAILED."
          }
        }
      }
    }

    // ── Stage 4: Notify BuildBack ─────────────────────────────────────────
    stage('Notify Backend') {
      steps {
        script {
          echo "==> Posting result to BuildBack at ${env.BUILDBACK_URL}/api/record"

          // Sanitise the log for JSON embedding (escape backslashes, quotes, newlines)
          def safeLog = env.BUILD_LOG
            .replace('\\', '\\\\')
            .replace('"',  '\\"')
            .replace('\n', '\\n')
            .replace('\r', '')

          def payload = """{
            "repoName":      "${env.REPO_NAME}",
            "commitHash":    "${env.COMMIT_HASH}",
            "commitMessage": "${env.COMMIT_MSG}",
            "status":        "${env.BUILD_STATUS}",
            "log":           "${safeLog}",
            "duration":      0
          }"""

          sh """
            curl -s -X POST "${env.BUILDBACK_URL}/api/record" \\
              -H "Content-Type: application/json" \\
              -d '${payload}' || echo "BuildBack notification failed (server may be offline)"
          """
        }
      }
    }

  } // end stages

  // ── Post-pipeline cleanup ─────────────────────────────────────────────────
  post {
    always {
      script {
        // Remove the temporary Docker image
        sh "docker rmi -f ${env.IMAGE_NAME} || true"
        echo "==> Pipeline complete. Status: ${env.BUILD_STATUS ?: 'unknown'}"
      }
    }
  }
}
