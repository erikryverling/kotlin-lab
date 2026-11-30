---
name: update-dependencies
description: Update Gradle, plugin, and library dependencies.
---

# Update dependencies

## 1. Research updates

1. Read `gradle/libs.versions.toml` and `gradle/wrapper/gradle-wrapper.properties`, noting any comments that hold versions back.
2. Check `https://gradle.org` for newer Gradle and Gradle plugin versions, and `https://mvnrepository.com` for newer library versions.

Account for every entry in both files before editing.

## 2. Update versions

- Update entries in both files to their latest versions, honoring existing hold comments.
- Prefer stable releases; among pre-releases, prefer `rc` over `beta` over `alpha`.
- When holding a version back from a newer release, add a comment explaining why.
- If Gradle fails to resolve a confirmed release, retry with `--refresh-dependencies` (for example, `./gradlew test --refresh-dependencies`).

## 3. Verify build and tests

1. Run `./gradlew run` and fix any compilation errors.
2. Run `./gradlew test`. Keep existing test files unmodified; fix failures by updating production code or holding the incompatible dependency back with a comment.

Confirm `./gradlew run` and `./gradlew test` pass, and every entry with a newer release is either updated or held with a comment.

## 4. Summarize, commit, and push

1. Summarize all updated and held versions for the user and wait for approval.
2. After approval, commit any changes with the message `Update dependencies` and push.
