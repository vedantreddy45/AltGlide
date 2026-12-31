# AltGlide for KDE

## Install on KDE Plasma

1. [Download the Linux archive](https://github.com/vedantreddy45/AltGlide/releases/latest/download/AltGlide-Linux-KDE.tar.gz) and extract it.
2. Open the **AltGlide** folder containing `install.sh`. Right-click an empty area and select **Open Terminal Here**.
3. [Check compatibility](#check-compatibility), then run the installer as your desktop user.

   ```sh
   bash install.sh
   ```

4. Enter your password when prompted. The installer sets up the input reader and starts the desktop service.
5. Open **AltGlide Dashboard** from the KDE application menu if it doesn’t open automatically.

To update, repeat these steps using the new archive. The installer keeps your existing settings.

## Check compatibility

AltGlide requires KDE Plasma, systemd and two specific input devices. Run this check in the terminal before installing.

```sh
ls -l /dev/input/by-path/pci-0000:00:15.0-platform-i2c_designware.0-event-mouse \
      /dev/input/by-path/platform-i8042-serio-0-event-kbd
```

If either path is missing, the packaged reader won’t work on this laptop as configured. You can still try the dashboard with `/usr/bin/python3 -I dashboard.py` if PyQt6 Widgets is installed.

The desktop client uses Python 3 with D-Bus and PyQt6, Qt Quick, Qt Multimedia, Qt SVG, the KDE LayerShell QML module and `gio`.

## Dashboard

Hold either **Alt** key and slide along the top edge of your touchpad. Lift your finger to open the selected shortcut, or release Alt first to cancel.

The first three slots start empty. The last two are **Play/Pause** and **Mute**. The dashboard uses a lightly translucent background on Wayland and a solid background elsewhere. The example below shows three custom shortcuts alongside the two default media controls.

![KDE dashboard showing the Projects folder selected for editing](docs/linux-dashboard.png)

Select an empty slot and choose an action. To change a shortcut, select its slot and edit the action, button name or destination. The button label updates as you type.

| Action | Destination |
| --- | --- |
| Folder | Browse to a folder to open in the file manager. |
| App | Select a trusted `.desktop` launcher or an executable. |
| Web | Enter an `https://` or `http://` address for your browser. |
| Mute | Toggle KDE output mute. |
| Play/Pause | Control a media player that supports MPRIS. |

**Clear slot** removes a single assignment. **Reset strip** restores the default layout. **Save changes** applies your choices on the next Alt hold. **Cancel** discards edits. An empty slot shows no highlight or confirmation and launches nothing.

![KDE shortcut strip with Play/Pause highlighted](strip-preview.png)

## Other gestures

| Start location | Gesture |
| --- | --- |
| Left edge | Slide up or down for brightness |
| Right edge | Slide up or down for volume |
| Bottom edge | Slide left or right to seek by five seconds per step |
| Center | Draw a circle to open Camera, V for mute, or ∧ for Konsole, then lift |

Use the upper 16% of the pad for buttons and the outer 18% on either side for vertical sliders. A vertical swipe starting in a corner controls the corresponding side. Volume uses KDE’s native increments and limits. Alt retains its normal keyboard function, including AltGr where configured. The reader shares the touchpad with KDE so that finger lifts and button releases always reach the desktop. The pointer can move and taps or Alt-drag can still affect the active window.

## Camera

Hold either Alt key, draw a circle in the center, and lift your finger. The camera preview opens without taking a photo. Click the shutter to save a photo in the default Pictures folder. Minimize to stop the preview, or press Esc to close the camera. Drawing another circle brings the same window back. Play/Pause is still on the top strip.

## Settings

The dashboard saves to `~/.config/zincwolf/actions.json` and preserves other gesture bindings. Old personal presets become blank slots. Existing command arrays still run until you change their assignment. An invalid JSON file is left untouched. Back it up and repair the JSON before saving.

If you see four buttons when pressing Alt alone, update the installed reader with `bash install.sh`. The older reader uses its original tap bindings.

## Troubleshooting and removal

AltGlide keeps the original `zincwolf` service IDs, socket and settings paths so existing installations keep their bindings.

Run `/usr/bin/python3 -I overlay.py --preview` to preview the UI without triggering any action.

The restricted reader uses a kernel filter for the Alt keys and processes touch reports while active. If the kernel cannot filter key events, it polls Alt state every 5 ms. It sends gesture names, button indices, and session checks over a local socket. The KDE client handles actions and display separately from session checks.

| Task | Command |
| --- | --- |
| Pause | `systemctl --user stop zincwolf-client` |
| Resume | `systemctl --user start zincwolf-client` |
| Check the client | `journalctl --user -u zincwolf-client -n 30` |
| Check the reader | `sudo journalctl -u 'zincwolf@*' -n 30` |
| Uninstall from the extracted folder | `bash install.sh --remove` |

Uninstalling preserves your personal actions file.
