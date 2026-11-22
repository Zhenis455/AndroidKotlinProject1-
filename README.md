# AndroidKotlinProject1 — 2025 archive (incomplete)

This repository contains the **root Gradle/Android Studio project setup** from an early Kotlin Android exercise.

## What is present

- `build.gradle.kts`, `settings.gradle.kts`, `gradle.properties`
- Gradle launcher scripts (`gradlew`, `gradlew.bat`)

## What is missing

The repository currently **does not contain an `app/` module, AndroidManifest.xml, Kotlin source code or app resources**. The root Gradle settings refer to `:app`, so the Android app **cannot be built or launched from this checkout as it stands**.

This is an archival starter, not a finished Android application. The missing project sources must be restored from Android Studio backups or the original workspace. A separate reconstructed **Android Calendar App (2025)** exists as an offline ZIP, but its code has not been identified as the original code of this repository.

## How to restore and run

1. Restore the original `app/` folder under the repository root, including its `build.gradle.kts` and `src/main/` files.
2. Open the repository folder in Android Studio.
3. Install the Android SDK requested by the restored module and let Gradle sync.
4. Run the `app` configuration on an emulator or Android phone.

**Security:** `local.properties` stores an SDK path for one specific computer and must not be committed. Android Studio will regenerate it locally.

**Status:** Missing application sources; automated build not possible until the `app/` module is restored.
