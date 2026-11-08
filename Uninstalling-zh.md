🌐 [🇬🇧 English](Uninstalling) · [🇳🇱 Nederlands](Uninstalling-nl) · [🇩🇪 Deutsch](Uninstalling-de) · [🇫🇷 Français](Uninstalling-fr) · [🇪🇸 Español](Uninstalling-es) · [🇩🇰 Dansk](Uninstalling-da) · [🇫🇮 Suomi](Uninstalling-fi) · [🇸🇪 Svenska](Uninstalling-sv) · [🇨🇿 Čeština](Uninstalling-cs) · [🇸🇰 Slovenčina](Uninstalling-sk) · [🇭🇺 Magyar](Uninstalling-hu) · [🇪🇪 Eesti](Uninstalling-et) · [🇱🇻 Latviešu](Uninstalling-lv) · [🇱🇹 Lietuvių](Uninstalling-lt) · [🇮🇹 Italiano](Uninstalling-it) · [🇵🇹 Português](Uninstalling-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Uninstalling-pl) · [🇭🇷 Hrvatski](Uninstalling-hr) · [🇸🇮 Slovenščina](Uninstalling-sl) · [🇳🇴 Norsk bokmål](Uninstalling-nb) · [🇲🇾 Bahasa Melayu](Uninstalling-ms) · [🇮🇳 தமிழ்](Uninstalling-ta)

# 卸载

每个平台都把**删除程序**和**删除你的数据**（登录信息、地图备份、设置、历史记录）分开处理。删除程序时会有意保留你的数据，这样重新安装后可以从上次停下的地方继续。删除数据是一个需要刻意执行的单独步骤 — 而且**不可撤销**。

> **卸载 Toolkit 不会影响你的割草机。** 你的地图、区域以及割草机自身的
> 设置都保存在割草机上和你的 Lymow 账户中。你*在 Toolkit 中*创建的计划
> 将不再触发，因为它们是从你的电脑上运行的 — 但你在官方
> Lymow 应用中创建的任何计划都不受影响。

## Windows

1. 设置 → **应用** → **Lymow Toolkit** → **卸载**。

这会停止并删除 `LymowToolkit` 服务、程序文件、快捷方式以及防火墙规则。

2. 如果还要删除你的数据 — **不可撤销**：

```
C:\ProgramData\Lymow
```

删除该文件夹。卸载程序会有意保留它。

## macOS

从 **v1.44.0** 起，macOS 版会安装一个后台服务和一个桌面应用，因此卸载需要`sudo` — 并且必须在**真正的安装文件夹**中运行；如果安装程序在安装时把自己移到了 `/usr/local/lymow-toolkit`，那么安装文件夹就是它。

```bash
cd /usr/local/lymow-toolkit       # or wherever you installed it
sudo bash uninstall.sh            # stops + removes the service, Desktop app and app setup
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

然后删除安装文件夹本身。

跳过 `uninstall.sh` 会让后台服务留在原处：它被设置为自动重启，因此每次开机时都会从一个你已删除的文件夹里继续启动。

在**旧版本**（v1.44.0 之前）上没有服务 — 不加 `sudo` 运行 `bash uninstall.sh`就足够了，然后删除 `lymow-mac` 文件夹即可。

## Linux / Ubuntu / Raspberry Pi

```bash
sudo bash uninstall.sh            # stops + removes the service and the app
sudo bash uninstall.sh --purge    # ALSO deletes your login and map backups
```

如果想彻底清除，再删除 `lymow-ubuntu` 文件夹。

## Docker

停止并删除容器以及它构建的镜像：

```bash
docker compose down --rmi all
```

这不会影响你的 **`./data`** 文件夹。如果还要删除已保存的登录信息、地图和设置 — **不可撤销**，而且 `docker compose down` 有意*不*替你做这一步：

```bash
pwd && ls data          # confirm this is the data you mean to destroy
rm -rf ./data           # PowerShell: Remove-Item -Recurse -Force .\data
```

如果要完全清理干净，还要清除缓存的构建层：

```bash
docker builder prune
```

## Home Assistant

在 Lymow Toolkit 应用页面上，点击**卸载**。这会同时删除应用及其数据。

如果还要停止跟踪该仓库：**设置 → 应用 → 安装应用 → ⋮ → 仓库** → 删除 `https://github.com/AppGuy77/lymow-toolkit-downloads`。

*（Home Assistant 2026.2 把**加载项**改名为**应用**。在较旧的版本中，该菜单是**设置 → 加载项 → 加载项商店 → ⋮ → 仓库**。）*

## 先做备份

如果你有可能以后再回来使用，最值得保存的是你的**地图备份**。在 **[设置](Settings-Tab-zh)** → 地图中，删除任何内容之前，先用 **备份已连接的割草机** 为每张地图保存一个云端恢复点 — 它们保存在你的账户中，以后可以恢复，即使是恢复到新的安装上。请参阅 **[地图、区域与备份](Maps-Zones-and-Backups-zh)**。
