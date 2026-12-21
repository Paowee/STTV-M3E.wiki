# STTV Expressive (STTV-M3E)

STTV Expressive is an independent Twitch client for Android TV and Google TV, maintained by Paowee. It is a fork of SmartTwitchTV with a Material 3 Expressive interface designed for a remote: dark surfaces, rounded cards, Google Sans Flex and a visible focus ring. Browse live channels, VODs and clips, and follow chat from the couch.

## Features
Browse Games, Live, Videos and Clips or search for a channel. Connect Twitch to see followed channels. Watch live streams or VODs, resume a VOD or start over, and inspect quality, buffering, latency and network activity. Picture-in-picture and multistream let you follow more than one live channel; capacity depends on TV hardware.

Follow chat, adjust its size and position, or use the emote picker. Live notifications show the streamer's avatar, channel, title and game. Settings cover content and application language, backup and restore, chat, appearance, sorting and refresh, notifications, warnings and playback.

## Install and update
Download `STTV-M3E.apk` from the [latest stable release](https://github.com/Paowee/STTV-M3E/releases/latest). Transfer it to the TV and open it in a file manager. If Android asks, allow that file manager to install unknown apps; you can turn the permission off afterward. Choose Install or Update, then open STTV Expressive. Updates are manual.

On 3.0.380 or later, install the signed release over the existing app to keep local settings. When moving from the experimental build, the new package `bms.rifuni.twitch.expressive` installs alongside `com.rifuni.tv.experimental` with separate data. Keep the old app while restoring settings through Settings > Sync, Backup and Restore; check accounts and history before removing it.

## Connect Twitch
Public streams can be browsed without signing in. For followed channels, subscriber emotes and sending chat, press Left from the first column to open the sidebar and select Add User (or select the profile, then Add User). Leave the code on the TV and open the displayed Twitch activation address on a phone or computer. Enter only a code requested on your own TV.

Sign in if prompted and check the username. Review the requested permissions and authorize if you agree: the app requests profile, follows, subscription status and chat access, including sending messages. Back on the TV, wait for the profile to replace Add User. If the code expires, reopen Add User for a new one.

## Remote controls
From the first grid column, Left opens the sidebar; Left again opens Live Feed. Hold Left on a thumbnail for item options, or hold OK on a browsing grid to refresh. During playback, OK shows the timeline and controls. With controls closed, Down toggles chat. From Pause, press Up then Left or Right to preview a seek. Press 2 or Fast Forward to place chat beside the video. Open Controls in the sidebar for the full shortcut guide.

## Architecture and privacy
The APK bundles HTML, CSS, JavaScript and fonts; Android WebView loads the interface locally and a pinned Media3 build handles playback. Twitch still handles content, authentication, streams and watching history. Chat can load emotes and recent messages from third-party services including BetterTTV, FrankerFaceZ and 7TV. Google Drive sync runs when configured.

Ping monitoring is enabled by default; turn off Enable ping monitoring in Settings to stop periodic pings to `api.twitch.tv`. This fork removes Firebase Analytics, Crashlytics, Google Analytics and upstream automatic interface and APK update checks. See the [network inventory](https://github.com/Paowee/STTV-M3E/blob/main/docs/NETWORK_ENDPOINTS.md) and [startup audit](https://github.com/Paowee/STTV-M3E/blob/main/docs/STARTUP_AUDIT.md) for details.

## Build and test
On Windows, the README lists Git, JDK 17, Node.js 18 or later, Android SDK Platform 35 and Build Tools 35.0.0. From the repository root in PowerShell run `.\apk\build.ps1`, then `node --test tests/expressive.test.cjs`. The script installs locked npm dependencies, prepares modified Media3, generates WebView assets and verifies the debug APK.

Debug output: `apk/app/build/outputs/sttv-m3e/STTV-M3E.apk`. Debug builds use a different signing key from GitHub releases; use a separate test device or emulator if the signed app is installed. See the [build and signing guide](https://github.com/Paowee/STTV-M3E/blob/main/docs/BUILD.md) and [testing guide](https://github.com/Paowee/STTV-M3E/blob/main/docs/TESTING.md).

## Troubleshooting and limitations
The [known issues](https://github.com/Paowee/STTV-M3E/blob/main/docs/KNOWN_ISSUES.md) record notes incomplete device regression testing for interactive account and playback features and untested optional-service failure modes. Check it and the [changelog](https://github.com/Paowee/STTV-M3E/blob/main/docs/CHANGELOG.md) for current caveats; some entries describe earlier builds.

The README asks that problems reproducible in the original SmartTwitchTV be reported to its original maintainer. For fork-specific problems it recommends discontinuing use; developers are welcome to fork and improve the project. If a pinned shortcut stops working after the 3.0.385 namespace change, add it again from the TV launcher.

## Credits and license
STTV Expressive builds on fgl27's SmartTwitchTV and modified AndroidX Media3, tracing its roots through CazuzaCzz's Tizen fork of Nikita Katchik's smarttv-twitch. The application is GPL-3.0; Google Sans Flex is bundled under the SIL Open Font License. It is an independent community project, not affiliated with or endorsed by Twitch or Google.

The README discloses contributions by JetBrains Junie, OpenAI Codex and Gemini Hydrogen. See the [README](https://github.com/Paowee/STTV-M3E#readme), [dependency inventory](https://github.com/Paowee/STTV-M3E/blob/main/docs/DEPENDENCIES.md), [third-party notices](https://github.com/Paowee/STTV-M3E/blob/main/THIRD_PARTY_NOTICES.md) and [repository docs](https://github.com/Paowee/STTV-M3E/tree/main/docs) for full credits and technical details. This guide summarizes main as of December 2026; consult releases and source docs for changes.