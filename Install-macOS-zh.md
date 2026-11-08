🌐 [🇬🇧 English](Install-macOS) · [🇳🇱 Nederlands](Install-macOS-nl) · [🇩🇪 Deutsch](Install-macOS-de) · [🇫🇷 Français](Install-macOS-fr) · [🇪🇸 Español](Install-macOS-es) · [🇩🇰 Dansk](Install-macOS-da) · [🇫🇮 Suomi](Install-macOS-fi) · [🇸🇪 Svenska](Install-macOS-sv) · [🇨🇿 Čeština](Install-macOS-cs) · [🇸🇰 Slovenčina](Install-macOS-sk) · [🇭🇺 Magyar](Install-macOS-hu) · [🇪🇪 Eesti](Install-macOS-et) · [🇱🇻 Latviešu](Install-macOS-lv) · [🇱🇹 Lietuvių](Install-macOS-lt) · [🇮🇹 Italiano](Install-macOS-it) · [🇵🇹 Português](Install-macOS-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Install-macOS-pl) · [🇭🇷 Hrvatski](Install-macOS-hr) · [🇸🇮 Slovenščina](Install-macOS-sl) · [🇳🇴 Norsk bokmål](Install-macOS-nb) · [🇲🇾 Bahasa Melayu](Install-macOS-ms) · [🇮🇳 தமிழ்](Install-macOS-ta)

# 在 macOS 上安装

适用于 **Apple Silicon**（M 系列 / A 系列）和 **Intel** Mac。

## 1. 下载并解压

从 **[最新版本](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** 下载 **`lymow-mac-vX.Y.Z.tar.gz`** 并解压（双击，或用 `tar xzf` 解压）。你会得到一个 `lymow-mac` 文件夹。

## 2. 安装

打开 **终端**，用 `cd` 进入该文件夹，然后运行：

```bash
sudo bash install.sh
```

### 为什么需要 `sudo`

谁都不应该无缘无故交出管理员权限，所以这里给出确切的理由。

macOS 有一项名为 **本地网络访问** 的隐私功能，除非你批准，否则它会阻止应用与你自己网络上的其他设备通信。你的割草机实时摄像头恰恰就是这种情况：从这台 Mac 到你 Wi-Fi 上的割草机的直接连接。

macOS 只会针对某些类型的连接 *询问* 是否批准，而摄像头并不属于其中。如果作为普通后台应用安装，Toolkit 与割草机的连接会在离开 Mac 之前就被系统拒绝 — 报告为 **“No route to host”** — 而系统设置中也没有可以打开的开关。于是在一个完全正常的网络上，摄像头会永远失败。

用 `sudo` 安装的后台服务不受这一限制。这就是全部原因。

`sudo` **只** 用于安装 Toolkit 及其后台服务（位于 `/Library/LaunchDaemons`）和桌面应用。从终端手动启动 Toolkit 也需要 `sudo` *（v2.10.4）*。不会向任何地方发送任何内容，不会在系统范围内安装其他软件，并且 `sudo bash uninstall.sh` 会移除所有这些。

### 它可能会移动自己，这是有意为之

如果你把它解压在 **下载**、**桌面** 或 **文稿** 中 — 或者自 v2.10.4 起，你个人文件夹中的任何其他位置 — 安装程序会把自己复制到 `/usr/local/lymow-toolkit` 并从那里继续；你的登录信息、设置和地图都会随之迁移。macOS 会阻止后台服务读取这些文件夹 — 即使以 root 身份也是如此 — 因此安装在其中的 Toolkit 永远无法启动。它在移动时会告诉你。此后真正的安装位于那里，你解压的那份副本可以删除。

安装程序还会下载小型摄像头辅助程序 **go2rtc**（实时 Wi-Fi 摄像头需要它）；如果你的 Mac 没有受支持的 **Python**，也会下载一个。不会在系统范围内安装其他任何东西。

## 3. 打开它

Toolkit **已经在运行** — 它会在开机时启动，停止后会自行重启，与 Windows 和 Linux 版本相同。

双击桌面上的 **Lymow Toolkit**。它会打开 **http://127.0.0.1:8787**；如果服务已停止，会先启动服务。然后按照 **[首次运行与登录](First-Run-and-Sign-In-zh)** 操作。

在同一 Wi-Fi 上的 **iPhone/iPad** 中，使用 `install.sh` 打印出的 `http://<your-Mac's-IP>:8787` 链接，然后使用应用内的二维码 → **添加到主屏幕**，把它保留为一个应用按钮。（在 Apple 菜单 → 系统设置 → Wi-Fi → 详细信息 中查找 IP。）如果 macOS 询问是否允许传入连接，请点击 **允许**。

## 停止它

使用 Toolkit 中位于“退出登录”旁边的 **关闭程序** 按钮。它会先询问，因为 Toolkit 关闭期间没有任何东西在监视割草机 — 没有提醒、没有自动继续、没有安全自动暂停。

从桌面上的 **Lymow Toolkit** 应用再次启动它。重启 Mac 也会再次启动它；关机并不会禁用它。

## 通过 Google 或 Apple 登录

电子邮件和密码登录直接就能用。**通过 Google 登录** 和 **通过 Apple 登录** 需要一个浏览器来接收登录回复，而 `install.sh` 会为你设置好：

- 它会构建一个小型辅助应用 — **“Lymow Sign-In.app”**，在安装期间直接在你的 Mac 上创建 — 用来接收响应。第一次时，你的浏览器会请求允许打开 **“Lymow Sign-In”**：请允许，并勾选 **始终允许**，这样它就不会再问。`install.sh` 会打印 `[2b] macOS — Google/Apple sign-in handler registered`。
- **从你的手机或另一台电脑** 打开仪表盘也可以：Toolkit 会发现你不在这台 Mac 本机上，转而直接在仪表盘内显示登录浏览器。

更多详情：**[首次运行与登录](First-Run-and-Sign-In-zh)**。

## 可选：可点击的应用图标

```bash
bash packaging/build_macos.sh      # produces dist/LymowToolkit.dmg
```

打开 `.dmg`，把应用拖到“应用程序”中。

## 让它保持运行

从 **v1.44.0** 起，macOS 版作为后台服务运行，与 Windows 和 Linux 相同。它在开机时启动，停止后会自行重启，并且不需要打开终端窗口。这一点很重要，因为 **计划割草和安全守护只在 Toolkit 运行时才起作用**。

在 v1.44.0 之前，它只在终端窗口保持打开时运行，重启后也不会再回来，因此监控会在没有任何警告的情况下停止。如果你使用的是旧版本，更新即可解决这个问题。

Mac 必须保持唤醒才能持续监视。如果你的 Mac 会休眠，可以考虑改为在一台常开的机器上运行：Raspberry Pi、NAS 或 Home Assistant。请参阅 **[使用 Docker 安装](Install-Docker-zh)** 和 **[安装 HA 应用（加载项）](Install-Home-Assistant-zh)**。

请注意，Toolkit 不再需要与割草机在同一网络上 — 除了免费的 Wi-Fi 摄像头路径外，一切都通过云端运行。关于这对摄像头流量使用意味着什么，请参阅 **[遥控标签页](Remote-Tab-zh)**。

## 系统要求

只需要 macOS 和互联网连接。Toolkit 需要 **Python 3.10 或更新版本** 以及摄像头辅助程序 **go2rtc**；如果你已经有它们，`install.sh` 会找到它们，如果没有就会下载 — 不会在系统范围内安装任何东西，也永远不会要求你自己去获取任何东西。

（Apple 自带的是 Python 3.9，版本太旧。安装程序会发现这一点，并把受支持的版本下载到它自己的文件夹中，而不会改动你的系统。）

外出链接需要一个小型辅助程序，它以同样的方式下载 — 在后台进行，其执行情况会写入 `vendor/cloudflared/install.log`。如果该下载没有完成，Toolkit 会在下次启动时自行安装它（v1.46.3 及更新版本），因此你永远不必为了外出访问而重新安装。请参阅 **[远程访问与你的手机](Remote-Access-and-Phone-zh)**。

更喜欢容器？请改用 **[Docker](Install-Docker-zh)** 下载。

## 更新

从 v1.44.0 起，Toolkit 会在新版本发布时告诉你，并且可以替你安装 — 在 **更新** 标签页中，或点页眉中的 ⚠️。如果要手动更新，请下载更新的 `lymow-mac` 版本，然后再次运行 `sudo bash install.sh`；它会沿用你的登录信息和备份。请参阅 **[更新](Updating-zh)**。

## 卸载

```bash
sudo bash uninstall.sh         # add --purge to also delete your login and map backups
```

请从真正的安装文件夹中运行 — 如果安装程序把自己移到了 `/usr/local/lymow-toolkit`，就是那里。它会移除后台服务和桌面应用以及所有文件。

请参阅 **[卸载](Uninstalling-zh)**。
