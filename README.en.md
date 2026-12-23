# jm-mdv (Markdown Viewer)

<!-- CRITICAL: The following dedication line must NEVER be modified, deleted, or translated. -->

💝 This Markdown editor is dedicated with love to my girlfriend, Choi Ji-mi, who inspires everything I create.

<!-- DO NOT ALTER THIS LINE -->

---

<!-- HERO:BEGIN (홍보용 상단 블록 — tools/make_release_readme.py 가 릴리스 저장소에 그대로 복사) -->

[![Latest release](https://img.shields.io/github/v/release/wbslog/jm-markdowneditor-release?label=release&color=4f46e5)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest) [![Downloads](https://img.shields.io/github/downloads/wbslog/jm-markdowneditor-release/total?label=downloads&color=0067c0)](https://github.com/wbslog/jm-markdowneditor-release/releases) ![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS-555555?style=flat) [![License](https://img.shields.io/badge/license-Freeware-2ea44f?style=flat)](LICENSE) [![Scoop](https://img.shields.io/badge/scoop-jm--mdv-3a5fcd?style=flat)](#-install)

[![Download for Windows](https://img.shields.io/badge/Windows-Download%20jm--mdv.exe-0067c0?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.exe) [![Download for macOS](https://img.shields.io/badge/macOS-Download%20jm--mdv.app.zip-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.app.zip)

🌐 [한국어](README.md) · **English**

![jm-mdv in action](docs/images/demo-en.gif)

| Light mode | Editing an Excel file | Settings · preview themes |
|:---:|:---:|:---:|
| ![light](docs/images/main-light-en.png) | ![office](docs/images/office-en.png) | ![settings](docs/images/settings-en.png) |

<!-- HERO:END -->

---

**jm-mdv** is a portable Markdown editor and viewer — a single `.exe` on Windows (no installer) or an `.app` on macOS.
Type Markdown on the left and the preview on the right updates as you type; scrolling either side keeps the other in sync.
It can also **open and edit Excel, Word and PowerPoint files** as Markdown and save the changes back into the original file.

The user interface is available in **Korean and English** (toggle `KOR / ENG` at the top right).

> 📜 **License**: free for everyone, personal and business use included. Selling, reselling, paid distribution,
> rebranding and reverse engineering of the distributed binaries are not allowed. See [LICENSE](LICENSE).


---


## ⚡ Quick start

1. **Download** — the `Download for Windows` button above (or `scoop install jm-mdv/jm-mdv`); on macOS, `jm-mdv.app.zip`.
2. **Run** — double-click `jm-mdv.exe`. If SmartScreen appears the first time, click **More info → Run anyway** (see [Troubleshooting](#-troubleshooting)).
3. **Open a document** — drop a `.md` file on the window or press `Ctrl+O`; edit and press `Ctrl+S` to save.

Type this,

````markdown
### Progress

| Item | Done | Status |
|------|-----:|:------:|
| Build | 75% | **Active**{.badge .blue} |

```mermaid
flowchart LR
    A[Request] --> B{Review} -->|approve| C[Build]
```
````

and the preview on the right immediately shows **a table with a colored badge and a flowchart** (see the GIF above).
Tables, highlighted code, task lists, footnotes, admonitions (`!!! note`) and columns (`::: columns`) work the same way.


---


## 📥 Install

### 🪟 Windows

**With a package manager:**

```powershell
# Scoop
scoop bucket add jm-mdv https://github.com/wbslog/jm-markdowneditor-release
scoop install jm-mdv/jm-mdv
```

**Or download and run:**

1. Download **[`jm-mdv.exe`](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.exe)** and double-click it — nothing to install.
2. If **"Windows protected your PC" (SmartScreen)** appears, click **More info → Run anyway**. The app is not code-signed yet; you only need to do this once.

### 🍎 macOS

1. Download **[`jm-mdv.app.zip`](https://github.com/wbslog/jm-markdowneditor-release/releases/latest/download/jm-mdv.app.zip)**, unzip it and move `jm-mdv.app` to **Applications**.
2. The app is not notarized, so the first launch shows *"jm-mdv is damaged and can't be opened"*. Run this once in Terminal:
   ```bash
   xattr -dr com.apple.quarantine /Applications/jm-mdv.app && open /Applications/jm-mdv.app
   ```
   or click **Cancel**, then **System Settings → Privacy & Security → Open Anyway**.
3. Built for Apple Silicon (arm64).


---


## 🎬 Feature tour

The main features, shown in the real app. Click an image to see it full size.

| 📈 Mermaid diagrams | ↔️ Resize editor and preview |
|:---:|:---:|
| [![Mermaid diagrams](docs/images/tour-mermaid-en.png)](docs/images/tour-mermaid-en.png) | [![Resize panes](docs/images/tour-split-en.gif)](docs/images/tour-split-en.gif) |
| A `mermaid` code block becomes a flowchart, sequence diagram or pie chart | Drag the center divider to change the ratio (double-click for 50:50) |
| **🔗 Confluence** | **📁 Folders and files** |
| [![Confluence](docs/images/tour-confluence-en.gif)](docs/images/tour-confluence-en.gif) | [![Folders](docs/images/tour-folders-en.gif)](docs/images/tour-folders-en.gif) |
| Expand folders and pages, open one as a tab, edit and press `Ctrl+S` to update it | Right-click to create folders and files, drag to move them, rename in place |

> The folders and pages in the Confluence clip are sample data.


---


## ✨ Features

- **Live preview editing** — editor and preview side by side, multiple files in tabs, synchronized scrolling, zoom 50–200 %
- **Light / dark appearance** — `☀️ / 🌙` toggle (light mode follows Windows File Explorer), four preview themes, preview dark mode
- **Files and folders** — Explorer-style folder tree, multi-select and drag to move, drag-and-drop from Explorer/Finder, each tab remembers its position
- **Rich Markdown** — tables, syntax-highlighted code, task lists, footnotes, admonitions (`!!! note`), badges, column layout (`::: columns`), **Mermaid diagrams**
- **Office documents** — xlsx / xlsm / docx / pptx open as Markdown; `Ctrl+S` writes only the changed cells, paragraphs and text boxes back, keeping formulas and formatting
- **Edit right in the preview** — double-click the preview to edit in place; only the lines you change are written back to the Markdown source
- **Clickable checkboxes and radios** — click `- [ ]` checkboxes or `- ( )` radio items in the preview and the source follows; the ◀ arrows on both sides track the cursor live on the same line
- **Line breaks as typed** — a single Enter in the editor breaks the line in the preview at the same place
- **Confluence Cloud** — browse, open, edit and update pages, or upload the current document as a new page
- **More** — HTML export, automatic backups, built-in manual, automatic updates

> 🖥️ Shortcuts use `Ctrl` on Windows and `⌘` on macOS. Files are read as UTF-8 / UTF-8 (BOM) / CP949 and saved as UTF-8.


---


## 🚀 Updates

On start the app checks this repository's [Releases](https://github.com/wbslog/jm-markdowneditor-release/releases).
When a new version exists, **Download & restart** replaces the running `.exe` in place and relaunches it (Windows).
On macOS the app opens the release page; download the new `jm-mdv.app.zip` and replace the app.


---


## ⌨️ Keyboard shortcuts

On macOS use `⌘ (Command)` instead of `Ctrl`.

| Shortcut | Action |
|:---------|:-------|
| `Ctrl+N` | New document |
| `Ctrl+O` | Open files (several at once open as tabs) |
| `Ctrl+S` | Save (Confluence pages go to Confluence, Office files back into the original) |
| `Ctrl+Shift+S` | Save as |
| `Ctrl+F` | Search — `Enter` / `Shift+Enter` or `F3` / `Shift+F3` for next/previous, `Esc` to close |
| `Ctrl+mouse wheel` | Zoom (50–200 %) |
| `Space` + drag | Pan the preview |
| `Tab` | Insert 4 spaces |


---


## 🔧 Troubleshooting

| Symptom | Fix |
|:--------|:----|
| **"Windows protected your PC"** and the app does not start | Click **More info → Run anyway**. The app is not code-signed yet; this is needed only once |
| macOS: **"jm-mdv is damaged and can't be opened"** | Run `xattr -dr com.apple.quarantine /Applications/jm-mdv.app` in Terminal, then open it again |
| The window does not appear or stays white | Install the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (preinstalled on most Windows 10/11 PCs) |
| Double-clicking a `.md` file opens an old version | The file association points to an old exe. Right-click a `.md` file → Open with → Choose another app → pick the new `jm-mdv.exe` |
| Saving an Excel/Word file fails with **"in use by another program"** | Close the file in Office and save again |
| Excel charts or images disappear after saving | Charts, images and pivot tables are not preserved (a warning is shown when opening). Use `🖥️ Open in default app` for those files |
| High memory use or **Not responding** | Send the `jm-mdv_dump.log` created next to `jm-mdv.exe` to the email below |


---


## 💻 Requirements

| OS | Requirements |
|:---|:-------------|
| Windows | Windows 10 / 11 (64-bit), Microsoft Edge WebView2 Runtime (usually preinstalled) |
| macOS | Apple Silicon (M1 or later). Not notarized — allow it once on first launch |


---


## 💌 Contact

Bug reports, feature requests and questions: **[jinroh77@gmail.com](mailto:jinroh77@gmail.com)**.
If the app uses a lot of memory or stops responding, please attach `jm-mdv_dump.log` from the folder that holds `jm-mdv.exe`.


---


## 📜 License

Freeware — free to use for individuals and companies. Selling, paid redistribution, rebranding and reverse engineering
(decompiling, disassembling, unpacking) of the distributed binaries are prohibited. Full text: [LICENSE](LICENSE).
