# Automatic Updates

OutyDS includes an integrated update checker that connects directly to GitHub. You do not need Google Play or a separate updater application.

Updates are distributed through the official OutyDS GitHub repository.

## 1. Official Update Source

**GitHub Repository:**

https://github.com/cangri-outy/Outy

**Latest Release:**

https://github.com/cangri-outy/Outy/releases/latest

**All releases:**

https://github.com/cangri-outy/Outy/releases

The latest release page always shows the newest published version. Download the APK from the **Assets** list of that page; the file name contains the version number, so there is no fixed direct link.

## 2. Configure Automatic Updates

1. Open OutyDS.
2. Open **Settings**.
3. Navigate to **Updates**.
4. Enter the GitHub repository:

   `cangri-outy/Outy`

5. Enable **Check for updates at startup**, if available.
6. Tap **Check now** to perform a manual check.

Once configured, OutyDS uses the GitHub repository to check whether a newer version is available.

## 3. How the Update Process Works

The integrated updater is designed to:

1. Connect to the configured GitHub repository.
2. Check the latest published release.
3. Compare the available version with the installed version.
4. Notify the user when a newer version is available.
5. Download the APK and the `SHA256SUMS` file of the release.
6. Show download progress.
7. Check the APK against `SHA256SUMS`, and check its package name, version code and signing certificate.
8. Open the Android package installer only if these checks pass.

You must approve the installation through Android. Normal Android applications cannot silently install their own updates without special system privileges.

## 4. Installing an Update

When OutyDS detects a newer version:

1. Start the update from the notification or update screen.
2. Wait for the APK download to finish.
3. Android may ask you to allow OutyDS to install unknown apps. Enable this permission if prompted.
4. Review the Android installation screen.
5. Tap **Install**.
6. Open OutyDS after installation.

Your existing app data should remain available when the new APK is installed as an update, provided it uses the same application package and signing certificate.

## 5. Important Compatibility Requirements

For an update to install over an existing OutyDS installation:

- The application package name must remain the same.
- Every release must be signed with the same original signing key.
- The new version must have a higher Android version code.
- The APK must be compatible with the device's Android version.

If the signing certificate changes, Android will normally refuse to install the update over the existing installation.

**Do not uninstall OutyDS before updating**, because uninstalling may erase locally stored application data.

## 6. How New Releases Are Published

OutyDS updates are distributed using GitHub Releases.

The release process is:

1. Prepare the new APK.
2. Open the OutyDS GitHub repository.
3. Create a new release.
4. Assign a new version tag, for example `v.1.97`.
5. Add release notes describing the changes.
6. Upload the APK file (`OutyDS_<version>.apk`) and the `SHA256SUMS` file as release assets, with exactly these names.
7. Publish the release.

Once a release is published, the updater can detect it during its next check, provided the release format and version information match what the installed updater expects.

## 7. Troubleshooting

**OutyDS says I already have the latest version**

- Check that the correct repository is configured: `cangri-outy/Outy`.
- Make sure the new release is published, not saved as a draft.
- Check that the new release version is higher than your installed version.
- Try **Check now** again.

**Download does not start**

- Check your internet connection.
- Verify that the GitHub release contains an APK asset and a file named exactly `SHA256SUMS`.
- If the update is refused after the download, the APK did not match `SHA256SUMS` or the package, version code or signing certificate check failed.

**Android refuses to install the update**

- Verify that the APK is signed with the same certificate as the installed version.
- Check that the version code is higher.
- Allow installation from OutyDS if Android requests permission.
- Do not uninstall the existing application as a workaround.

**Update downloads but installation fails**

- Check that the APK downloaded completely.
- Make sure there is enough free storage.
- Confirm that the APK is compatible with your Android device.

## 8. Update History

All published versions and their release notes are available here:

https://github.com/cangri-outy/Outy/releases

Check this page to see what has changed between versions.

---

**OutyDS — Updates directly from GitHub.**

No Google Play. No separate updater app. You remain in control of installation.