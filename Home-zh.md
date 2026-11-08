🌐 [🇬🇧 English](Home) · [🇳🇱 Nederlands](Home-nl) · [🇩🇪 Deutsch](Home-de) · [🇫🇷 Français](Home-fr) · [🇪🇸 Español](Home-es) · [🇩🇰 Dansk](Home-da) · [🇫🇮 Suomi](Home-fi) · [🇸🇪 Svenska](Home-sv) · [🇨🇿 Čeština](Home-cs) · [🇸🇰 Slovenčina](Home-sk) · [🇭🇺 Magyar](Home-hu) · [🇪🇪 Eesti](Home-et) · [🇱🇻 Latviešu](Home-lv) · [🇱🇹 Lietuvių](Home-lt) · [🇮🇹 Italiano](Home-it) · [🇵🇹 Português](Home-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Home-pl) · [🇭🇷 Hrvatski](Home-hr) · [🇸🇮 Slovenščina](Home-sl) · [🇳🇴 Norsk bokmål](Home-nb) · [🇲🇾 Bahasa Melayu](Home-ms) · [🇮🇳 தமிழ்](Home-ta)

# Lymow Toolkit 维基

一款免费的 **Lymow One** 割草机器人配套仪表盘。它运行在你自己的电脑上，使用**你自己的 Lymow 账户**登录，控制你真实的割草机——此外还能做很多官方应用做不到的事：真正的计划任务、割草历史日程、按区域显示的新鲜度地图、RTK 与无线链路热力图，以及能自行暂停并恢复割草机的安全守护。

> **独立社区项目——与 Lymow 无关联，未获得 Lymow 认可或支持。**
> 使用“Lymow”和“Lymow One”这两个名称，仅用于说明本软件适用的对象。

**[⬇️ 下载最新版本](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)**

---

## ⚠️ 开始之前

本软件控制的是一台**带有旋转刀片的真实机器**，并且**不提供任何担保**。请阅读 **[安全与免责声明](Safety-and-Disclaimer-zh)**——内容很短。

---

## 5 分钟内运行起来

1. **安装**——在下方选择你的平台。
2. 在浏览器中**打开仪表盘**，通常是 `http://localhost:8787`（或在手机上打开 `http://<that-computer's-IP>:8787`）。
3. **设置仪表盘密码**，然后**用你的 Lymow 账户登录**——与你在官方 Lymow 应用中使用的电子邮件和密码（或 Google 账户）相同。
4. **让它保持运行**。计划任务、安全守护和历史记录都*在你的电脑上*运行。浏览器标签页**不需要**保持打开——但程序必须在运行。每个安装程序都可以把它设置为始终运行的后台服务。

完整步骤：**[首次运行与登录](First-Run-and-Sign-In-zh)**

---

## 安装指南

| 平台 | 指南 | 下载内容 |
|---|---|---|
| 🪟 **Windows 10/11** | **[在 Windows 上安装](Install-Windows-zh)** | `LymowToolkitSetup-vX.Y.Z.msi` |
| 🍏 **macOS**（Intel 或 Apple Silicon） | **[在 macOS 上安装](Install-macOS-zh)** | `lymow-mac-vX.Y.Z.tar.gz` |
| 🐧 **Linux / Ubuntu / Raspberry Pi** | **[在 Linux 上安装](Install-Linux-zh)** | `lymow-ubuntu-vX.Y.Z.tar.gz` |
| 🐳 **Docker**（任何系统、NAS、Pi） | **[使用 Docker 安装](Install-Docker-zh)** | `lymow-docker-vX.Y.Z.tar.gz` |
| 🏠 **Home Assistant** | **[安装 Home Assistant 应用（加载项）](Install-Home-Assistant-zh)** | 应用商店仓库 |
| 🌐 **在线**（没有一直开机的电脑） | **[在线运行 Toolkit（Northflank）](Install-Northflank-zh)** | Northflank 模板 |

另见：**[更新](Updating-zh)** · **[卸载](Uninstalling-zh)**

---

## 车队模式（v2）

把两台或更多割草机作为一个整体来运行：**[车队模式](Fleet-Mode-zh)**——位置、车队地图、车队控制、每台割草机的标签页、车队日程、摄像头网格和广播设置。

## 使用方法——六个标签页

仪表盘有六个标签页，每个在这里都有自己的页面：

| 标签页 | 内容 |
|---|---|
| 📊 **[总览](Overview-Tab-zh)** | 实时状态、地图、叠加层，以及割草 / 暂停 / 回充控制 |
| 📷 **[遥控](Remote-Tab-zh)** | 实时摄像头、亲自驾驶、刀片旋转、灯光、WiFi / 4G 摄像头连接、编辑地图 |
| 🗓️ **[日程与计划](Calendar-and-Scheduling-zh)** | 割草历史日程、新鲜度和计划任务 |
| 📜 **[高级数据](Advanced-Data-Tab-zh)** | 事件日志、诊断、RTK 日志、导出 |
| ⚙️ **[设置](Settings-Tab-zh)** | 安全守护、地图备份、账户、夜灯、**时区**、单位、远程访问 |
| ⬆️ **[更新](Updating-zh)** | 检查更新、自动更新、回滚 |

## 深入了解

- **[割草设置详解](Cutting-Settings-Explained-zh)**——高度、速度、图案、割草顺序、间距，以及决定某项设置是按区域还是全局生效的那条规则。
- **[地图、区域与备份](Maps-Zones-and-Backups-zh)**——重命名区域、跨两张地图割草、备份与恢复、把地图复制到第二台割草机。
- **[RTK 与链路热力图](RTK-and-Link-Heat-Maps-zh)**——找出信号盲区、选择 RTK 基站的位置，并自动捕捉随机掉线。
- **[安全守护与自动恢复](Safety-Guards-and-Auto-Recovery-zh)**——什么会让割草机暂停、什么会替你清除故障，以及它刻意不会做的事。
- **[远程访问与你的手机](Remote-Access-and-Phone-zh)**——永久链接、二维码，以及如何像应用一样把它添加到主屏幕。

## 📖 内置术语表

应用中的每个术语都在**应用内部**有定义——点击版本号旁边的 **📖**。术语表按标签页分组、可搜索，写出每个缩写的全称，解释每项设置各个选项的作用，并涵盖割草机全部 152 个错误和警告代码。它会在你当前正在查看的标签页上打开。

## 出现问题时

- **[推送通知](Push-Notifications-zh)**——锁屏通知，无需应用、无需 Home Assistant，直接通过手机自带的浏览器
- **[故障排除](Troubleshooting-zh)**——从这里开始。
- **[常见问题](FAQ-zh)**——最常被问到的问题。
- **[报告错误与安全问题](Reporting-Bugs-and-Security-zh)**——如何报告，以及哪些内容绝不能公开粘贴。
- **[版本历史](Release-History)**——有哪些变化，最新的在前。

---

## ☕ 捐助

如果 Toolkit 对你有用，你可以在 **<https://ko-fi.com/lymow_toolkit>** 支持它的开发。

它是免费的，并且永远免费——捐助令人感激，但绝不是必须的。

## 社区

👉 **Facebook 群组：** https://www.facebook.com/share/g/1Jc7YfPStf/

问题、功能建议，以及“你也遇到过吗？”这类话题都适合发在那里。错误报告最好提交为 [issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)。

## 致谢

**[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)**——Lymow One 的 Home Assistant 集成，它帮助本项目起步。衷心感谢该项目及其作者。
