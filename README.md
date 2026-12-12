# Ornata Lighting (ornata-macos)

A macOS app for per-key RGB lighting of the **Razer Ornata Chroma** keyboard,
with macros and control of a **Razer Basilisk V3** mouse. Built and tested on
Apple Silicon with macOS 26 (Tahoe).

**Download:** DMG and PKG on the
[Releases page](https://github.com/andrelindner/ornata-macos/releases/latest).

![The main window: the keyboard with its colors, the devices, profiles and macros in the sidebar](docs/screenshots/keyboard.png)

## Why this exists

Razer **Synapse 4 for Mac doesn't support the Ornata Chroma**, and the community
app [razer-macos](https://github.com/stickoking/razer-macos) only offers
whole-keyboard effects. The keyboard itself accepts a custom frame over a 6×22
matrix, so this app can give every key its own color.

## Features

- **Paint the keyboard**: click or drag over keys on a board with the real key
  sizes, in the German (QWERTZ, ISO) or US (QWERTY, ANSI) layout. Paint whole
  groups (WASD, arrows, letters, F-keys, numpad …), set a background color and
  the brightness.
- **Profiles**: save, open, delete and apply them from the sidebar. They live in
  `~/Library/Application Support/Ornata Lighting/profiles/` and survive updates.
- **Macros** with a shortcut such as Ctrl+F+G: record keys and mouse clicks with
  their timing, edit them, play them once, several times or until you press the
  shortcut again. See [Macros](#macros).
- **Mouse** (Basilisk V3): color, spectrum, wave, off, brightness and DPI.
- **Keeps the lighting**: applies the default profile at launch and re-sends the
  current one after wake and unlock. A single startup color can be stored on the
  keyboard for power-on.
- **Backup and restore** of profiles, settings and macros to any folder, also a
  network share or iCloud Drive.
- **Menu-bar icon**: the app keeps running there with the window closed, and can
  apply the default profile, turn the keyboard off and switch macros on or off.

## Install

1. Download the DMG or PKG from the
   [latest release](https://github.com/andrelindner/ornata-macos/releases/latest)
   and install *Ornata Lighting* into Applications.
2. The builds are unsigned and for Apple Silicon only. On first launch,
   right-click the app and choose *Open*, or run:

   ```bash
   xattr -dr com.apple.quarantine "/Applications/Ornata Lighting.app"
   ```

> **Quit the razer-macos app first.** It opens the keyboard exclusively, so this
> app can't reach it while that one runs.

## Macros

The Ornata Chroma can't store macros, so Ornata Lighting plays them.

![A macro: shortcut Ctrl+F+G, repeated until the shortcut is pressed again, three keys and two clicks on a timeline](docs/screenshots/macros.png)

- **Shortcut**: one to three keys plus Ctrl, Alt, Shift or Cmd. The macro starts
  when you let go of it; pressing it again stops the macro and releases every key
  and button it holds. Keys you already hold, like W for walking, don't get in
  the way.
- **Record** keys and mouse clicks in any app. Start and how long each one is
  held are measured. Clicks into this app's windows and mouse movement aren't
  recorded. **Stop** or the macro's shortcut ends the recording.
- **Clicks** play where the mouse is at that moment or, switchable per click, at
  the spot where they were recorded.
- **Edit** every entry afterwards, or build a macro by hand with **Add key** and
  **Add click**. **Test in 3 s** plays it without the shortcut.

macOS asks once for **Input Monitoring** (shortcuts, recording) and
**Accessibility** (pressing keys, clicking); the macro view shows what is
missing. As the app is unsigned, macOS may ask again after an update. Macros are
synthetic events: games that read the hardware directly ignore them, and many
online games forbid macros.

## Settings

Open them with ⌘, or **Settings** in the sidebar.

<img src="docs/screenshots/settings.png" width="420" alt="The settings window, tab General">

- **General**: start at login, open the window at launch, keyboard layout, apply
  the default profile at launch, re-apply after wake and unlock, and the startup
  color stored on the keyboard.
- **Backup**: a backup folder, automatic backups after changes, how long deleted
  profiles are kept (7, 30, 90 days or forever), **Back Up Now** and **Restore
  from Backup…** with a preview of what comes back. The backup consists of plain
  JSON files, readable without the app.
- **iCloud**: puts the backup into `iCloud Drive/Ornata Lighting`.

## Profile format

A profile is a small JSON file:

```json
{
  "brightness": 100,
  "background": "#000000",
  "groups": { "movement": ["W", "A", "S", "D"] },
  "keys": { "movement": "#ff2020", "ARROWS": "#3a7afe", "F1,F2,F3": "#ff7a00" }
}
```

`keys` maps a key name (`ESC`, `F1`, `W`, `SPACE`, `KP5` …), a comma list, a
built-in group or one of your `groups` to a color. Keys you don't name get the
`background`. Examples are in [`app/scenes/`](app/scenes).

## Limitations

- The keyboard forgets per-key colors when it loses power; only one startup
  color can be stored on it. That's why the app re-sends the profile.
- The mouse is lit as one zone; the wave effect has a direction but no speed.
- Only the Basilisk V3 is supported as a mouse. Other Ornata models are
  recognized but not tested.

## Build from source

Needs macOS on Apple Silicon, Node.js 18+, the Xcode Command Line Tools
(`xcode-select --install`) and [razer-macos](https://github.com/stickoking/razer-macos/releases)
installed: its native addon `addon.node` is GPL and device-specific, so it isn't
in this repository and `setup.sh` copies it from the installed app.

```bash
git clone https://github.com/andrelindner/ornata-macos.git
cd ornata-macos/app
./setup.sh      # copies addon.node from /Applications/Razer macOS.app
npm install
npm start       # builds the macro helper and runs the app in development
npm run dist    # builds dist/Ornata Lighting-<version>-arm64.dmg and .pkg
```

A development run has its own settings folder, never touches the login item, and
its macro helper only simulates (`--dry-run`).

Code layout: `app/src/` holds the Electron app (main process, main window,
settings window, macros), `app/engine/` the device access and key layout,
`app/native/ornata-keys.swift` the macro helper. Each keyboard row is written
with the OpenRazer `matrix_custom_frame` command through `addon.node`.

## Credits and license

Built on [OpenRazer](https://github.com/openrazer/openrazer),
[librazermacos](https://github.com/stickoking/librazermacos) and
[razer-macos](https://github.com/stickoking/razer-macos). Because it uses their
GPL code, this project is licensed under the **GNU General Public License v2.0 or
later**, see [LICENSE](LICENSE).

Not affiliated with or endorsed by Razer Inc. "Razer", "Ornata", "Basilisk" and
"Chroma" are trademarks of Razer Inc.
