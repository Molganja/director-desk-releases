# 编导工作台 · 官方下载与更新

本仓库只存放编导工作台（DirectorDesk）的正式安装包和自动更新清单，不包含业务源码、数据库、账号 Cookie、API Key 或私有媒体。

## 当前状态

首个正式版本正在完成签名与跨平台验证，**目前尚未发布可下载的 Release**。请勿继续使用或转发旧的“知音团队库”安装包。

正式版开放后，请只从本仓库的 [Releases](../../releases) 页面下载：

- macOS（Apple 芯片）：`DirectorDesk-<版本>-mac-arm64.dmg`
- Windows 64 位：`DirectorDesk-<版本>-win-x64.exe`

## 后续更新

首次手动安装正式版后，客户端会检查本仓库的新版本。发现更新时，可在客户端内点击“立即更新”；程序会先备份本地数据库，再下载、安装并重启。更新只替换程序文件，不覆盖本地数据和本地 API 配置。

## 本地数据

- macOS：`~/Library/Application Support/DirectorDesk/`
- Windows：`%APPDATA%\DirectorDesk\`

每台电脑都在本机保存自己的数据和厂商 API 配置，并由本机直接调用厂商接口；这些内容不会进入本仓库或安装包。
