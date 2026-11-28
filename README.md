# BitAnime Pro v56.0 Android build

The GitHub Actions workflow is ready. To build the APK:

1. Upload the sanitized `BitAnime-Pro-v56-source.tar.xz` archive to the root of this repository.
2. The push will automatically start **Build BitAnime Pro v56.0 Android APK**.
3. Open the completed Actions run and download the `BitAnime-Pro-v56.0-APK` artifact.

The build produces an installable Debug APK. The provided source ZIP contained a release keystore and signing passwords, so those files were excluded from this public repository workflow. Do not publish signing keys or passwords in this repository.
