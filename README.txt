# KIET MIRROR — APK build kit

This workflow builds the open-source Android AirPlay receiver engine in GitHub Actions and publishes the resulting debug APK as an Actions artifact.

## Important
- This is the first engine-build stage. The APK is built from jqssun/android-airplay-server, so its internal app label/package are still upstream values; renaming the downloaded artifact does not rebrand the installed app.
- The upstream project supports Android 7.0+ / Android TV and iPhone/iPad AirPlay mirroring on the same local network.
- DRM-protected Apple TV app content is not supported.
- The upstream project is GPL-3.0. Keep its license and notices when modifying or distributing it.

## Add to your GitHub repository
Upload `.github/workflows/build-apk.yml` into your repository at exactly that path.

Then open **Actions** → **Build KIET MIRROR APK** → **Run workflow**. When the run finishes, download the `KIET-MIRROR-APK` artifact from the run summary.
