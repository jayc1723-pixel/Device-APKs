# Device APKs

This repository covers research, design, and development of requested Android apps. APKs are useful context, newer versions may be researched, and web apps are an accepted alternative.

## Working in this repository

Copilot cloud agents should detect the project type before selecting tools:

- Android projects should use the existing Gradle wrapper and Android SDK. Java 17 is the default in the cloud environment.
- Web projects should use their existing package manager and package scripts.
- Binary APK, AAB, and release files should be stored with Git LFS.

The cloud setup workflow is `.github/workflows/copilot-setup-steps.yml`. It installs Java 17, Node.js 20, Python 3.12, Android command-line tools, the Android 35 platform and build tools, and Git LFS.
