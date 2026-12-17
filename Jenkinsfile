// Jenkinsfile for Unity 2017.4.40f1 (no Build Profiles).
// This project is an editor tool that exports scenes, so it has no player to build.
// The pipeline runs a compile-only check instead: it opens the project in Unity once,
// which compiles every script, and fails if Unity exits with an error or the log
// has a C# compile error ("error CS").
//
// Unity 2017.4 notes:
// - Agent image (UNITY_INSTALLS): needs only the 2017.4.40f1 editor, changeset 6e14067f8a9a.
//   A compile-only check builds no player, so it needs no player modules.

pipeline {
  agent none
  environment {
    // Folder of the Unity project (the one with Assets and ProjectSettings),
    // relative to the repository root. '.' when the project is at the root.
    PROJECT_DIR = '.'
  }
  options {
    // Declarative otherwise checks out on every stage that allocates an agent.
    // Checkout is done explicitly in the Checkout stage instead.
    skipDefaultCheckout()

    // Keep archived artifacts only for the most recent build (Jenkins also always
    // keeps the last successful build's artifacts), but keep the build records,
    // including their console logs with the full Unity output, for the last 5 builds.
    buildDiscarder(logRotator(numToKeepStr: '5', artifactNumToKeepStr: '1'))
  }
  stages {
    stage("Compile check") {
      options {
        // Stage-level options are applied BEFORE the stage's agent is
        // allocated, so the build queues for the lock on the controller
        // without holding an executor.
        lock('unity-license')
      }
      agent {
        label 'linux'
      }
      stages {
        stage("Checkout") {
          steps {
            checkout scm
          }
        }
        stage("Build") {
          steps {
            // Fail a build that hangs (for example Unity waiting on a dialog or the license
            // server) after 60 minutes, so it gives back the license lock and the agent.
            // The timeout is here rather than in this stage's options so the time spent
            // waiting for the lock doesn't count.
            timeout(time: 60, unit: 'MINUTES') {
              // Start without an old log so it can't end up archived.
              sh "rm -f 'compile-check.log'"

              withCredentials([
                string(
                  credentialsId: 'unity_license_serial',
                  variable: 'UNITY_LICENSE_SERIAL'
                ),
                usernamePassword(
                  credentialsId: 'unity_license_user',
                  usernameVariable: 'UNITY_USER',
                  passwordVariable: 'UNITY_PASSWORD'
                )
              ]) {
                // Output Unity logs to standard output (/dev/stdout), remove the sign-in and
                // write the result to the log file via tee.
                // Runs under bash with pipefail so the step fails when Unity fails,
                // instead of reporting tee's (always successful) exit code.
                // -projectPath must be absolute: Unity 2017 rejects "-projectPath .".
                sh '''#!/bin/bash
                set -eo pipefail
                # Unity prints its command line, sign-in included, in its log. Jenkins hides the
                # credentials in the console but not in the archived log file, so replace them
                # with **** before the log reaches the file.
                redact_sign_in() {
                  awk 'function hide(line, secret,  out, i) {
                    if (secret == "") return line
                    out = ""
                    while ((i = index(line, secret)) > 0) { out = out substr(line, 1, i - 1) "****"; line = substr(line, i + length(secret)) }
                    return out line
                  }
                  { print hide(hide(hide($0, ENVIRON["UNITY_PASSWORD"]), ENVIRON["UNITY_LICENSE_SERIAL"]), ENVIRON["UNITY_USER"]); fflush() }'
                }
                xvfb-run --auto-servernum --server-args='-screen 0 1024x768x24' dbus-launch \
                ~/Unity/Hub/Editor/2017.4.40f1/Editor/Unity \
                -username "$UNITY_USER" \
                -password "$UNITY_PASSWORD" \
                -serial "$UNITY_LICENSE_SERIAL" \
                -batchmode \
                -nographics \
                -quit \
                -projectPath "$PWD/$PROJECT_DIR" \
                -logFile /dev/stdout | redact_sign_in | tee compile-check.log

                # Unity can exit with 0 even when scripts fail to compile, so check the log too.
                if grep -q "error CS" compile-check.log; then
                  echo "Compile check failed: the log has C# compile errors (error CS)."
                  exit 1
                fi
                '''
              }
            }
          }
          post {
            always {
              archiveArtifacts artifacts: 'compile-check.log', allowEmptyArchive: true, fingerprint: true
            }
          }
        }
      }
      post {
        cleanup {
          // Delete the whole workspace after every build, Unity's Library folder included,
          // so the agents don't run out of disk. cleanWs leaves the @tmp and @script folders
          // next to the workspace, so those are removed too. deleteDir runs on the agent itself,
          // so this works the same on Linux, macOS and Windows. A cleanup problem never fails the build.
          catchError(buildResult: 'SUCCESS', stageResult: 'SUCCESS') {
            cleanWs(deleteDirs: true, notFailBuild: true)
            dir("${env.WORKSPACE}@tmp") { deleteDir() }
            dir("${env.WORKSPACE}@script") { deleteDir() }
          }
        }
      }
    }
  }
}
