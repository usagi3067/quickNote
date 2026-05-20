# QuickNote

> A minimalist macOS menu bar app that uses global hotkeys to quickly capture terminal commands and selected text into a daily Markdown note, without interrupting your workflow.

![macOS](https://img.shields.io/badge/macOS-14.0+-blue)
![Swift](https://img.shields.io/badge/Swift-5.9-orange)
![License](https://img.shields.io/badge/license-MIT-green)

---

## Why Do We Need QuickNote?

Have you encountered any of these scenarios:

- 💻 Typed a complex command in the terminal, want to note it down but don’t want to switch to a note‑taking app
- 📝 Saw a useful piece of text, want to save it without interrupting your current train of thought
- 🔍 Later want to review “what I did today,” only to find the terminal history has already been cleared
- ⚡ Need a **zero‑friction** recording tool that works with a single shortcut key

**QuickNote was created for exactly this purpose.**

## Core Features

### 🎯 Two Recording Modes

| Mode | Shortcut | Purpose | Applicable Scenarios |
|------|----------|---------|----------------------|
| **Listening Mode** | `Cmd+D` toggle on/off | Captures every character you type, records a line when you press Enter | Terminal commands, quick notes |
| **Selection Append** | `Cmd+Shift+D` | After selecting any text, append it to the note with one click | Browser, documents, chat logs |

### 📅 Automatic Organization

- One file per day: `note_2026_03_04.md`
- Automatic timestamps: `### 14:32`
- Markdown format for easy searching and organization

### 🔒 Privacy First

- All data stored locally (default `~/Documents/QuickNotes/`)
- No network requests, no data upload
- Customizable storage directory

### 🎨 Minimalist Design

- Menu bar stays visible, no Dock icon
- Icon turns red while listening `●`, idle icon is `○`
- Does not interfere with your workflow

---

## Quick Start

### Installation

1. Go to [Releases](../../releases) and download the latest `QuickNote.zip`
2. After extracting, drag `QuickNote.app` to the **Applications** folder
3. **First launch:** Right‑click the app → select **Open** (bypass macOS security checks)

**If right‑clicking still shows a security warning:**

Run the following command in Terminal to remove the quarantine attribute:
```bash
cd /Applications  # 或你放置 App 的目录
xattr -cr QuickNote.app
```
Then the app can be opened normally.

### Grant Permissions

On first launch you will be prompted to grant two permissions (required):

1. **Accessibility** — used to read selected text  
2. **Input Monitoring** — used for global keyboard listening

Path: `系统设置 → 隐私与安全性 → 辅助功能 / 输入监控`

After granting, restart the app to use it.

## Usage Example

### Scenario 1: Record Terminal Commands

```bash
# 按 Cmd+D 开启监听（菜单栏图标变红）
git clone https://github.com/user/repo.git
cd repo
npm install
# 再按 Cmd+D 停止监听
```

**Generated Note:**
```markdown
### 14:32
1. git clone https://github.com/user/repo.git
2. cd repo
3. npm install
```

### Scenario 2: Save Web Page Text

Select a passage in the browser → press `Cmd+Shift+D` → automatically append to today's note:

```markdown
### 15:20 ✂️
> 这是从网页上选中的一段重要内容
```

---

## Frequently Asked Questions

### Q: Does the listening mode record pinyin when using a Chinese input method?

**A:** Yes, this is a low‑level limitation of macOS keyboard listening. ``CGEventTap`` captures the raw keystrokes before IME conversion.

**Solution:** For Chinese text, use ``Cmd+Shift+D`` to select and append; the listening mode is more suitable for terminal commands (pure ASCII).

### Q: Why does selecting text only work in the terminal?

**A:** Fixed. The latest version uses a clipboard‑simulation approach, supporting all apps (browsers, VS Code, WeChat, etc.).

### Q: How can I change the note storage location?

**A:** Click the menu bar icon → Settings → Choose folder.

### Q: Can I customize the shortcut keys?

**A:** The current version does not support this; the shortcuts are fixed to ``Cmd+D`` and ``Cmd+Shift+D``.

## Build from Source

If you want to compile it yourself:

```bash
# 克隆仓库
git clone https://github.com/你的用户名/QuickNote.git
cd QuickNote

# 构建（需要 Xcode 或 Command Line Tools）
./build.sh

# 运行
open QuickNote.app
```

**System Requirements:**
- macOS 14.0+
- Xcode 15+ or Command Line Tools

---

## Technology Stack

- **Language:** Swift 5.9
- **Frameworks:** AppKit, CoreGraphics
- **Build:** Swift Package Manager
- **Permissions:** CGEventTap (global keyboard monitoring), AXUIElement (accessibility)

## Open Source License

MIT License – free to use, modify, and distribute.

---

## Contribution

Welcome to submit Issues and Pull Requests!

If this tool is helpful to you, give it a ⭐ 😊