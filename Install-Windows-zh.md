🌐 [🇬🇧 English](Install-Windows) · [🇳🇱 Nederlands](Install-Windows-nl) · [🇩🇪 Deutsch](Install-Windows-de) · [🇫🇷 Français](Install-Windows-fr) · [🇪🇸 Español](Install-Windows-es) · [🇩🇰 Dansk](Install-Windows-da) · [🇫🇮 Suomi](Install-Windows-fi) · [🇸🇪 Svenska](Install-Windows-sv) · [🇨🇿 Čeština](Install-Windows-cs) · [🇸🇰 Slovenčina](Install-Windows-sk) · [🇭🇺 Magyar](Install-Windows-hu) · [🇪🇪 Eesti](Install-Windows-et) · [🇱🇻 Latviešu](Install-Windows-lv) · [🇱🇹 Lietuvių](Install-Windows-lt) · [🇮🇹 Italiano](Install-Windows-it) · [🇵🇹 Português](Install-Windows-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Install-Windows-pl) · [🇭🇷 Hrvatski](Install-Windows-hr) · [🇸🇮 Slovenščina](Install-Windows-sl) · [🇳🇴 Norsk bokmål](Install-Windows-nb) · [🇲🇾 Bahasa Melayu](Install-Windows-ms) · [🇮🇳 தமிழ்](Install-Windows-ta)

# 在 Windows 上安装

Windows 10 或 11，64 位。这是最简单的安装方式——只有一个文件，它会把自己设置为始终运行的后台服务。

## 1. 下载

从 **[最新版本](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** 下载：

### ✅ `LymowToolkitSetup-vX.Y.Z.msi`

`.msi` 是 Windows 安装程序——也是唯一发布的安装程序。Windows Defender 不会拦截它。旧的 `.exe` 安装程序已不再发布；现有的 `.exe` 安装会自动迁移到 `.msi`（见下方的 **更新**）。

## 2. 安装

双击 `.msi` 并按提示操作。它需要管理员权限，因为它要安装一个 Windows 服务。

它实际会做这些事：

| 项目 | 位置 |
|---|---|
| 程序文件 | `C:\Program Files\Lymow Toolkit` |
| 你的数据（登录信息、地图、备份、设置） | `C:\ProgramData\Lymow` |
| 服务日志 | `C:\ProgramData\Lymow\logs\service.log` |
| Windows 服务 | **`LymowToolkit`**——开机时自动启动 |
| 防火墙 | 为 **TCP 8787-8789 和 8792-8799**（仪表盘：8787，或下一个空闲端口）和 **UDP + TCP 18788-18799**（供你网络中其他电脑上的浏览器使用的 WiFi 摄像头画面）添加入站规则，让你 Wi-Fi 下的手机和其他电脑都能访问它 *（v2.9）* |
| 快捷方式 | 桌面：**Lymow Toolkit**（打开仪表盘）。开始菜单：**Lymow Toolkit** 和 **Lymow Toolkit — Read Me**。启动文件夹：**Lymow Tray**，这样你登录 Windows 时托盘就会启动 |

它自带 Python、`go2rtc`（实时摄像头）和 `cloudflared`——你不需要另外安装任何东西。

## 3. 打开它

双击 **Lymow Toolkit** 快捷方式，或在浏览器中打开：

```
http://localhost:8787
```

然后按照 **[首次运行与登录](First-Run-and-Sign-In-zh)** 操作。

在同一 Wi-Fi 下的**手机或其他电脑**上，请改用这台电脑的局域网地址——在 PowerShell 中运行 `ipconfig`，使用 **IPv4 地址**，例如 `http://192.168.1.50:8787`。请参阅 **[远程访问与你的手机](Remote-Access-and-Phone-zh)**。

## 托盘图标

**Lymow Tray** 是一个小巧的系统托盘管理器——它在你登录 Windows 时启动，让你无需打开“服务”控制台就能启动、停止和重启服务，以及打开仪表盘。它只是一个控制面板：**无论托盘是否打开，Toolkit 都会一直运行**，因为实际工作是由 `LymowToolkit` 服务完成的。

## 保持运行

计划割草、安全守护和历史记录都在这台电脑上运行。服务会自动处理这一切——它开机启动，并在**没有打开任何窗口、也没有打开浏览器标签页**的情况下持续运行。只是不要在你安排了割草的时间关闭电脑，也不要让它进入睡眠。（处于睡眠状态的电脑不会触发计划任务。）

## 手动管理服务

如有需要，可在**管理员权限**的 PowerShell 中运行：

```powershell
Get-Service LymowToolkit          # is it running?
Restart-Service LymowToolkit
Stop-Service LymowToolkit
Start-Service LymowToolkit
```

日志位于 `C:\ProgramData\Lymow\logs\service.log`。

## 更新

下载更新的 `.msi` 并运行——直接覆盖安装即可，任何版本都可以覆盖任何其他版本。你在 `C:\ProgramData\Lymow` 中的登录信息、地图和设置都会保留。请参阅 **[更新](Updating-zh)**。

> **从旧的 `.exe` 版本升级？** 直接运行 `.msi` 即可（或按 **立即更新**，它会下载该安装程序）。它
> 会接管同一个 `LymowToolkit` 服务和安装文件夹，并移除旧的 `.exe` 在
> “添加或删除程序”中的条目；你的数据会保留。无需先卸载。

## 卸载

设置 → 应用 → **Lymow Toolkit** → 卸载。请参阅 **[卸载](Uninstalling-zh)**——其中包括如何删除你保存的数据，卸载程序会有意保留这些数据。

## 遇到问题？

- **页面打不开 / “无法访问此网站”** → 服务可能没有运行。检查 `Get-Service LymowToolkit`，并参阅 **[故障排除](Troubleshooting-zh)**。
- **在这台电脑上能用，但手机上不行** → 防火墙或 IP 地址错误。**[故障排除](Troubleshooting-zh)** 会逐一讲解这两种情况。
