STTV Expressive is installed manually on Android TV or Google TV. Download `STTV-M3E.apk` from the [latest stable release](https://github.com/Paowee/STTV-M3E/releases/latest).

## Install
Transfer the APK to the TV and open it in a file manager. If Android asks, allow that file manager to install unknown apps; you can turn the permission off afterward. Choose Install or Update, then open STTV Expressive.

## Updating and migration
Check for updates in **Settings > App updates**, or install a release APK manually. On 3.0.380 or later, install the signed release over the existing app to keep local settings.

When moving from the experimental build, `bms.rifuni.twitch.expressive` installs alongside `com.rifuni.tv.experimental` with separate data. Keep the old app while restoring settings through Settings > Sync, Backup and Restore; check accounts and history before removing it.

See [[Settings and Personalization]], [[Account and Authorization]], and the [changelog](https://github.com/Paowee/STTV-M3E/blob/main/docs/CHANGELOG.md) for release-specific migration notes.

## Install from a computer with ADB

With Android SDK Platform Tools installed and your TV connected and authorized, run these commands from the folder containing the APK. Replace `DEVICE_SERIAL` with your TV's serial from `adb devices`. This is the identifier in the first column. For a USB connection it may be a serial such as `ABC123`; over a network it may be an IP address and port such as `192.168.1.50:5555`. Copy it exactly, not the `device` status beside it.

```sh
adb devices
adb -s DEVICE_SERIAL install -r STTV-M3E.apk
```