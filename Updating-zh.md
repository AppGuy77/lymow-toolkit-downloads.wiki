🌐 [🇬🇧 English](Updating) · [🇳🇱 Nederlands](Updating-nl) · [🇩🇪 Deutsch](Updating-de) · [🇫🇷 Français](Updating-fr) · [🇪🇸 Español](Updating-es) · [🇩🇰 Dansk](Updating-da) · [🇫🇮 Suomi](Updating-fi) · [🇸🇪 Svenska](Updating-sv) · [🇨🇿 Čeština](Updating-cs) · [🇸🇰 Slovenčina](Updating-sk) · [🇭🇺 Magyar](Updating-hu) · [🇪🇪 Eesti](Updating-et) · [🇱🇻 Latviešu](Updating-lv) · [🇱🇹 Lietuvių](Updating-lt) · [🇮🇹 Italiano](Updating-it) · [🇵🇹 Português](Updating-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Updating-pl) · [🇭🇷 Hrvatski](Updating-hr) · [🇸🇮 Slovenščina](Updating-sl) · [🇳🇴 Norsk bokmål](Updating-nb) · [🇲🇾 Bahasa Melayu](Updating-ms) · [🇮🇳 தமிழ்](Updating-ta)

# 更新

从 **v1.44.0** 起，Toolkit 会在新版本发布时通知你，并且在 Windows、macOS 和 Linux 上可以为你安装。Docker 和 Home Assistant 会显示通知，并按以往的方式更新。

**你的数据始终会保留。** 登录信息、地图备份、设置、历史记录、热力图和已割区域填色，在每个平台上的每次更新后都会保留。你永远不必重新登录或重建计划。

各版本的更改请参阅 **[版本历史](Release-History)**。

## 从 v2 Beta 迁移过来

v2.7.0 是 beta 渠道上的最后一个版本，该渠道在其发布两周后关闭。已安装 v2.7.0 更新的 Windows、Linux 或 macOS 安装此后会自动跟随正式版本 — 无需任何操作。Home Assistant 加载项和 Docker 无法自行切换：页眉下方会一直显示一行“迁移到官方仓库”，直到该安装从官方仓库或镜像运行为止。这两个步骤请参阅 [Beta](Beta-zh)。无论哪种情况，你的数据都会保留。

## 更新通知

有新版本可用时，页眉中 **☕ 捐赠** 之后会出现一个闪烁的 **⚠️**。点击它查看更改内容，然后点击 **立即更新**（Windows、macOS、Linux）。

即使割草机离线或没有连接割草机，它也会显示 *(v2.8.4)*：除了你在更新标签页上选择的计划之外，Toolkit 还会在页面打开时、重新连接时以及你回到页面时（最多每小时一次）进行检查。看到通知并不会安装任何东西 — 由你来选择，或者在你开启了自动更新时由自动更新来完成。

你会看到它停止、安装然后恢复 — 完成后页面会自动重新加载。大约需要一分钟。

**割草机工作时它永远不会更新。** 只要账户中**任何**一台割草机正在割草、已暂停、正在回充或正在返回，更新就会一直等到它们全部停靠在充电站或处于空闲为止 — 自 v2.8.1 起针对每一台割草机，而不仅是屏幕上的那一台。本会在割草期间运行的自动更新会被推迟，而不是跳过。在 Linux 和 macOS 上，更新会先安装新版本所需的软件包，再替换任何文件（v2.8.1）；如果这一步失败，它会停下并说明原因，旧版本继续运行。

## 更新标签页

从 **v2.7.1** 起，更新是**一个独立的标签页**，位于总览、遥控和设置旁边，而不再是设置中的一个部分 — 因此很容易找到。下面的所有内容都在该标签页上。

| 设置 | 作用 |
|---|---|
| **检查更新**（下拉菜单） | 多久检查一次：每 4 或 12 小时、每天、每周、每月 — 或从不 |
| **检查更新**（按钮） | 立即检查，而不是等待下一次计划检查 |
| **自动安装更新** | 在你选择的时间安装。**v2.8.1 会为每个安装开启一次**，并附带通知 — 在这里关闭后它会一直保持关闭 |
| **安装时间** | 自动安装在一天中的时间 — 选一个割草机通常停靠在充电站的时间 |
| **回滚版本** | 回到较早的版本 |

**“安装时间”使用你的 [Toolkit 时区](Settings-Tab-zh)，而不是运行它的机器的时钟。** 在 v1.45.0 之前，它使用的是主机的时钟，所以在设为 UTC 的 NAS 或服务器上，“3:00 AM”的意思完全不同。请先设置时区。

只会提供真正的正式版本。测试版本（`-inc` 版本）永远不会被推送。

## 回滚

**更新 → 回滚版本** 会安装较早的版本。

**只能回滚到 v1.44.0 及更新的版本。** 更早的版本中没有更新程序，所以回到其中一个版本后，除了手动重新下载之外，你将无法再次更新。选择器不会提供这些版本。

在你有可以回退的版本之前，列表是空的 — 这在全新安装上是正常的，页面会说明这一点，而不是隐藏该选项。

回退比升级风险更大：新版本能读取旧的设置，但旧版本从未见过任何更新的内容。只有在新版本确实给你造成了问题时才回退。

## Windows

使用 **立即更新**，或下载更新的 **`.msi`** 并运行它。它会直接覆盖安装 — 任何版本都可以覆盖任何其他版本 — 并自行清理。服务会自动重新启动，托盘图标也会回来。

从旧的 **`.exe`** 安装迁移过来？使用 **立即更新** 或运行 `.msi` 即可——它会接管同一个服务和安装文件夹，并从“添加或删除程序”中移除旧的 `.exe` 条目。无需先卸载。

**磁盘空间。** 在 v1.46.1 及之前，每台更新过的机器都会保留它上次使用的安装程序 — 连同安装日志约 **143 MB** — 而且从来没有任何东西删除它。从 v1.46.2 起，更新完成后两者都会被删除，你机器上已经遗留的文件也会在下次启动时清理掉。失败的更新会保留其安装程序和日志一周，以便仍能诊断失败原因。**添加或删除程序** 中显示的大小现在也正确了；以前报告的大小远高于实际安装的大小。

## macOS

使用 **立即更新**。如果想手动更新，请下载更新的 `lymow-mac` 版本并运行：

```bash
sudo bash install.sh
```

自 v1.44.0 起需要 `sudo` — 原因请参阅 **[在 macOS 上安装](Install-macOS-zh)**。

## Linux / Ubuntu / Raspberry Pi

使用 **立即更新**，或下载更新的 `lymow-ubuntu` 版本，解压后重新运行：

```bash
sudo bash install.sh
```

它是幂等的 — 会沿用你的登录信息和备份，更新应用并重启服务。

## Docker

Toolkit 会显示通知，但容器无法替换自身 — 那需要访问 Docker socket，而这在主机上等同于 root 权限。**如需自动更新**，更新标签页提供了 **开启自动更新**，附带编号步骤和复制按钮 *(v2.8.1)*：一个用于仍在维护的 Watchtower 分支（`nickfedor/watchtower`）的 compose 配置块，它只在你所在时区的凌晨 3:00 更新 `lymow-toolkit` 容器。否则请按常规方式更新：

```bash
docker compose pull
docker compose up -d
docker image prune -f
```

`docker image prune -f` 会删除不再被任何东西使用的旧版本镜像 — 否则很多 Docker 环境会保留每一个旧版本。容器自身的日志由 compose 文件限制在 3 × 10 MB *(v2.8.3)*。

### 从早于 v1.44.0 的版本更新 — 只需做一次

较旧的安装会**在你自己的机器上构建镜像**，而不是拉取预构建的镜像，所以 `docker compose pull` 对它们不起作用，每次更新都要从头重建。

请用新的 `lymow-docker` 下载包中的文件替换你的 `docker-compose.yml`，或者自己修改 build 这一行：

```yaml
services:
  lymow:
    image: ghcr.io/appguy77/lymow-toolkit:latest    # was:  build: .
```

然后运行 `docker compose pull && docker compose up -d`。从此以后，更新就只是一次下载。你的 `./data` — 登录信息、设置、地图备份 — 不受影响。

**如需自动更新**，请在它旁边运行 [Watchtower](https://hub.docker.com/r/nickfedor/watchtower)（更新标签页所使用的、仍在维护的分支版本）：

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  nickfedor/watchtower --cleanup lymow-toolkit
```

你的 `./data` 文件夹完全不受这些操作影响。

## Home Assistant

有新版本发布时，Home Assistant 会在加载项页面上显示 **更新** 按钮。点击它 — 整个过程就是这样。

**如需自动更新**，请在同一个加载项页面上开启 **自动更新**。旁边的 **看门狗** 会在加载项停止时将其重启 — 对于一台正在被监控的割草机，值得开启。**v2.8.1 会为加载项把两者各开启一次**（Home Assistant 会确认），Toolkit 的更新标签页会显示这两个开关。

加载项的更新由 Supervisor 负责，它本来就知道如何安全地完成更新，所以 Toolkit 不会尝试自己来做。

## 我怎么知道自己用的是哪个版本？

版本号显示在仪表盘的页眉中。如果它显示为 **0.0.0**，说明安装出了问题 — 请在[错误报告](Reporting-Bugs-and-Security-zh)中说明。

## 我应该更新吗？

一般来说，应该 — 大多数版本修复的都是大家在实际使用中遇到的问题，而且[更新日志](Release-History)用通俗易懂的语言编写，你可以看出某个修复是否与你有关。只有最新版本才会受理错误报告并获得安全修复。
