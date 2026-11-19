# Automatic Updates

OutyDS uses GitHub Releases as its update source.

## Repository configuration

GitHub repository:

`camionagiu2022-bit/Outy`

Latest release API:

https://api.github.com/repos/camionagiu2022-bit/Outy/releases/latest

## Configure Outy

1. Open OutyDS.
2. Navigate to Settings.
3. Open Updates.
4. Enter `camionagiu2022-bit/Outy`.
5. Enable Check at start.
6. Select Check now to test.

## Publishing a new version

Each new release must contain:

- A correctly versioned APK.
- The original application signing certificate.
- The same Android application package name.
- A higher Android version code.
- A GitHub Release with the APK attached.

## Installing updates

When Outy detects a newer release:

1. It displays the available version.
2. The user selects Update.
3. Outy downloads the APK.
4. Android opens its package installer.
5. The user confirms installation.

Android requires user confirmation for normal APK installations.

## Important

Never uninstall the previous version before installing an update. A compatible signed update should install over the existing application.