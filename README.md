# Avatar Homebrew Tap

English | [简体中文](README_zh.md)

A personal Homebrew Tap for macOS users, offering a curated collection of utility applications I maintain.

Built on a simple promise: **privacy first**, no ads, **no forced sign-up**, and ready to use right out of the box.

> 💡 **Cross-Platform Availability**
> While this tap is primarily designed for macOS users, we know you might also work on **Windows** or **Linux**. To help you use the same tools seamlessly across different environments, this guide also includes official installation paths for Windows (Winget) and Linux (Snap/Flatpak/Curl) near the bottom.

---

## 🍎 macOS Installation (Primary)

You can easily tap this repository and install the applications using Homebrew:

### 1. Tap the Repository
```shell
brew tap huanguan1978/tap
```

### 2. Available Packages
Once tapped, install any of the following applications:

| Package | Type | Description | Installation Command | Official Links / Docs |
| :--- | :--- | :--- | :--- | :--- |
| **ft** | CLI | High-performance file operations and workflow automation | `brew install --cask ft` | [GitHub Repo](https://github.com/huanguan1978/ft) |
| **chapose** | CLI | Lightweight, script-friendly terminal file encryption tool | `brew install --cask chapose` | [GitHub Repo](https://github.com/huanguan1978/chacrypt/tree/main/chapose) |
| **chabox** | GUI | Offline-first secure vault for local data protection | `brew install --cask chabox` | [GitHub Repo](https://github.com/huanguan1978/chacrypt/tree/main/chabox) |
| **fileshows** | GUI | Visual companion to `ft`, providing search and batch workflows | `brew install --cask fileshows` | [Official Docs](https://webpath.iche2.com/fssdoc/en/) |
| **gai** | GUI | Local-first generative AI workspace featuring on-demand connectivity and learning by doing | `brew install --cask gai` | [Official Docs](https://webpath.iche2.com/gaidoc/en/) |

### 3. Alternative Installation Options for CLI Tools

#### A. Build from Source (macOS & Linux)
If you prefer compiling from source, or are using Homebrew on Linux, you can install via Formulae:
* **ft**: `brew install ft`
* **chapose**: `brew install chapose`

#### B. MacPorts (macOS only)
* **ft**: `sudo port install ft` (View [MacPorts Page](https://ports.macports.org/port/ft/))
* **chapose**: `sudo port install chapose` (View [MacPorts Page](https://ports.macports.org/port/chapose/))

---

## 🪟 Windows Installation (Secondary)

All applications are published to the official **winget-pkgs** repository. If you are working on Windows, you can install them directly from your terminal:

* **ft**: `winget install gai.filetools`
* **chapose**: `winget install gai.chapose`
* **chabox**: `winget install gai.chabox`
* **fileshows**: `winget install gai.fileshows`
* **gai**: `winget install gai.gai`

---

## 🐧 Linux Installation (Supplemental)

For Linux environments, in addition to installing via Homebrew (`brew install <package>`), you can use the following methods:

### 1. CLI Tools - One-Line Curl Install Scripts
* **ft**: `curl -sSL https://raw.githubusercontent.com/huanguan1978/ft/main/install.sh | bash`
* **chapose**: `curl -sSL https://raw.githubusercontent.com/huanguan1978/chacrypt/main/chapose/install.sh | bash`

### 2. Desktop Apps (GUI) - Snap & Flatpak
* **chabox**: `snap install chabox`
* **fileshows**: `snap install fileshows` or `flatpak install com.iche2.fileshows`
* **gai**: `snap install gai-tools` or `flatpak install com.iche2.gai`

---

## 📦 Manual Installation & Custom Builds

If you need to compile from source manually, download legacy binaries, or explore advanced configurations, please visit each application's official **GitHub Repository** or **Documentation Page** (linked in the table above) for detailed build and setup instructions.

---

## 🗑️ Uninstallation

```shell
# Remove a single package
brew uninstall --cask <package>

# Untap the repository
brew untap huanguan1978/tap
```
