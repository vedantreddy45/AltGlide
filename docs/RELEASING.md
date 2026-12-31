# Publishing a release

Merging changes updates the source on `main`. The download links in the [README](../README.md) point to the latest published GitHub release.

1. Open **Actions → Release AltGlide → Run workflow** and select `main`.
2. Enter a new tag such as `v0.4.1`. Leave **Publish all three downloads as a public GitHub release** unchecked to build and test only. The run lists each package and the SHA-256 checksums under **Artifacts**.
3. To publish, run the workflow with the checkbox selected. It rebuilds from the selected commit, checks the packages and creates a release with the macOS DMG, Windows ZIP, Linux KDE archive and `SHA256SUMS`. Use a fresh tag. The workflow refuses to reuse an existing tag.

The macOS app is ad hoc signed and unnotarized. The Windows executables are unsigned.
