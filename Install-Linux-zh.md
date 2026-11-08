🌐 [🇬🇧 English](Install-Linux) · [🇳🇱 Nederlands](Install-Linux-nl) · [🇩🇪 Deutsch](Install-Linux-de) · [🇫🇷 Français](Install-Linux-fr) · [🇪🇸 Español](Install-Linux-es) · [🇩🇰 Dansk](Install-Linux-da) · [🇫🇮 Suomi](Install-Linux-fi) · [🇸🇪 Svenska](Install-Linux-sv) · [🇨🇿 Čeština](Install-Linux-cs) · [🇸🇰 Slovenčina](Install-Linux-sk) · [🇭🇺 Magyar](Install-Linux-hu) · [🇪🇪 Eesti](Install-Linux-et) · [🇱🇻 Latviešu](Install-Linux-lv) · [🇱🇹 Lietuvių](Install-Linux-lt) · [🇮🇹 Italiano](Install-Linux-it) · [🇵🇹 Português](Install-Linux-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Install-Linux-pl) · [🇭🇷 Hrvatski](Install-Linux-hr) · [🇸🇮 Slovenščina](Install-Linux-sl) · [🇳🇴 Norsk bokmål](Install-Linux-nb) · [🇲🇾 Bahasa Melayu](Install-Linux-ms) · [🇮🇳 தமிழ்](Install-Linux-ta)

# 在 Linux / Ubuntu / Raspberry Pi 上安装

在 Ubuntu、Debian、Raspberry Pi OS 等系统上作为 **24/7 后台服务**安装。适用于 Intel/AMD 和 ARM 机器。这是最适合计划任务的部署方式，因为这类机器通常一直开着。

更喜欢容器？请改用 **[Docker](Install-Docker-zh)**——同一个应用程序。

## 1. 下载并解压

从 **[最新版本](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** 获取：

```bash
tar xzf lymow-ubuntu-vX.Y.Z.tar.gz
cd lymow-ubuntu
```

## 2. 安装

```bash
sudo bash install.sh
```

安装就这么简单。它会建立本地 Python 环境，安装小巧的摄像头辅助程序 **go2rtc**（实时 Wi-Fi 摄像头需要它），安装后台服务，打开防火墙，可选地获取远程访问辅助程序，最后打印出你的**本地链接和二维码**。

每一步都会报告实际发生了什么——如果某样东西无法安装，它会如实说明，并显示真实的错误，而不是笼统的提示。打印出来的链接在显示之前都经过检查。

远程访问辅助程序在后台下载，因此永远不会拖慢安装，它所做的一切都会写入 `vendor/cloudflared/install.log`。如果下载没有完成，Toolkit 会在下次启动时自行安装该辅助程序（v1.46.3 及更新版本）——你不需要重新安装。

重复运行是安全的——它是幂等的，而重新运行正是更新的方式。

## 3. 打开它

- 在本机上：**http://127.0.0.1:8787**
- 在同一 Wi-Fi 下的手机或其他设备上：使用 `install.sh` 打印出的 `http://<this-ip>:8787` 链接。

在手机上，使用**添加到主屏幕**把它保存为一个应用按钮。然后按照 **[首次运行与登录](First-Run-and-Sign-In-zh)** 操作。

## 通过 Google 登录——桌面*和*无界面服务器

电子邮件/密码登录在任何地方都一样，无需额外步骤。而**通过 Google 登录**需要一个真正的浏览器来接收 Google 的回复，`install.sh` 会根据你的情况进行设置：

- **Ubuntu 桌面版**（这台机器有图形桌面）：它会注册一个登录处理程序，因此 Google 登录会自动完成——点击、选择你的账户，完成。你会看到 `[2b] Desktop detected — Google sign-in handler registered`。从你的**手机或其他电脑**打开仪表盘也可以：Toolkit 会发现查看者不在这台机器上，并直接在仪表盘里显示登录浏览器。
- **无界面服务器**（Ubuntu Server、没有桌面的 Pi）：本地没有浏览器来接收回复，因此 `install.sh` 会安装一个小型的本机浏览器（Chromium），“通过 Google 登录”会**直接在仪表盘里**打开——你在那里登录，它会自动完成，无需复制或粘贴任何内容。你会看到 `[2b] Headless server — Google sign-in opens an on-box browser…`。如果无法安装 Chromium，它会退回到粘贴返回地址的方式——而在服务器上，**使用电子邮件/密码登录可以完全避免这些**。

## 服务

安装程序会创建一个 systemd 服务，它在开机时启动，并在出错时自动重启：

```bash
sudo systemctl status lymow
sudo systemctl restart lymow
sudo systemctl stop lymow
sudo journalctl -u lymow -f      # live logs
```

**让它保持运行**。计划割草、安全守护和历史记录都从这台机器上触发——浏览器标签页不需要打开，但服务必须在运行。

## 选项

| 变量 | 作用 |
|---|---|
| `LYMOW_PORT=8791` | 更改它监听的端口——防火墙规则、打印出的链接和服务都会随之更改 |
| `LYMOW_NO_REMOTE=1` | 安装时跳过下载远程访问辅助程序 |

例如：`sudo LYMOW_NO_REMOTE=1 bash install.sh`

## 更新

从 **v1.44.0** 起，Toolkit 会在新版本发布时提醒你，并可以替你安装——在 **更新** 标签页中，或点击页头的 ⚠️。如果想手动更新，请下载新版本，解压到旧文件夹上面或旁边，然后再次运行 `sudo bash install.sh`。它会沿用你的登录信息和备份。请参阅 **[更新](Updating-zh)**。

## 停止它

使用 Toolkit 中“退出登录”旁边的**关闭程序**按钮。它会先询问你，因为 Toolkit 关闭期间，没有任何东西在看护割草机。

在无界面服务器上，请记住你需要终端或 SSH 访问权限才能再次启动它：

```bash
sudo systemctl start lymow
```

重启机器也会再次启动它——关闭程序并不会禁用该服务。

## 卸载

```bash
sudo bash uninstall.sh              # add --purge to also delete login + map backups
```

请参阅 **[卸载](Uninstalling-zh)**。

## 遇到问题？

- **在 `localhost` 上能访问，但其他设备被拒绝** → 防火墙。检查 `sudo ufw status verbose`；如果 8787 没有被允许：
  ```bash
  sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload
  ```
  （*v2.9*：仪表盘使用 8787 端口，如果 8787 已被占用，则使用下一个空闲端口——8790 和 8791 留给 Lymow Remote；18788-18799（UDP + TCP）用于把 WiFi 摄像头画面传送到你网络中其他电脑上的浏览器。安装程序会为你打开这些端口。）
- **完全无法访问** → 检查 `sudo systemctl status lymow` 和 `sudo journalctl -u lymow -n 50`。

更多内容请见 **[故障排除](Troubleshooting-zh)**。
