This page is for contributors building STTV Expressive from source. For installation of a release, see [[Installation and Updates]]. The repository's [build guide](https://github.com/Paowee/STTV-M3E/blob/main/docs/BUILD.md) is the authoritative, current procedure.

## Windows prerequisites
Windows 10/11 with PowerShell 5.1 or later; JDK 17, Git and Node.js 18 or later on PATH; Android SDK command-line tools, platform android-35 and Build Tools 35.0.0; and an internet connection for dependencies. Android Studio is not required. The guide explains SDK and JAVA_HOME setup.

## Debug APK
From the repository root run `.\apk\build.ps1`. The script runs `npm ci`, prepares the pinned modified Media3 checkout, invokes the Gradle wrapper and verifies the debug APK. Output: `apk/app/build/outputs/sttv-m3e/STTV-M3E.apk`. It uses Android's debug signing identity; see the build guide for release signing and verification.

## Validation
The [STTV Expressive validation record](https://github.com/Paowee/STTV-M3E/blob/main/docs/M3E_VALIDATION.md) documents `node --test tests/expressive.test.cjs`, Gradle checks and device verification. The [testing record](https://github.com/Paowee/STTV-M3E/blob/main/docs/TESTING.md) describes an earlier SmartTwitchTV Lite baseline, not a claim that every result applies to the current build. Consult the linked current build guide and ADB checks before testing.