<p align="center">
  <img src="logo.png" alt="RCWinCommand logo" width="128">
</p>

<h1 align="center">RCWinCommand</h1>

<p align="center">
  Launch every <b>Windows key</b> shortcut with a single click.<br>
  <a href="Readmeit.md">🇮🇹 Leggi in italiano</a>
</p>

---

## What is it?

**RCWinCommand** is a small, fast desktop app for Windows with a dark, Windows 11–style
interface. Every card is a `Win + <key>` shortcut: click it and the app sends the key
combination to the system, exactly as if you had pressed it on the keyboard.

It is handy for touch screens, tablets, presentations, streaming setups, accessibility
needs, or just to *discover* all the shortcuts hidden behind the Windows key.

## Features

- **67 shortcuts** grouped in 6 categories: Main, System, Windows & desktops,
  Taskbar, Screen & media, Accessibility
- **Search** by name, description or key (e.g. `shift s`, `emoji`, `desktop`)
- **Category filters** and a responsive card grid
- **Delay** before sending (instant / 2 s / 5 s) — useful for shortcuts that act on the
  active window, such as snap with the arrow keys
- **Minimize after click** — hides RCWinCommand so the shortcut reaches the window you were using
- **Always on top** mode
- Visual feedback on every click and a status bar
- Native look: custom dark title bar, Segoe UI font, Windows 11 accent colors
- Single portable `.exe`, no installer, no background service

## Included shortcuts (excerpt)

| Shortcut | Action | Shortcut | Action |
|---|---|---|---|
| `Win + S` / `Q` | Search | `Win + E` | File Explorer |
| `Win + R` | Run | `Win + D` | Show / hide desktop |
| `Win + M` | Minimize all | `Win + L` | Lock screen |
| `Win + X` | Power user menu | `Win + I` | Settings |
| `Win + A` | Quick settings | `Win + V` | Clipboard history |
| `Win + P` | Project | `Win + K` | Cast |
| `Win + Z` | Snap layouts | `Win + Shift + S` | Screenshot / Snipping tool |
| `Win + Alt + R` | Record (Game Bar) | `Win + Ctrl + D` | New virtual desktop |

…and many more: window snapping, virtual desktops, taskbar apps `1`–`9`, magnifier,
Narrator, on-screen keyboard, color filters, HDR, and so on.

## Requirements

- Windows 10 or Windows 11, 64-bit
- A graphics driver with OpenGL 2.0 or newer (standard on any modern PC;
  may be missing in some virtual machines or remote sessions)

## Usage

1. Download `RCWinCommand.exe` and double-click it.
2. Click any card to send the shortcut.
3. Use the bottom bar to set a delay, minimize the app after each click, or keep it on top.
4. Click the **ⓘ** button in the title bar for the *About* window.

## Notes

- Some shortcuts depend on your Windows version and settings. For example, `Win + C`
  opens Copilot on recent Windows 11 builds, and `Win + Ctrl + C` (color filters)
  works only if the feature is enabled in Settings.
- The executable is **not code-signed**, so Windows SmartScreen may show a warning the
  first time. Choose *More info → Run anyway* if you trust the file.
- RCWinCommand does not read your keyboard, does not use the network and does not
  collect any data. It only *sends* the key combination you click.

## Author

**Raffaele Catapano** — [github.com/MrGodLink](https://github.com/MrGodLink)

## License

Released under the [MIT License](LICENSE).
This project is distributed **in binary form only**: the source code is not published.
