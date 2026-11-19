# Automatic Updates

OutyDS includes a GitHub-based update checker.

The update source is the official OutyDS repository.

## 1. GitHub repository

Repository:

https://github.com/camionagiu2022-bit/Outy

Latest release:

https://github.com/camionagiu2022-bit/Outy/releases/latest

Latest release API:

https://api.github.com/repos/camionagiu2022-bit/Outy/releases/latest

## 2. Configure the updater

1. Open OutyDS.
2. Open Settings.
3. Select Updates.
4. Enter the repository in this format:

`camionagiu2022-bit/Outy`

5. Enable Check at startup if desired.
6. Select Check now.

## 3. Checking for a new version

OutyDS checks the latest GitHub release and compares its version with the installed application version.

If no newer version is available, the application displays:

"I already have the latest version."

If a newer compatible release is detected, the application can proceed to the download and installation process.

## 4. Publishing a new release

Every new APK release must satisfy these requirements:

- Use the original application package name.
- Be signed with the original signing certificate.
- Have an appropriate higher Android version code.
- Have the correct application version.
- Be attached to the GitHub Release.
- Use the expected APK filename.

Do not simply rename an old APK to a newer version number.

## 5. Installation

Android controls installation of downloaded APK files.

The user may need to:

1. Allow installation from the relevant source.
2. Open the Android installer.
3. Confirm the update.

Normal Android applications cannot silently install updates without the required device privileges.

## 6. Update troubleshooting

If OutyDS reports that no update is available:

- Check the latest GitHub release.
- Confirm the release is published, not a draft.
- Confirm the APK is attached.
- Check the version comparison.
- Confirm the repository is entered correctly.

If the download succeeds but installation fails, check the package name, signing certificate and version code.

## 7. Official downloads

Always download OutyDS from:

https://github.com/camionagiu2022-bit/Outy/releases/latest