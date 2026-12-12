# Repository instructions

This repository contains Android APK research, design, and requested app work. Android and web app projects may coexist, so inspect the repository before choosing a toolchain.

## Project discovery

- Look for Gradle, Maven, Android manifest, package, or build files before installing or changing dependencies.
- For Android projects, preserve the existing Gradle and SDK conventions. Use Java 17 unless the project requires another supported JDK version.
- For web projects, use the package manager and scripts declared by the repository. Prefer `npm ci`, `pnpm install --frozen-lockfile`, or `yarn install --immutable` when lockfiles are present.

## Validation

- Do not claim a build succeeds unless it has been run.
- Run the smallest relevant build or test command first. Then run the standard project check when practical.
- Android validation should use `./gradlew test` or `./gradlew assembleDebug` when the wrapper is present. A missing wrapper is a setup issue to report, not a reason to generate a complete replacement project.
- Web validation should use the scripts already declared in `package.json`, preferring lint, typecheck, test, and build in that order.

## Files and sources

- Keep generated builds and caches out of source control.
- The APK/APKM files listed in `docs/apk-reference-inventory.md` are reference metadata from the maintainer's archive; their binary payloads are not in this public repository.
- Download an APK/APKM only when the task needs it, preferring the app publisher's official source. If an exact version is required, verify its SHA-256 against the inventory when possible; report when the exact artifact cannot be obtained.
- Do not commit or otherwise redistribute third-party APK/APKM files unless their license or explicit permission allows redistribution. Keep non-redistributable downloads out of commits and PRs.
- Store APK, APKM, AAB, and other binary release artifacts using Git LFS only when redistribution is permitted.
- Record the app or source provenance, license, and version when adding a downloaded APK or external asset.
- Do not commit secrets, signing keys, API keys, or credentials.
