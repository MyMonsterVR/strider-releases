<div align="center">

# Strider

**A blazing-fast file explorer for Windows, macOS & Linux — with instant folder sizes, millisecond search, dual-pane split view, built-in previews, and native shell integration.**

[![Latest Release](https://img.shields.io/github/v/release/MyMonsterVR/strider-releases?style=flat-square&label=Latest%20Release&color=2563eb)](https://github.com/MyMonsterVR/strider-releases/releases/latest)
[![Total Downloads](https://img.shields.io/github/downloads/MyMonsterVR/strider-releases/total?style=flat-square&label=Downloads&color=16a34a)](https://github.com/MyMonsterVR/strider-releases/releases)
[![Windows](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-0078D6?style=flat-square&logo=windows&logoColor=white)](#windows-10--11-64-bit)
[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=flat-square&logo=apple&logoColor=white)](#macos-apple-silicon)
[![Linux](https://img.shields.io/badge/Linux-x64-FCC624?style=flat-square&logo=linux&logoColor=black)](#linux-64-bit)

**[Download Latest Release](https://github.com/MyMonsterVR/strider-releases/releases/latest)** · **[Feature Highlights](#features)** · **[Install Guide](#install)** · **[Search Syntax](#search-syntax--shortcuts)** · **[Report an Issue](https://github.com/MyMonsterVR/strider-releases/issues)**

</div>

![Strider file explorer demo showing instant folder sizes, tabs, and dark mode](demo.webp)

**Folder sizes show up instantly.** **Search across every drive finishes in milliseconds.** Deleting 100,000 files takes a fraction of a second instead of watching a "Calculating…" bar crawl. And Strider still feels native: the real right-click menu, drag and drop with browsers and other apps, copy/paste that works with File Explorer and Finder, and optional one-click default file manager replacement on Windows.

Think **Everything + WizTree**, built straight into a modern, keyboard-first file manager.

---

## Why Strider?

| File Explorer / Finder | Strider |
|---|---|
| Folder sizes? Right-click → Properties → wait. | **Instant folder sizes** in the list, sidebar, and Properties — always live, even for whole drives. |
| Search crawls, and misses unindexed folders | **Millisecond search** across every drive with Everything-style filters (`ext:`, `size:`, `dm:`, `regex:`) and sortable results. |
| One folder per window (or basic tabs) | **Tabs, pinned tabs, dual-pane split view** (`Ctrl+Shift+D`), folder tree, and live in-folder filter bar. |
| Deleting huge folders hangs on "Calculating…" | **Fast Recycle Bin** (~0.2s vs ~17s for 100k files) and **parallel permanent delete** (2–3× faster) with a live Jobs panel. |
| Separate apps just to peek at or tweak files | **Built-in preview pane** for images, PDFs, videos, text, and rendered Markdown (with Mermaid) — plus an **in-app text/Markdown editor**. |
| Rigid defaults and dated UI | **Light/dark themes**, 6 accents + System accent, Mica/Acrylic, folder & drive colors, window zoom, and **fully customizable shortcuts**. |

---

## Visual Tour

<table>
<tr>
<td width="50%"><b>Search every drive in milliseconds</b><br><img src="demo-search.webp" alt="Strider instant multi-drive file search demo"></td>
<td width="50%"><b>Grid view, thumbnails, and Quick Look</b><br><img src="demo-views.webp" alt="Strider grid view, thumbnails, and quick look preview demo"></td>
</tr>
<tr>
<td width="50%"><b>Group by kind, date, or size</b><br><img src="demo-groupby.webp" alt="Strider group by kind, date, and size demo"></td>
<td width="50%"><b>The real Windows context menu, Strider style</b><br><img src="demo-menu.webp" alt="Strider native Windows context menu demo"></td>
</tr>
</table>

---

## Features

### Speed & Instant Indexing
- **Instant folder sizes.** On Windows, Strider reads the NTFS Master File Table (MFT) directly and tails the USN change journal, so folder sizes and drive space stay live as files change. Local FAT32/exFAT drives (USB sticks, SD cards) are indexed too.
- **Millisecond multi-drive search.** Type as you go across one folder or every drive. Filter with `ext:png,jpg`, `size:>1gb`, `dm:today`, `dc:thisweek`, `parent:`, quotes, wildcards, or `regex:`. Sort results by Name, Folder, Modified, Size, or best match.
- **Dramatically faster deletes.** Fast Recycle Bin moves local NTFS items straight into Windows' Recycle Bin (still restorable and undoable with `Ctrl+Z`), while permanent deletes (`Shift+Delete`) and Empty Recycle Bin run in parallel. Track multiple deletes side by side in the **Jobs panel** with live speed, ETA, and per-job cancel.
- **Fast cold start.** Opens immediately without blocking on full index loads.

### Workspace & Power Tools
- **Dual-pane Split View (`Ctrl+Shift+D`).** Two side-by-side panes, each with its own tabs, breadcrumb bar, and live filter. Press `Tab` to switch panes and `F7`/`F8` to copy or move selections across panes.
- **Tabs & drag-across-tabs.** Reorder, pin, duplicate, and reopen closed tabs (`Ctrl+Shift+T`). Drag files over another tab (or switch with `Ctrl+1`–`9`) to drop straight into that folder.
- **Live Filter Bar (`Ctrl+Alt+F`).** Narrow the current folder in real time with `*.png`, `>10mb`, `dm:today`, `ext:pdf`, `type:image`, or `!tmp`.
- **Batch Rename (`Ctrl+Shift+M`).** Rename multiple files at once with find/replace, regex, case transforms, and name/counter/extension templates — all with a live preview.
- **Built-in ZIP Archives.** Right-click to **Compress to ZIP** or **Extract All** (both undoable), batch-extract multiple archives at once, unlock **password-protected ZIPs** (legacy and AES), and extract **multi-part split archives** (`.z01`, `.z02`, …, `.zip`).

### Built-in Preview & Editor
- **Rich Preview Pane (`Space`).** Preview **images** (zoom, 1:1, rotate, checkerboard, EXIF-correct orientation), **PDFs**, **videos** (`mp4`, `m4v`, `mov`, `webm`, `ogv`, `mkv`), **plain text/code** (line numbers, wrap toggle), and **rendered Markdown** (headings, tables, code blocks, local images, and Mermaid diagrams).
- **Edit text & Markdown in place.** Click **Edit** in the preview header to modify files right inside Strider. `Ctrl+S` saves while preserving encoding, BOM, and line endings, with conflict detection and unsaved draft retention.

### Native Integration, Devices & Platforms
- **Now on macOS (Apple Silicon).** Native `.dmg` app with full-disk & external drive indexing, Finder-style copy/move/rename, Trash with undo, Finder clipboard & drag-out interop, real icons, QuickLook thumbnails, volume Eject, Full Disk Access onboarding, and `⌘` shortcuts.
- **Real Windows shell integration.** Full native context menu (7-Zip, Git, Send to, real **"Open with…"** app chooser), Explorer-style copy/move/link drag-out to browsers, email, chat, and Explorer, Recycle Bin, undo/redo, and address bar commands (`cmd`, `pwsh`, `wt`, `code .`).
- **Phones & USB (MTP/WPD) devices.** Browse phones and cameras in This PC and the sidebar — copy, move, rename, delete, and create folders directly on the device, including **phone-to-phone copy/move** (which File Explorer fails on). Live hot-plug detection for USB drives, VHDs, and mapped drives.
- **Network locations.** Add and manage `\\server\share` locations directly from This PC and the sidebar.

### Customization & Polish
- **Fully customizable keyboard shortcuts.** Rebind or unbind any command in **Settings → Shortcuts**.
- **Look & feel.** Light/dark themes, 6 accent colors or live System accent, optional Mica/Acrylic, custom folder & drive colors, customizable Home sidebar (show/hide/reorder), smart per-folder sort/group defaults, and whole-window zoom (`Ctrl+=` / `Ctrl+-` / `Ctrl+0`, 50%–200%).
- **Quiet background updates & in-app changelog.** On Windows, Strider updates itself transactionally in the background with no nagging pop-ups, and you can browse the full changelog anytime via **Settings → About → What's new**.

---

## Install

### Windows (10 / 11, 64-bit)

1. Download `Strider_<version>_x64-setup.exe` from the **[latest release](https://github.com/MyMonsterVR/strider-releases/releases/latest)**.
2. Run the installer. Because the installer isn't code-signed, Windows SmartScreen will show an "Unknown publisher" warning — click **More info → Run anyway**.
3. Pick your options:
   - **Indexer service** *(recommended)* — enables instant folder sizes and millisecond search.
   - **"Open in Strider"** in Explorer's right-click menu.
   - Optional: **"Make Strider my default file manager"** *(reversible anytime in Settings → Behavior)*.
4. Click **Install**. Strider launches automatically when finished.

**Uninstall:** **Settings → Apps → Strider**, or run `strider.exe --uninstall`. You can choose whether to keep or remove your settings and search index.

### macOS (Apple Silicon)

1. Download `Strider_<version>_aarch64.dmg` from the **[latest release](https://github.com/MyMonsterVR/strider-releases/releases/latest)**.
2. Open the `.dmg` and drag **Strider** into **Applications**.
3. The Mac build isn't notarized by Apple yet, so macOS will block it on first launch — allow it in **System Settings → Privacy & Security → Open Anyway**.
4. For full indexing of protected folders (like Desktop, Documents, Downloads, and Trash), click the in-app banner to grant **Full Disk Access** in System Settings, then relaunch.

### Linux (64-bit)

New in 0.1.17. Needs a recent distribution: Ubuntu 24.04, Debian 13, Fedora 40, or newer.

Download the file for your system from the **[latest release](https://github.com/MyMonsterVR/strider-releases/releases/latest)**, then run the command in the folder you saved it to:

| File | For | Install |
|---|---|---|
| `Strider_<version>_amd64.deb` | Ubuntu, Debian, Mint | `sudo apt install ./Strider_*_amd64.deb` |
| `Strider-<version>-1.x86_64.rpm` | Fedora | `sudo dnf install ./Strider-*.x86_64.rpm` |
| `Strider_<version>_amd64.AppImage` | Other distributions, no install needed | `chmod +x Strider_*.AppImage`, then open it |

Strider doesn't update itself on Linux yet, so download new versions from the release page.

---

## Search Syntax & Shortcuts

<details>
<summary><b>Search Syntax Quick Reference</b> (press <code>F1</code> in the search bar anytime)</summary>

| Syntax | Meaning | Example |
|---|---|---|
| `word1 word2` | Match all terms (AND) | `annual report` |
| `"exact phrase"` | Match phrase with spaces | `"tax return"` |
| `!word` | Exclude matches | `!draft` |
| `*` / `?` | Wildcards | `*.tmp` |
| `ext:a,b` | Filter by extension(s) | `ext:png,jpg,webp` |
| `size:>N` / `<N` / `A..B` | Filter by size (`b`, `kb`, `mb`, `gb`, `tb`) | `size:>500mb` |
| `dm:` / `dc:` | Modified / Created (`today`, `thisweek`, `thismonth`, `YYYY-MM-DD`, ranges) | `dm:thisweek` |
| `folder:` / `file:` | Only folders or only files | `folder: backup` |
| `parent:<path>` | Inside folder (any depth) | `parent:D:\Projects` |
| `regex:<pattern>` | Regular expression match | `regex:^IMG_\d+\.jpg$` |
| `case:<query>` | Case-sensitive query (prefix) | `case:README` |
| `wfn:<name>` | Exact whole file name | `wfn:package.json` |

</details>

<details>
<summary><b>Default Keyboard Shortcuts</b> (all customizable in Settings → Shortcuts; use <code>⌘</code> on macOS)</summary>

| Shortcut | Action |
|---|---|
| `Ctrl+F` / `Ctrl+Shift+F` | Search this folder / Search everywhere |
| `Ctrl+Alt+F` | Toggle live filter bar |
| `Ctrl+Shift+D` | Toggle dual-pane split view (`Tab` switches pane, `F7`/`F8` copy/move) |
| `Ctrl+T` / `Ctrl+W` / `Ctrl+Shift+T` | New tab / Close tab / Reopen closed tab |
| `Space` | Quick Look preview (images, PDFs, video, text, Markdown) |
| `Ctrl+Shift+M` | Batch rename (2+ selected items) |
| `Ctrl+G` | Group by |
| `Ctrl+H` | Toggle hidden files |
| `Ctrl+L` / `Alt+D` | Focus address bar (also runs `cmd`, `pwsh`, `wt`, `code .`) |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Zoom window in / out / reset to 100% |
| `Delete` / `Shift+Delete` | Fast Recycle Bin / Parallel permanent delete |
| `Ctrl+Z` / `Ctrl+Y` | Undo / Redo |
| `Ctrl+` `` ` `` | Open terminal in current folder |

</details>

---

## Good to Know

- **Read-only indexer service (Windows):** `StriderIndexer` runs as a lightweight background service so Strider itself never needs admin rights. It only reads filesystem metadata — it never modifies your files.
- **Privacy & offline-first:** Strider runs 100% locally. The only network requests are checking for app updates and fetching release notes when you open **What's new**.
- **Filesystems:** On Windows, NTFS/ReFS volumes get instant MFT sizes and live USN updates; local FAT32/exFAT drives are also indexed; network shares and MTP phones browse on demand. On macOS, local and external volumes are indexed on startup while showing cached sizes immediately.
- **Verify a download:** Every release includes `SHA256SUMS.txt`:
  ```powershell
  # Windows (PowerShell)
  Get-FileHash .\Strider_0.1.18_x64-setup.exe -Algorithm SHA256
  ```
  ```bash
  # macOS
  shasum -a 256 Strider_0.1.18_aarch64.dmg
  ```
  ```bash
  # Linux
  sha256sum Strider_0.1.18_amd64.deb
  ```

---

## Feedback, Bugs & Feature Requests

Have an idea, bug report, or question? **[Open an issue](https://github.com/MyMonsterVR/strider-releases/issues)** — or star the repo to follow new releases!

*Strider's source code is not public; this repository hosts official releases, changelogs, and issue tracking.*
