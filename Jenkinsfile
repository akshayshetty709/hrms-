// =====================================================================
// Flutter APK pipeline - SELF-SETUP version (no Docker)
//
// Installs everything it needs (Flutter, Android SDK, NDK, licenses)
// into $JENKINS_HOME/tools on the first run. Tools that already exist
// are skipped. Nobody has to edit PATH or install the SDK by hand.
//
// ONLY requirements on the Jenkins machine:
//   - git, curl, unzip
//   - JDK 17 or newer  (sudo apt install openjdk-17-jdk)
//   - Internet access
//
// THINGS TO CHANGE for your own project (marked "CHANGE ME"):
//   - repo URL + Jenkins credentials ID
//   - API base URL
//   - NDK_VERSION (use the version shown in the Gradle error, if it asks for another)
// =====================================================================
pipeline {
    agent any

    environment {
        // ---- Tool locations (inside Jenkins home, so the jenkins user always has permission)
        // To reuse an existing install, point these at it, e.g. FLUTTER_ROOT = "/opt/flutter"
        TOOLS_DIR        = "${JENKINS_HOME}/tools"
        FLUTTER_ROOT     = "${TOOLS_DIR}/flutter"
        ANDROID_HOME     = "${TOOLS_DIR}/android-sdk"
        ANDROID_SDK_ROOT = "${TOOLS_DIR}/android-sdk"

        // ---- Java: must be a full JDK (has javac), version 17 or 21 recommended.
        // Install with: sudo apt install openjdk-21-jdk   (path below is for Ubuntu/Debian amd64)
        JAVA_HOME        = "/usr/lib/jvm/java-21-openjdk-amd64"

        // ---- Versions
        // PIN this to the Flutter version your project builds with locally (run: flutter --version).
        // "stable" = always the newest Flutter, which can break projects that are not upgraded yet.
        FLUTTER_VERSION   = "stable"              // e.g. "3.38.5"
        NDK_VERSION       = "28.2.13676358"       // CHANGE ME if Gradle asks for another NDK
        ANDROID_PLATFORM    = "36"                // CHANGE ME if Gradle says it cannot find another platform (android-XX)
        BUILD_TOOLS_VERSION = "36.0.0"
        CMDLINE_TOOLS_URL = "https://dl.google.com/android/repository/commandlinetools-linux-11076708_latest.zip"

        // ---- Make flutter, sdkmanager and adb available in every sh step
        PATH = "${JAVA_HOME}/bin:${FLUTTER_ROOT}/bin:${ANDROID_HOME}/cmdline-tools/latest/bin:${ANDROID_HOME}/platform-tools:${env.PATH}"

        // Keep Gradle's JVM memory bounded - important on low-RAM build agents.
        GRADLE_OPTS = "-Dorg.gradle.jvmargs=-Xmx2G -XX:MaxMetaspaceSize=1G"
    }

    options {
        timestamps()
        // Avoid overlapping builds fighting over the same Gradle daemon / RAM.
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    stages {

        stage('Checkout') {
            steps {
                git(
                    branch: 'main',
                    credentialsId: 'Githu-creds',                           // CHANGE ME
                    url: 'https://github.com/HRMsOwn/Mobile_App.git'        // CHANGE ME
                )
            }
        }

        stage('Check Prerequisites') {
            steps {
                sh '''
                    for tool in git curl unzip java javac; do
                        command -v $tool >/dev/null 2>&1 || { echo "MISSING: $tool - please install it (for java/javac: sudo apt install openjdk-21-jdk)"; exit 1; }
                    done
                    echo "JAVA_HOME=$JAVA_HOME"
                    javac -version
                '''
            }
        }

        stage('Setup Flutter') {
            steps {
                sh '''
                    set -e
                    mkdir -p "$TOOLS_DIR"
                    if [ ! -x "$FLUTTER_ROOT/bin/flutter" ]; then
                        echo "Installing Flutter..."
                        git clone https://github.com/flutter/flutter.git -b stable "$FLUTTER_ROOT"
                    else
                        echo "Flutter already installed - skipping clone."
                    fi
                    git config --global --add safe.directory "$FLUTTER_ROOT"

                    # Switch to the requested version (a tag like 3.38.5, or "stable")
                    cd "$FLUTTER_ROOT"
                    git fetch --tags --quiet || true
                    git checkout "$FLUTTER_VERSION"
                '''
            }
        }

        stage('Setup Android SDK') {
            steps {
                sh '''
                    set -e

                    # 1. Command-line tools (provides sdkmanager)
                    if [ ! -x "$ANDROID_HOME/cmdline-tools/latest/bin/sdkmanager" ]; then
                        echo "Installing Android command-line tools..."
                        mkdir -p "$ANDROID_HOME/cmdline-tools"
                        curl -fsSL -o /tmp/cmdline-tools.zip "$CMDLINE_TOOLS_URL"
                        unzip -q -o /tmp/cmdline-tools.zip -d "$ANDROID_HOME/cmdline-tools"
                        rm -rf "$ANDROID_HOME/cmdline-tools/latest"
                        mv "$ANDROID_HOME/cmdline-tools/cmdline-tools" "$ANDROID_HOME/cmdline-tools/latest"
                        rm -f /tmp/cmdline-tools.zip
                    else
                        echo "Android command-line tools already installed - skipping."
                    fi

                    # 2. Accept all licenses (fixes "license is not accepted" errors)
                    yes | sdkmanager --sdk_root="$ANDROID_HOME" --licenses > /dev/null || true

                    # 3. NDK: remove a broken/half-installed copy so it gets reinstalled cleanly
                    NDK_DIR="$ANDROID_HOME/ndk/$NDK_VERSION"
                    if [ -d "$NDK_DIR" ] && [ ! -f "$NDK_DIR/source.properties" ]; then
                        echo "Found a broken NDK install - removing it."
                        rm -rf "$NDK_DIR"
                    fi

                    # 4. Packages the build needs (skipped automatically if already installed)
                    sdkmanager --sdk_root="$ANDROID_HOME" "platform-tools" "platforms;android-${ANDROID_PLATFORM}" "platforms;android-34" "platforms;android-35" "build-tools;${BUILD_TOOLS_VERSION}" "build-tools;34.0.0" "ndk;${NDK_VERSION}"

                    # 5. Confirm the NDK is really there (fail early with a clear message)
                    test -f "$NDK_DIR/source.properties" || { echo "NDK $NDK_VERSION was not installed in $ANDROID_HOME"; exit 1; }

                    # 6. Tell Flutter to use THIS SDK (not a system or leftover one)
                    flutter config --android-sdk "$ANDROID_HOME" --no-analytics
                '''
            }
        }

        stage('Verify Toolchain') {
            steps {
                sh '''
                    flutter --version
                    flutter doctor -v || true      # warnings here do not fail the build
                '''
            }
        }

        stage('Clean') {
            steps {
                sh 'flutter clean'
            }
        }

        stage('Get Dependencies') {
            steps {
                sh 'flutter pub get'
            }
        }

        stage('Code Generation') {
            // Only relevant if the project uses build_runner (e.g. riverpod_annotation).
            when {
                expression { fileExists('pubspec.yaml') && sh(script: "grep -q 'build_runner' pubspec.yaml", returnStatus: true) == 0 }
            }
            steps {
                sh 'dart run build_runner build --delete-conflicting-outputs'
            }
        }

        stage('Analyze') {
            steps {
                sh 'flutter analyze || true'   // non-blocking; remove "|| true" to fail build on lint errors
            }
        }

        stage('Test') {
            steps {
                sh 'flutter test || true'      // non-blocking; remove "|| true" to fail build on test failures
            }
        }

        stage('Build APK') {
            steps {
                // --android-skip-build-dependency-validation: lets older Gradle/AGP versions build with a newer Flutter.
                // Remove it once the project's AGP/Gradle are upgraded or FLUTTER_VERSION is pinned to a matching version.
                sh 'flutter build apk --release --android-skip-build-dependency-validation --dart-define=APIBASEURL=http://3.220.205.180:3000'   // CHANGE ME
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'build/app/outputs/flutter-apk/app-release.apk',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Build succeeded: app-release.apk'
        }
        failure {
            echo 'Build failed. Check console output above for Gradle/Flutter errors.'
        }
        always {
            // Free RAM/disk between builds on constrained agents.
            sh 'flutter clean || true'
        }
    }
}
