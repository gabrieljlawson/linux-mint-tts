# Text to Speech for Linux Mint

Text to Speech for Linux Mint (TTS) is a free, easy-to-use utility that allows Linux Mint users to listen to written text using Microsoft's natural-sounding neural voices.

## Download the Latest Version

[**Download Text to Speech for Linux Mint**](../../releases/latest)

Visit the release page to download the latest installation package and view installation instructions.

## Project Overview

Text to Speech for Linux Mint started as an attempt to solve a practical problem: getting reliable text-to-speech playback working smoothly with Scrivener on Linux Mint.

The project eventually evolved into a standalone, clipboard-based text-to-speech utility designed for Linux Mint Cinnamon.

The application now works independently of Scrivener and can be used with virtually any application that allows text to be copied to the clipboard, including word processors, web browsers, email applications, and PDF readers.

## How It Works

Simply select the desired text, copy it to the clipboard, and use a keyboard shortcut to begin listening.

Because the application reads a copy of the text from the clipboard rather than directly from the source document, users can edit, remove, or add to the original document during or after playback without interrupting the reading process.

This makes the application particularly useful for writers, editors, and anyone who wants to proofread their work by listening to it.

## Features

- Clipboard-based speech playback
- Application-independent operation
- Ability to edit the original document during playback
- Natural-sounding Microsoft neural voices
- Keyboard shortcut support
- Pause / Resume / Stop controls
- Voice audition and language selection
- Configurable default voice
- Automatic keyboard shortcut conflict handling
- Automatic installation of required software
- Automatic updating of the edge-tts speech engine during installation
- Desktop and application menu integration
- Safe uninstall support
- X11 clipboard support
- Wayland clipboard fallback support

## Tested primarily on:

- Linux Mint Cinnamon 22.2
- Linux Mint Cinnamon 22.3

An active internet connection is required during installation and text-to-speech playback.

## Screenshots

### Main Window

![Main Window](screenshots/main-window.png)

### Keyboard Shortcuts

![Keyboard Shortcuts](screenshots/shortcuts.png)

### Help Window

![Help Window](screenshots/help-window.png)

### Select a Language

![Language Window](screenshots/language.png)

### Select a Voice

![Voice Window](screenshots/voice.png)

### UNINSTALL

![Uninstall Selection](screenshots/uninstall.png)

---

## Installation

### Option 1 — Graphical method

1. Right-click `install.sh`
2. Choose: `Properties → Permissions`
3. Enable: `Allow executing file as program`
4. Close Properties
5. Double-click `install.sh`
6. Choose: `Run in Terminal`

If `install.sh` opens in a text editor instead of running, the file probably does not have Execute permission enabled yet.

---

### Option 2 — Terminal method

```bash
chmod +x /path/to/TTS-Linux-Mint/install.sh
bash /path/to/TTS-Linux-Mint/install.sh
```

Example if the package is in Downloads:

```bash
chmod +x ~/Downloads/TTS-Linux-Mint/install.sh
bash ~/Downloads/TTS-Linux-Mint/install.sh
```

---

## Quick Start

1. Copy text to the clipboard.

2. Press your installed shortcut keys:

```text
Ctrl + Alt + .   → Start Speaking
Ctrl + Alt + /   → Pause / Resume
Ctrl + Alt + ,   → Stop Speaking
```

If shortcut conflicts occurred during install, the following may have been installed instead:

```text
Super + Alt + .  → Start Speaking
Super + Alt + /  → Pause / Resume
Super + Alt + ,  → Stop Speaking
```

Super = Windows key.

See `README.txt` for additional shortcut information.

3. Use TTS Voice Audition to:

- choose language
- preview voices
- set your default voice

---

## Uninstall

### Menu method

Right-click:

```text
TTS Voice Audition → Uninstall TTS App
```

Do not use the generic Linux Mint “Uninstall” option if it appears.

### Terminal method

```bash
bash ~/Voices/uninstall.sh
```

---

## Clipboard Support

Linux Mint TTS supports:

- `xclip`
- `xsel`
- `wl-clipboard` / `wl-paste`

Wayland support depends on actually running a Wayland session.

If `wl-paste` cannot connect to a Wayland server, the tool falls back to `xclip` or `xsel`.

To check your current session type:

```bash
echo $XDG_SESSION_TYPE
echo $WAYLAND_DISPLAY
```

---

## Contact

gabrieljlawson@gmail.com
