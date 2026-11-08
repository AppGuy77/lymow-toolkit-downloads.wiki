🌐 [🇬🇧 English](Install-Docker) · [🇳🇱 Nederlands](Install-Docker-nl) · [🇩🇪 Deutsch](Install-Docker-de) · [🇫🇷 Français](Install-Docker-fr) · [🇪🇸 Español](Install-Docker-es) · [🇩🇰 Dansk](Install-Docker-da) · [🇫🇮 Suomi](Install-Docker-fi) · [🇸🇪 Svenska](Install-Docker-sv) · [🇨🇿 Čeština](Install-Docker-cs) · [🇸🇰 Slovenčina](Install-Docker-sk) · [🇭🇺 Magyar](Install-Docker-hu) · [🇪🇪 Eesti](Install-Docker-et) · [🇱🇻 Latviešu](Install-Docker-lv) · [🇱🇹 Lietuvių](Install-Docker-lt) · [🇮🇹 Italiano](Install-Docker-it) · [🇵🇹 Português](Install-Docker-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Install-Docker-pl) · [🇭🇷 Hrvatski](Install-Docker-hr) · [🇸🇮 Slovenščina](Install-Docker-sl) · [🇳🇴 Norsk bokmål](Install-Docker-nb) · [🇲🇾 Bahasa Melayu](Install-Docker-ms) · [🇮🇳 தமிழ்](Install-Docker-ta)

# 使用 Docker 安装

在 Linux、NAS（Synology/QNAP）、Raspberry Pi、macOS 或 Windows 上以容器方式运行 Toolkit。镜像会**为你的 CPU 原生构建**——Intel/AMD（amd64）、ARM / Raspberry Pi / NVIDIA Jetson（arm64、armv7）以及 Apple Silicon。

在用 Home Assistant OS？请改用 **[Home Assistant 加载项](Install-Home-Assistant-zh)**。

没有一直开机的电脑？**[在线运行 Toolkit（Northflank）](Install-Northflank-zh)**——免费，并提供现成的模板。

## 唯一必须做对的事：选哪个 compose 文件

共有**两个** compose 文件，选错文件是最常见的 Docker 问题。

| 你的系统 | 命令 |
|---|---|
| **Linux、NAS、Raspberry Pi、Home Assistant** | `docker compose up -d` |
| **macOS / Windows**（Docker Desktop） | `docker compose -f docker-compose.desktop.yml up -d` |

**原因**：默认的 `docker-compose.yml` 使用 `network_mode: host`，这在 Linux/NAS/Pi 上是可靠的设置——在这些系统上，Docker 的桥接网络常常不会把发布的端口转发到局域网的其他设备，于是出现典型的“在 `localhost` 上能用，从手机访问被拒绝”症状。在 Docker Desktop（Mac/Windows）上，host 模式只能在本机访问，因此这些系统使用 `docker-compose.desktop.yml`，它会把仪表盘发布在 8787-8789 中第一个空闲的端口上，并把供你网络中其他电脑使用的 WiFi 摄像头画面发布在 18788-18799（UDP + TCP）上 *（v2.9）*。

小技巧：避免每次都输入 `-f`：
```bash
export COMPOSE_FILE=docker-compose.desktop.yml         # macOS/Linux shell
$env:COMPOSE_FILE="docker-compose.desktop.yml"         # Windows PowerShell
```

## 1. 安装 Docker

- **Linux：** Docker Engine + Compose 插件，见 https://docs.docker.com/engine/install/
- **macOS：** Docker Desktop，见 https://docs.docker.com/desktop/install/mac-install/
- **Windows：** Docker Desktop（WSL 2 后端），见 https://docs.docker.com/desktop/install/windows-install/

> **Linux 权限：** 如果你的用户不是 root，也不在 `docker` 组中，请在每条
> `docker` 命令前加上 `sudo`。要避免这样做：运行 `sudo usermod -aG docker $USER`，然后注销
> 并重新登录。

## 2. 下载并解压

从 **[最新版本](https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest)** 下载 **`lymow-docker-vX.Y.Z.tar.gz`**，解压后用 `cd` 进入该文件夹。

## 3. 启动它

```bash
docker compose up -d                                   # Linux / NAS / Pi
docker compose -f docker-compose.desktop.yml up -d     # macOS / Windows
```

首次运行会构建镜像，需要几分钟（在 Pi 上更久）。之后它会立即启动。

## 4. 打开它

在主机上打开 **http://localhost:8787**，或在同一网络中的手机或其他电脑上打开 **http://\<host-IP\>:8787**。然后按照 **[首次运行与登录](First-Run-and-Sign-In-zh)** 操作。

**通过 Google 登录**在这里无需额外设置：容器内置了 Chromium，因此登录浏览器会直接在仪表盘里打开并自动完成——无需复制粘贴。

## 你的数据

你在意的一切——登录信息、地图备份、设置、历史——都保存在 `docker-compose.yml` 旁边的 **`./data`** 文件夹中（挂载到容器内的 `/app/data`）。执行 `docker compose down`、`up` 以及重建镜像后，它都会保留。

## 日常命令

```bash
docker compose up -d --build     # start, or update after downloading a newer release
docker compose logs -f           # watch the logs
docker compose restart
docker compose down              # stop
```

（在 Mac/Windows 上，每条命令都要加上 `-f docker-compose.desktop.yml`。）

## 容器已启动，但页面打不开

请按顺序逐一检查。`docker stats` 中 NET I/O 下显示 `0B / 0B` 是正常的，**并不**表示它已停止运行。

1. **主机能访问到它吗？**
   ```bash
   curl -v http://localhost:8787
   ```
   本机可用但其他设备不行 → 防火墙或 IP 错误（第 3–4 步）。
   本机也不行 → 第 2 步。
2. **它是否正常启动，绑定到了什么地址？**
   ```bash
   docker compose logs --tail 50      # look for: Uvicorn running on http://0.0.0.0:8787
   sudo ss -tlnp | grep 8787          # expect 0.0.0.0:8787   (Linux)
   ```
3. **防火墙**——
   - Linux：`sudo ufw status verbose`；如果 8787 没有被允许，运行
     `sudo ufw allow 8787:8789/tcp && sudo ufw allow 8792:8799/tcp && sudo ufw allow 18788:18799/tcp && sudo ufw allow 18788:18799/udp && sudo ufw reload`
     （仪表盘：8787，或下一个空闲端口；18788-18799（UDP + TCP）用于把 WiFi 摄像头画面传送到你网络中其他电脑上的浏览器）
   - Windows：允许入站 TCP 8787-8789 和 8792-8799 以及 UDP + TCP 18788-18799（接受 Docker 的提示，或在管理员权限的 PowerShell 中运行：
     `New-NetFirewallRule -DisplayName "Lymow Toolkit" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 8787-8789,8792-8799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol UDP -LocalPort 18788-18799`
     `New-NetFirewallRule -DisplayName "Lymow Toolkit camera" -Direction Inbound -Action Allow -Protocol TCP -LocalPort 18788-18799`）
   - macOS：批准弹出的提示，或前往“系统设置 → 网络 → 防火墙”。
4. **IP 对吗？** `ip addr` / `hostname -I`（Linux）、`ipconfig`（Windows），或“系统设置 → Wi-Fi → 详细信息”（macOS）。然后在浏览器中打开 `http://<that-IP>:8787`。
5. **端口已被占用？** *（v2.9）* 在 Docker Desktop 上，compose 文件发布 8787-8789，Docker 会使用其中第一个空闲端口；Toolkit 会显示你的浏览器实际访问到的链接。要使用其他端口，请修改左侧的数字，例如 `- "8888:8787"`，然后使用 `http://localhost:8888`。

## 自动更新

新版本发布时 Toolkit 会显示 ⚠️，但容器无法替换自己——那需要 Docker socket，而它在主机上等同于 root 权限。用以下命令更新：

```bash
docker compose pull
docker compose up -d
docker image prune -f      # removes the old versions' images nothing uses any more
```

compose 文件把容器日志上限设为 3 × 10 MB *（v2.8.3）*，因此它永远不会无限增长。

想让它自动完成，可以同时运行 [Watchtower](https://containrrr.dev/watchtower/)：

```bash
docker run -d --name watchtower --restart unless-stopped \
  -v /var/run/docker.sock:/var/run/docker.sock \
  containrrr/watchtower --cleanup lymow-toolkit
```

你的 `./data` 文件夹——登录信息、设置、地图备份——不受这些操作影响。

## 卸载 / 全新开始

```bash
docker compose down --rmi all     # stop, remove the container AND the built + base images
```
你的 `./data` 不受此影响。

如果还要删除你保存的登录信息、地图和设置（**不可恢复**，而且 `docker compose
down` 刻意*不会*这样做）：
```bash
pwd && ls data      # make sure this is the data you mean to destroy
rm -rf ./data       # PowerShell: Remove-Item -Recurse -Force .\data
```
如果还要清除缓存的构建层：`docker builder prune`。

## NAS 应用商店：Unraid、UGREEN、Synology、QNAP

自 **v1.45.0** 起，镜像也发布到了 Docker Hub，因此你可以直接**搜索**到它，而不必粘贴镜像仓库路径。

- **Unraid**——在 **Apps** 标签页搜索 **lymow**，然后点击 Install。（Community Applications。）
- **UGREEN / Synology / QNAP**——在 Docker 应用中，在镜像仓库里搜索 **lymow**，或按名称拉取 `appguy77/lymow-toolkit`。
- **Docker Desktop / 命令行**：

```bash
docker pull appguy77/lymow-toolkit
```

如果你愿意，也可以固定版本：`appguy77/lymow-toolkit:1.45.1`。

在以上任何一个平台上，都要**把网络模式设为 `host`**，与默认的 compose 文件相同——NAS 的桥接网络经常不会把发布的端口转发到局域网的其他设备，这时 Toolkit 看起来就是“已启动但无法访问”。请参阅本页顶部的说明。

`ghcr.io/appguy77/lymow-toolkit` 仍然可用，compose 文件和 Home Assistant 加载项使用的就是它——两个镜像仓库提供完全相同的镜像，digest 也相同。Docker Hub 存在的唯一原因是 NAS 界面只能搜索它。

## 进阶：一个镜像支持所有 CPU

```bash
docker buildx create --use
docker buildx build --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t <your-registry>/lymow-toolkit:latest --push .
```
大多数人不需要这个——普通的 `docker compose up -d` 就已经会为你的 CPU 构建。
