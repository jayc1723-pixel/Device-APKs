# Device APKs

This repository covers research, design, and development of requested Android apps. APKs are useful context, newer versions may be researched, and web apps are an accepted alternative.

## Working in this repository

Copilot cloud agents should detect the project type before selecting tools:

- Android projects should use the existing Gradle wrapper and Android SDK. Java 17 is the default in the cloud environment.
- Web projects should use their existing package manager and package scripts.
- APK/APKM reference filenames, sizes, and hashes are recorded in `docs/apk-reference-inventory.md`; the binaries are not stored in this public repository. Cloud agents should download only the artifacts needed for a task from official sources and must not redistribute them without permission.
- APK, APKM, AAB, and release binaries may be stored with Git LFS only when redistribution is permitted.

The cloud setup workflow is `.github/workflows/copilot-setup-steps.yml`. It installs Java 17, Node.js 20, Python 3.12, Android command-line tools, the Android 35 platform and build tools, and Git LFS.
