<p align="center">
  <img src="https://raw.githubusercontent.com/Rabbit-Developers/Nenu-releases/main/icon.png" width="96" alt="Nenu" />
</p>

<h1 align="center">Nenu</h1>

<p align="center">
  <a href="README.md">Português</a> · <b>English</b> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  An island at the top of the screen for Windows 10 and 11.<br/>
  <a href="https://nenu-app.vercel.app/?lang=en">Website</a> ·
  <a href="https://github.com/Rabbit-Developers/Nenu-releases/releases/latest">Download the latest version</a>
</p>

---

Nenu is a black bar at the top of the screen that grows with a spring animation to show what matters right now: the song that's playing, a recording, the weather, your next event, a timer, Claude Code at work. The rest of the time it stays small with the clock and the weather, and it can slide away when you open an app.

> It used to be called **Bloom**. If you had Bloom, install Nenu over it: your settings come along.

## Download

The [latest release page](https://github.com/Rabbit-Developers/Nenu-releases/releases/latest) has two files:

| File | For |
| --- | --- |
| `Nenu-Setup-X.Y.Z.exe` | **Installer** (recommended). Adds a Start menu shortcut, can start with Windows and **updates itself**. |
| `Nenu-X.Y.Z-portatil.exe` | **Portable**. Runs without installing, good for trying it out. Lets you know when a new version is out. |

**Windows warning (SmartScreen):** Nenu doesn't have a code-signing certificate yet, so Windows may show "Windows protected your PC". Click **More info → Run anyway**.

**Updates:** starting with version 0.2.14, the installer downloads new versions on its own and installs them when you close Nenu (you can turn this off in Settings → About). The portable version lets you know and opens the download page. If you're on a version older than 0.2.14, install the new one over it once; your settings are kept.

## What's inside

- **Music**: album art, title and source app (Spotify, YouTube Music, browsers…), synced lyrics, a visualizer driven by the system audio, controls and a draggable progress bar.
- **Recording**: the screen or just your voice, with system audio and microphone, and a choice of resolution, FPS and quality. Saved to `Videos\Nenu` or `Music\Nenu`.
- **Weather**: temperature, hourly forecast, sunrise and sunset and a rain alert.
- **Calendar**: next event with a button to join the meeting, the full month and task creation. Works with Google Calendar, Outlook, Notion and Todoist.
- **Productivity**: Pomodoro and timer with configurable sounds (including your own).
- **Calculator and converter**: basic, scientific, currencies with live rates, and units.
- **Quick apps**: your favorite apps one click away.
- **Tray and clipboard**: drag files onto the island to keep them, and see the history of what you copied.
- **System**: volume, brightness, battery, and Bluetooth headphones/mice with their battery level.
- **Claude Code**: a mascot shows when Claude Code is working, waiting for you or at its usage limit.
- **Voice commands** (optional, off by default): hold a key and say "open Spotify". Recognition runs on your computer; no audio is sent to the internet.
- **Customization**: themes and color palettes, notch or floating style, size, position, monitor, module order and global shortcuts. Interface in Portuguese, English and Spanish.

### Default shortcuts

| Action | Shortcut |
| --- | --- |
| Expand / collapse | `Ctrl+Alt+Space` |
| Play / pause | `Ctrl+Alt+P` |
| Next / previous | `Ctrl+Alt+→` / `Ctrl+Alt+←` |
| Start / stop recording | `Ctrl+Alt+R` |
| Start / pause Pomodoro | `Ctrl+Alt+T` |
| Clipboard history | `Ctrl+Alt+V` |
| Show / hide the island | `Ctrl+Alt+H` |

All of them can be changed in Settings (the Nenu icon in the system tray).

## Requirements

- Windows 10 or 11, 64-bit.
- Brightness only works on displays Windows can control (laptops).
- Bluetooth headphone battery shows up when the device reports it to Windows.

## Problems and suggestions

Open an [issue](https://github.com/Rabbit-Developers/Nenu-releases/issues) with your Nenu version, your Windows version and what happened.

## License

Copyright © 2026 Rabbit Developers. All rights reserved.

Nenu is **free for personal use**. The source code is not open and may not be copied, modified or redistributed without permission.
