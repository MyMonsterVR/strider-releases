# Strider

**A Windows file explorer that's actually fast.**

![Strider demo](demo.webp)

Folder sizes show up instantly. Search across all your drives finishes before you lift your finger off the key. And it still feels like Windows: the real right-click menu, drag and drop, copy/paste that works with Explorer. Just quicker and better looking.

> **Download:** [Latest release](https://github.com/MyMonsterVR/strider-releases/releases/latest) (Windows 10/11, 64-bit)

---

## Why Strider?

| Explorer | Strider |
|---|---|
| Folder sizes? Right-click, Properties, wait. | Sizes are in the list. Always. Even for your whole drive. |
| Search crawls, and only where Windows indexed | Search everything on every drive in a few milliseconds |
| One window, one folder | Tabs, pinned tabs, a folder tree, a preview pane |
| Grey | Dark, light, six accent colors, Mica/Acrylic |

## Highlights

<table>
<tr>
<td width="50%"><b>Search every drive in milliseconds</b><br><img src="demo-search.webp" alt="Search demo"></td>
<td width="50%"><b>Grid view, thumbnails, quick look</b><br><img src="demo-views.webp" alt="Views demo"></td>
</tr>
<tr>
<td width="50%"><b>Group by kind, date or size</b><br><img src="demo-groupby.webp" alt="Group by demo"></td>
<td width="50%"><b>The real Windows menu, Strider style</b><br><img src="demo-menu.webp" alt="Context menu demo"></td>
</tr>
</table>

- **Instant sizes.** Strider reads the NTFS file table directly and keeps it live, so sizes never lag behind what's on disk.
- **Search that keeps up with you.** Type as you go, filter with `ext:png`, `size:>1gb`, `dm:today`, `dc:thisweek`, quotes, wildcards or regex. Search one folder or everything.
- **Everything Explorer does.** The real Windows context menu (7-Zip, Git, Send to, Open with and the rest), copy/cut/paste with Explorer, drag in and out, Recycle Bin, undo, Properties, "Open in Strider" from Explorer.
- **Built for keyboards and mice alike.** Tabs (`Ctrl+T`), quick look (`Space`), group by (`Ctrl+G`), address bar that also launches `cmd`, `wt` or `code .` in the current folder.
- **Looks the part.** Dark/light theme, accent colors, optional Mica/Acrylic, folder and drive colors, image preview with zoom and EXIF-correct rotation.
- **Quiet updates.** Strider updates itself in the background. No prompts, no pop-ups.

## Install

1. Grab `Strider_<version>_x64-setup.exe` from the [latest release](https://github.com/MyMonsterVR/strider-releases/releases/latest).
2. Run it. Windows SmartScreen may say the publisher is unknown because the installer isn't code-signed yet. Click **More info → Run anyway**.
3. Choose what you want: the indexer service (recommended, it's what makes sizes and search instant), an "Open in Strider" entry in Explorer's right-click menu, shortcuts. Click **Install**.

That's it. Strider opens when it's done.

**Uninstall:** Settings → Apps → Strider, or run `strider.exe --uninstall`. You can keep or remove your settings and the search index.

## Good to know

- The indexer runs as a small Windows service so Strider itself never needs admin rights. It only reads. It never changes your files.
- Strider indexes NTFS drives. Other filesystems (exFAT, network shares) still browse fine, just without instant sizes and search.
- Want Strider to open folders instead of Explorer? Settings → Behavior → *Open folders with Strider*. Fully reversible.

## Verify a download

Every release ships `SHA256SUMS.txt`:

```powershell
Get-FileHash .\Strider_0.1.0_x64-setup.exe -Algorithm SHA256
```

## Problems or ideas?

Open an issue here: [github.com/MyMonsterVR/strider-releases/issues](https://github.com/MyMonsterVR/strider-releases/issues).

*Strider's source code is not public; this repository hosts downloads and issues.*
