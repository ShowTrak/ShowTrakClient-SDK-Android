# Developing the ShowTrak Android SDK

Needs JDK 17 and the Android SDK (Android Studio sets `local.properties`).

```sh
./gradlew spotlessApply                  # format Kotlin and Gradle scripts (ktlint)
./gradlew spotlessCheck                  # check formatting, as CI does
./gradlew :showtrak-sdk:lint             # Android Lint (fails on errors)
./gradlew :showtrak-sdk:assembleRelease  # build the AAR
```

The code style is ktlint's `android_studio` style, set in `.editorconfig`, so
Android Studio's formatter and ktlint agree. CI (`.github/workflows/ci.yml`)
runs the format check, Android Lint and the build on every push and pull
request.

## Releasing

Releases are published by `.github/workflows/publish-android-sdk.yml` when a
`v*.*.*` tag is pushed. A Maven Central release is permanent, so the workflow
checks what it can before it uploads anything:

- the tag has to match `VERSION_NAME` in `gradle.properties` at the tagged
  commit, so set the new version there first;
- a version that is already on Maven Central is refused;
- the CI checks above run on the tagged commit, and nothing is uploaded unless
  they pass.

```sh
# 1. Set VERSION_NAME in gradle.properties (and the version in the README), commit and push.
# 2. Tag that commit and push the tag:
git tag v1.4.0
git push origin v1.4.0
```

To rehearse a release first, run the workflow by hand with `dry_run` left on:
it does everything except upload. To finish a release that reached only one of
Maven Central and GitHub Packages, run it by hand with `dry_run` off and
`targets` set to the one that is missing, from a commit where `VERSION_NAME` is
still that version.
