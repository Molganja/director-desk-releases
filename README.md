# 知音团队库 · 桌面版分发

本仓库**只存放安装包**（.dmg / .exe / latest*.yml），不包含任何源代码。

## 下载

到 [Releases](../../releases) 页面下载对应版本：

- **macOS**：`ZhiyinTeamBank-<版本>-mac-<架构>.dmg`（Apple 芯片选 arm64，Intel 选 x64）
- **Windows**：`ZhiyinTeamBank-<版本>-win-x64.exe`

## 首次打开

程序未做代码签名，第一次打开需要手动放行：

- **macOS**：在应用上**右键 → 打开**，然后在弹窗里再点一次「打开」。直接双击会被系统拦下。
- **Windows**：出现 SmartScreen 提示时，点「更多信息」→「仍要运行」。

## 更新

程序内置自动更新：启动时会检查本仓库的新版本，发现后提示一键升级。
升级只替换程序本身，**你的数据不会动**，并且升级前会自动备份一次数据库。

## 数据存在哪

- macOS：`~/Library/Application Support/ZhiyinTeamBank/`
- Windows：`%APPDATA%\ZhiyinTeamBank\`

换电脑时把这个文件夹整个拷过去即可。程序里「设置与备份」页可以直接打开它。
