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
- Store APK, AAB, and other binary release artifacts using Git LFS.
- Record the app or source provenance, license, and version when adding a downloaded APK or external asset.
- Do not commit secrets, signing keys, API keys, or credentials.
