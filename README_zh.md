# Avatar Homebrew Tap

[English](README.md) | 简体中文

这是一个专为 **macOS** 用户创建的个人 Homebrew Tap 仓库，收录了我长期维护的工具应用。

坚持一条简单原则：**隐私优先**、无广告、**免强制注册**，上手即用。

> 💡 **多平台安装提示**
> 考虑到部分 macOS 用户在工作或生活中也会使用 **Windows** 或 **Linux** 系统，为了方便您在不同平台下使用这些工具，本说明在后半部分也提供了 Windows (Winget) 及 Linux (Snap/Flatpak/Curl) 平台的官方快捷安装途径。

---

## 🍎 macOS 安装指南（首选主通道）

通过 macOS 包管理器 Homebrew，您可以非常方便地添加本 Tap 仓库并安装应用：

### 1. 添加 Tap 仓库
```shell
brew tap huanguan1978/tap
```

### 2. 可用应用列表
添加 Tap 仓库后，即可通过以下命令安装对应应用：

| 应用名称 | 类型 | 应用功能简介 | 推荐安装命令 | 官方页面/文档 |
| :--- | :--- | :--- | :--- | :--- |
| **ft** | CLI | 高性能文件处理与自动化工作流 | `brew install --cask ft` | [GitHub 仓库](https://github.com/huanguan1978/ft) |
| **chapose** | CLI | 轻量且易集成的终端文件加密工具 | `brew install --cask chapose` | [GitHub 仓库](https://github.com/huanguan1978/chacrypt/tree/main/chapose) |
| **chabox** | GUI | 离线优先的安全文件资料库（安全工作台） | `brew install --cask chabox` | [GitHub 仓库](https://github.com/huanguan1978/chacrypt/tree/main/chabox) |
| **fileshows** | GUI | `ft` 的**可视化搭档**，提供文件检索与**批处理工作流** | `brew install --cask fileshows` | [官方文档](https://webpath.iche2.com/fssdoc/zh/) |
| **gai** | GUI | **本地优先**、**按需联网**与**边用边学**的生成式 AI 工作台 | `brew install --cask gai` | [官方文档](https://webpath.iche2.com/gaidoc/zh/) |

### 3. CLI 工具的可选安装方式

#### A. 源码编译安装（同时支持 macOS & Linux）
如果您倾向于通过源码编译，或在 Linux 下使用 Homebrew 安装，可以使用 Formula：
* **ft**: `brew install ft`
* **chapose**: `brew install chapose`

#### B. MacPorts 安装（仅支持 macOS）
* **ft**: `sudo port install ft` （访问 [MacPorts 页面](https://ports.macports.org/port/ft/)）
* **chapose**: `sudo port install chapose` （访问 [MacPorts 页面](https://ports.macports.org/port/chapose/)）

---

## 🪟 Windows 安装指南（辅）

本仓库应用均已收录于 **winget-pkgs** 官方仓库。在 Windows 平台下工作时，可以直接在终端运行以下命令：

* **ft**: `winget install gai.filetools`
* **chapose**: `winget install gai.chapose`
* **chabox**: `winget install gai.chabox`
* **fileshows**: `winget install gai.fileshows`
* **gai**: `winget install gai.gai`

---

## 🐧 Linux 安装指南（附加）

针对 Linux 系统，除了上述支持 Linux Homebrew 的 `brew install` 源码编译外，还提供了以下快捷安装方式：

### 1. 命令行工具 (CLI) - 一键 Curl 脚本
* **ft**: `curl -sSL https://raw.githubusercontent.com/huanguan1978/ft/main/install.sh | bash`
* **chapose**: `curl -sSL https://raw.githubusercontent.com/huanguan1978/chacrypt/main/chapose/install.sh | bash`

### 2. 图形界面应用 (GUI) - Snap & Flatpak
* **chabox**: `snap install chabox`
* **fileshows**: `snap install fileshows` 或 `flatpak install com.iche2.fileshows`
* **gai**: `snap install gai-tools` 或 `flatpak install com.iche2.gai`

---

## 📦 手动安装与自定义构建

如果您需要进行手动编译、获取旧版本二进制文件、或者了解更高级的自定义配置选项，请直接访问上文表格中各应用的 **GitHub 官方源码仓库** 或 **官方说明文档**，查阅其自带的编译及部署指南。

---

## 🗑️ 卸载

```shell
# 卸载单个应用
brew uninstall --cask <package>

# 取消 tap 仓库
brew untap huanguan1978/tap
```
