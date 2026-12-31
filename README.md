# AltGlide

Hold **Alt** on Linux or Windows, or **Option (⌥)** on macOS, and slide one finger along the top edge of your touchpad. Lift your finger to run the highlighted shortcut. Release the key first to cancel.

[Download and install](#download-and-install) · [Customize your strip](#customize-your-strip) · [Other gestures](#gestures)

![Default Windows strip with three blank slots, Play/Pause and Mute](windows/Assets/shortcuts.png)

## Download and install

### Linux · KDE Plasma

[Download AltGlide-Linux-KDE.tar.gz](https://github.com/vedantreddy45/AltGlide/releases/latest/download/AltGlide-Linux-KDE.tar.gz), extract it and open a terminal in the extracted folder containing `install.sh`. Run the following as your desktop user, including when updating an existing installation.

```sh
bash install.sh
```

The dashboard opens after installation in a graphical session. You can also set up shortcuts before installing. With Python 3 and PyQt6 Widgets installed, run this command from the extracted folder.

```sh
/usr/bin/python3 -I dashboard.py
```

The installer checks the device paths and runs tests before asking for sudo. This build targets the configured ELAN touchpad and AT keyboard on KDE with systemd. See the [Linux guide](LINUX.md) for dependencies, device paths, settings and removal.

The updated reader shares the touchpad with KDE to avoid lost release events. The cursor can move during gestures. To pause a running installation, run `systemctl --user stop zincwolf-client`.

### Windows · x64

[Download AltGlide-Windows-x64.zip](https://github.com/vedantreddy45/AltGlide/releases/latest/download/AltGlide-Windows-x64.zip). The ZIP includes the .NET runtime. **You don't need to install .NET or the SDK.**

If an older version is running, right-click the blue A in the system tray and choose **Exit**. Select **Extract All** on the ZIP and open **Dashboard.exe**. Keep it next to **AltGlide.exe**. The dashboard starts AltGlide for you.

Double-click the blue A in the system tray to preview the strip.

Requires x64 Windows 10 version 2004 or later or Windows 11 with a Precision Touchpad. The portable build is unsigned. See the [Windows guide](windows/README.md) for troubleshooting and source builds.

### macOS · Apple Silicon & Intel

[Download AltGlide-macOS.dmg](https://github.com/vedantreddy45/AltGlide/releases/latest/download/AltGlide-macOS.dmg) for macOS 13 or later. Drag **AltGlide** to **Applications** and open it. The dashboard appears on first launch. Reopen it from the **A** menu or by opening the app again.

Hold **Option (⌥)** and slide along the top of your trackpad. The app is ad-hoc signed and not notarized. See the [macOS guide](macos/README.md) for source builds and permissions.

## Customize your strip

**Slots 1–3 start empty. Slot 4 is Play/Pause and slot 5 is Mute.** You can change any of the five slots. An empty slot does nothing when you lift your finger.

### Open the dashboard

| Platform | How to open it |
| --- | --- |
| [Linux · KDE Plasma](LINUX.md) | Search for **AltGlide Dashboard** in the application menu. |
| [Windows](windows/README.md) | Open **Dashboard.exe** in the extracted folder or right-click the blue **A** in the tray and select **Dashboard • Customize shortcuts**. |
| [macOS](macos/README.md) | Choose **A → Dashboard** in the menu bar or open **AltGlide.app** again. |

### Set up your first shortcut

1. Select **slot 1**, the leftmost position on the strip.
2. Choose **Folder** from the available actions, then select **Browse** and pick a folder you use often.
3. Give the button a short name, such as **Projects**, and select **Save changes**.
4. Hold **Alt** or **Option (⌥)** and touch the top-left edge of the pad. When **Projects** is highlighted, lift your finger while holding the key. Your folder opens.

The dashboard shows a live preview of your five slots. Select a slot to edit its action and name, then save your changes.

![macOS dashboard preview with sample shortcuts and a simulated glass backdrop](docs/dashboard-preview.png)

### Choose an action

| Action | What to select |
| --- | --- |
| **Folder** | Browse to a folder to open in your file manager. |
| **App** | Choose a trusted executable or `.desktop` launcher on Linux, an `.exe` or `.lnk` on Windows, or an `.app` on macOS. |
| **Web** | Enter the full address of a site, including `https://` or `http://`. It opens in your default browser. |
| **Mute** | Toggle system audio. |
| **Play/Pause** | Play or pause the current media session. |

**Clear slot** empties the selected button. **Reset strip** restores the original layout across all five slots. Choose **Save changes** to keep your edits or **Cancel** to discard them.

If you see old shortcuts after updating, open the dashboard and choose **Reset strip → Save changes** to start fresh. This replaces your saved assignments.

## Gestures

Hold **Alt** on Linux or Windows, or **Option (⌥)** on macOS, while moving one finger.

| Gesture | Action |
| --- | --- |
| Slide vertically on the left or right edge | Brightness on the left, volume on the right |
| Slide along the bottom | Seek in five-second steps in supported players |
| Draw a circle | Open Camera |
| Draw V | Toggle mute |
| Draw ∧ | Open a terminal |

## Publishing a release

Merging changes updates the source on `main`. The download links above point to the latest published GitHub release.

1. Open **Actions → Release AltGlide → Run workflow** and select `main`.
2. Enter a new tag such as `v0.4.0`. Leave **Publish all three downloads as a public GitHub release** unchecked to build and test only. The run lists each package and the SHA-256 checksums under **Artifacts**.
3. To publish, run the workflow with the checkbox selected. It rebuilds from the selected commit, checks the packages and creates a release with the macOS DMG, Windows ZIP, Linux KDE archive and `SHA256SUMS`. Use a fresh tag. The workflow refuses to reuse an existing tag.

The macOS app is ad hoc signed and unnotarized. The Windows executables are unsigned.
