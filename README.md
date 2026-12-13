<h1 align="center">qBittorrent WinUI Theme</h1>

<p align="center">
  The stock <a href="https://github.com/qbittorrent/qBittorrent">qBittorrent</a> Web UI,
  but in WinUI / Windows 11 style.<br>
  Nice Segoe UI font and icons from Microsoft.
</p>

<p align="center">
  <img src="ScreenShot.jpg" alt="qBittorrent WinUI theme screenshot" width="100%">
</p>

<p align="center">
  <a href="https://github.com/qbittorrent/qBittorrent"><img alt="Made for qBittorrent" src="https://img.shields.io/badge/made%20for-qBittorrent-2b88d8"></a>
  <img alt="Style: WinUI / Windows 11" src="https://img.shields.io/badge/style-WinUI%20%2F%20Windows%2011-0067c0">
  <img alt="Light and dark" src="https://img.shields.io/badge/mode-light%20%2B%20dark-444">
</p>

---

## What you get

- **Windows 11 look:** rounded corners, soft borders, accent colors.
- **Segoe UI Variable font** and **Fluent icons** from Microsoft.
- **Acrylic menus** and **glass dialogs** with blur and shadow.
- **Settings as cards**, with Windows 11 checkboxes and radio buttons.
- **Clean tables:** accent bar on the selected row, guide lines in file trees.
- **Taller, rounded progress bars.**
- **Light and dark mode.** It follows the qBittorrent color scheme setting.

## Install

The theme lives in the `qbwinui` folder. It is an *alternative Web UI*, so you need no plugin.

1. **Download** this repo (`Code` → `Download ZIP`) and unpack it, for example to `C:\qbittorrent-winui`.
2. Open qBittorrent: **Tools → Options → Web UI**.
3. Turn on **Use alternative Web UI** and set the path to the `qbwinui` folder
   (for example `C:\qbittorrent-winui\qbwinui`). It must contain the `private` and `public` folders.
4. Save, open the Web UI in your browser and press **Ctrl + F5**.

> **Docker / qbittorrent-nox:** mount the `qbwinui` folder into the container and use
> that path in the same option (or in `qBittorrent.conf`:
> `WebUI\AlternativeUIEnabled=true` and `WebUI\RootFolder=/path/to/qbwinui`).

To go back to the default look, turn off **Use alternative Web UI**.

## Notes

- Works in **Chrome** and **Firefox**.
- Segoe UI Variable is a Windows font. On other systems the system font is used.
- The theme is a copy of the stock Web UI, so it does not update with qBittorrent.
  If something looks broken after an update, check this repo for a new version.
- Found a problem? Open an issue with a screenshot.

## Credits and license

- [qBittorrent](https://github.com/qbittorrent/qBittorrent) — the Web UI this theme is based on
  (GPL-2.0-or-later). This project is not affiliated with the qBittorrent project.
- [Fluent UI System Icons](https://github.com/microsoft/fluentui-system-icons) by Microsoft (MIT).

Because the Web UI files come from qBittorrent, this repository is also released under the
**GPL-2.0-or-later** license. Add a `LICENSE` file with the GPL text to the repo.
