<p align="center">
  <img src="tray.png" width="96" alt="Tar V icon">
</p>

<h1 align="center">Tar V</h1>

<p align="center">
  <strong>A fast, clean, and customizable local launcher for Windows</strong><br>
  <sub>Keep apps, games, files, folders, and shortcuts in one place · 100% local · Sandboxed with strict CSP</sub>
</p>

<p align="center">
  <a href="./README.md">简体中文</a>
  &nbsp;·&nbsp;
  <strong>English</strong>
  &nbsp;·&nbsp;
  <a href="./README.ja.md">日本語</a>
  &nbsp;·&nbsp;
  <a href="./README.fr.md">Français</a>
</p>

<p align="center">
  <a href="#preview">Preview</a>
  &nbsp;·&nbsp;
  <a href="#features">Features</a>
  &nbsp;·&nbsp;
  <a href="#install-and-upgrade">Install</a>
  &nbsp;·&nbsp;
  <a href="#security-design">Security</a>
  &nbsp;·&nbsp;
  <a href="#development">Development</a>
  &nbsp;·&nbsp;
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-2.0.1-61269C?style=flat-square" alt="Version 2.0.1">
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?style=flat-square&logo=windows&logoColor=white" alt="Windows 10 and 11">
  <img src="https://img.shields.io/badge/framework-Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-2EA44F?style=flat-square" alt="MIT License"></a>
</p>

---

## Overview

Tar V is a local quick-launch panel built for Windows. It brings applications, Steam games, files, folders, URLs, and shortcuts into a panel that is always one hotkey away, instead of leaving frequently used items scattered across the desktop, Start menu, and nested folders.

Open Tar V with a global hotkey, browse groups or search, and launch an item directly. The panel supports drag-and-drop, group management, batch editing, elevated launch, automatic hiding, and several keyboard and mouse navigation options. Configuration and icon caches stay on the local computer; no account or cloud service is required.

---

## Preview

### Launcher panel

<p align="center">
  <img src="docs/screenshots/panel.png" width="760" alt="Tar V launcher panel">
  <br>
  <sub>Groups, search, native Windows icons, and quick launching</sub>
</p>

### Settings Center

<table>
  <tr>
    <td align="center"><strong>Dark</strong></td>
    <td align="center"><strong>Light</strong></td>
  </tr>
  <tr>
    <td><img src="docs/screenshots/settings.png" alt="Tar V Settings Center in dark mode"></td>
    <td><img src="docs/screenshots/settings-light.png" alt="Tar V Settings Center in light mode"></td>
  </tr>
</table>

> [!NOTE]
> Screenshots use test configuration and built-in Windows entries. They contain no personal files, accounts, or local paths.

---

## Features

### Quick access and launching

- Show or hide the panel with a customizable global hotkey.
- Choose single-click or double-click launching.
- Launch normally or request elevation for a single launch.
- Hide the panel after launch, when it loses focus, or when `Esc` is pressed.
- Open the panel at the screen center or near the pointer.

### Item and group management

- Supports applications, games, files, folders, URLs, `.lnk`, and `.url` shortcuts.
- Drop files, folders, or shortcuts onto the panel to add them, or batch-import from a folder.
- Create, rename, delete, and drag groups; reorder items by insertion or position swapping.
- Use the context menu to launch, elevate, reveal, edit, or remove an item.

### Search and batch actions

- Filter names and groups as you type.
- Move several items or update their launch arguments and elevation preference together.
- Sort items by name, remove duplicates, scan for missing local targets, and remove empty groups.

### Personalization & group switching

- Dark, light, and system themes; independent or synchronized launcher and Settings Center colors, opacity, corner radius, columns, font sizes, and optional icon-only layout.
- Switch groups by clicking tabs, hovering, scrolling the mouse wheel, or pressing `1`–`9`.

### Backup and restore

- Export groups, items, and settings to JSON; validate fields, types, lengths, and references before import.
- Review a change summary before applying a backup, with explicit warnings for autostart, global hotkeys, and elevated items.

---

## Settings Center

| Area | Controls |
| :--- | :--- |
| **General** | Display language, launch at sign-in, search-box visibility |
| **Appearance** | Theme, Settings Center follow mode, colors, opacity, corners, columns, labels, and font sizes |
| **Preferences** | Single/double-click launch, drag behavior, hide after launch, hide when focus is lost |
| **Show and hide** | Global hotkey, `Esc` behavior, window position, and centering |
| **Group switching** | Hover, mouse-wheel, and number-key switching |
| **Common apps** | Shortcuts for built-in Windows tools |
| **Maintenance** | Icon repair, sorting, duplicate cleanup, missing targets, and empty groups |
| **Backup and restore** | Export configuration, review and import backups |

---

## Install and upgrade

### Install

1. Download `Tar V Setup 2.0.1.exe` from [Releases](../../releases).
2. Run the installer and select an installation directory.
3. Choose whether to create Desktop and Start menu shortcuts.
4. Start Tar V and configure the global hotkey and common entries in Settings.

The NSIS installer supports a custom destination and registers Tar V in Windows Apps & Features.

### Upgrade from 2.0.0 or 1.x

Version 2.0.1 preserves existing groups, items, and settings while removing confirmed obsolete experimental fields. Export a JSON backup from “Backup and restore” before upgrading so you always have a recovery point.

<details>
<summary><strong>Release notes for 2.0.1 &amp; 2.0.0</strong></summary>

### What's new in 2.0.1

- Fixed dropped, batch-imported, and manually added entries appearing before persistence succeeded, disappearing after restart, or failing to launch.
- Shortcuts retain their original source and resolve again before launch; missing targets can be repaired from a high-confidence candidate only after confirmation.
- Directories always use the current Windows folder-type icon.
- Improved `.exe`, `.lnk`, `.url`, resource-index, and Squirrel.Windows icon resolution (including `Update.exe --processStart` apps like Discord).
- Icon caches key on complete item source to prevent unrelated apps or paths from colliding.
- Background migration deduplicates requests and commits icon metadata only.
- Unified context menus with no Emoji, keyboard navigation, focus restoration, and distinct destructive styling.
- Launch failures now show structured messages without raw PowerShell/CLIXML streams.
- Settings save transactionally: failed hotkey or autostart updates roll back both system state and config.
- Icon request, cache-record, and data-URL sizes are bounded.

### What's new in 2.0.0

- **More reliable Windows icons**: reads shortcut-declared icon files & resource indexes, handles protocol shortcuts such as Steam, adds bounded LRU caches and clear fallbacks.
- **Redesigned Settings Center**: compact horizontal navigation, dark/light/system themes, follow-theme toggle, instant preview with rollback, and solid-color visual system.
- **Performance, stability & security**: separated large icon payloads from main config, bounded caches, released closed settings-window refs, hardened IPC/import/arguments/boundaries, strict sandbox & CSP, and release sanitization audit.

</details>

### Icon compatibility

Tar V checks the item target, the shortcut file, and any icon file/resource index declared by that shortcut, falling back by protocol when needed. If an upgraded entry still shows an old icon, open **Settings Center → Maintenance → Icon repair**, or re-add the original `.lnk` / `.url` shortcut.

---

## Security design

Tar V launches local programs, resolves shortcuts, and reads icons, crossing desktop security boundaries that web apps do not have. Those capabilities are constrained as follows:

| Boundary | Control |
| :--- | :--- |
| **Launch arguments** | Parses arguments into an array and spawns processes without a shell. Batch files use dedicated escaping and reject `%VAR%` and `!VAR!` expansion payloads. |
| **Elevated launch** | Requests authorization via Windows UAC with target and arguments kept strictly separate. |
| **PowerShell** | Uses UTF-16LE `EncodedCommand` and passes paths and arguments as literals. |
| **Renderer isolation** | Enables `sandbox` and `contextIsolation`, disables `nodeIntegration`, and blocks external navigation and pop-ups. |
| **Content Security Policy** | Rejects remote scripts, inline scripts, inline events, and plugin objects; fonts are bundled locally. |
| **Configuration import** | Allows known fields and types only, bounds counts/lengths, rejects dangling groups and duplicate IDs, and confirms sensitive changes. |
| **IPC** | Validates source window, top-level frame, and local page; launch requests pass an item ID and the main process reloads the validated target. |
| **File access** | Normalizes paths and enforces boundaries around user-authorized files and directories. |
| **Release audit** | Scans packaged content for local paths, credential patterns, and personal-data traces. |

> [!CAUTION]
> Do not publish directly exploitable security details in a public issue. Open an issue without technical details first to establish a private channel with the maintainer.

### Local data and privacy

- No account required; configuration, backups, and icon caches stay local and are never uploaded.
- Hide usernames, file paths, and private application names before posting screenshots in public issues.

---

## Development

### Requirements & run locally

Requires Windows 10 or 11 (x64), Node.js 20+, and npm:

```powershell
git clone https://github.com/StarsofDeduce/Tar-V.git
cd Tar-V
npm install
npm start
```

### Tests & release build

```powershell
# Node.js functional & security tests (escaping, path guards, schema, injection payloads)
npm test

# Electron renderer regression test (sandbox, strict CSP, preload bridge, blocked navigation)
npm run test:renderer

# Build installer/unpacked app and run release sanitization audit
npm run dist
npm run audit:release
```

| Default output | Purpose |
| :--- | :--- |
| `dist/Tar V Setup 2.0.1.exe` | Windows x64 NSIS installer |
| `dist/win-unpacked/Tar V.exe` | Unpacked build for local verification |

<details>
<summary><strong>Project structure</strong></summary>

```text
Tar-V/
├── main.js                  # Electron main process, windows, tray, and IPC
├── preload.js               # Restricted Renderer API bridge
├── lib/
│   ├── args.js              # Windows argument parsing and escaping
│   ├── config-schema.js     # Configuration import validation
│   ├── icon-cache.js        # Entry- and byte-bounded LRU icon cache
│   ├── icon-service.js      # Icon resolution, extraction, cache, and fallbacks
│   ├── launch-policy.js     # Launch target and permission policy
│   ├── launch.js            # Process launch flow
│   ├── path-guard.js        # File-system access boundaries
│   ├── powershell.js        # Encoded PowerShell invocation and icon extraction
│   ├── security-boundary.js # Window, navigation, and IPC source validation
│   └── shortcut.js          # `.lnk`, `.url`, and protocol resolution
├── renderer/                # Launcher, Settings Center, styles, and local fonts
├── scripts/                 # Release-audit tooling
├── test/                    # Functional, security, icon, and renderer tests
├── docs/screenshots/        # README screenshots
├── tray.png                 # Application and tray icon
├── package.json             # Scripts, dependencies, and build configuration
└── LICENSE                  # MIT License
```

</details>

---

## FAQ

<details>
<summary><strong>Why do some games show a generic icon?</strong></summary>

A game shortcut may be only a protocol URL such as `steam://` with no directly readable image. Tar V first tries the local icon declared by the shortcut and falls back to a protocol icon if the platform moved or removed that resource.

</details>

<details>
<summary><strong>Why does elevated launch display a UAC prompt?</strong></summary>

That prompt is the Windows permission boundary. Tar V never bypasses UAC and requests elevation only when you explicitly choose an elevated launch.

</details>

<details>
<summary><strong>Can I synchronize multiple computers?</strong></summary>

There is no cloud sync in the current release. Export JSON from “Backup and restore” and import it on another computer (target files and apps must exist at compatible paths).

</details>

<details>
<summary><strong>Does Tar V support macOS or Linux?</strong></summary>

Not currently. Icon extraction, shortcut parsing, global launching, and packaging are designed specifically for Windows.

</details>

---

## License

Tar V is available under the [MIT License](./LICENSE).

<p align="center">
  <sub>Made with care by <a href="https://github.com/StarsofDeduce">StarsofDeduce</a></sub>
</p>
