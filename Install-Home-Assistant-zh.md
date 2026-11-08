🌐 [🇬🇧 English](Install-Home-Assistant) · [🇳🇱 Nederlands](Install-Home-Assistant-nl) · [🇩🇪 Deutsch](Install-Home-Assistant-de) · [🇫🇷 Français](Install-Home-Assistant-fr) · [🇪🇸 Español](Install-Home-Assistant-es) · [🇩🇰 Dansk](Install-Home-Assistant-da) · [🇫🇮 Suomi](Install-Home-Assistant-fi) · [🇸🇪 Svenska](Install-Home-Assistant-sv) · [🇨🇿 Čeština](Install-Home-Assistant-cs) · [🇸🇰 Slovenčina](Install-Home-Assistant-sk) · [🇭🇺 Magyar](Install-Home-Assistant-hu) · [🇪🇪 Eesti](Install-Home-Assistant-et) · [🇱🇻 Latviešu](Install-Home-Assistant-lv) · [🇱🇹 Lietuvių](Install-Home-Assistant-lt) · [🇮🇹 Italiano](Install-Home-Assistant-it) · [🇵🇹 Português](Install-Home-Assistant-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Install-Home-Assistant-pl) · [🇭🇷 Hrvatski](Install-Home-Assistant-hr) · [🇸🇮 Slovenščina](Install-Home-Assistant-sl) · [🇳🇴 Norsk bokmål](Install-Home-Assistant-nb) · [🇲🇾 Bahasa Melayu](Install-Home-Assistant-ms) · [🇮🇳 தமிழ்](Install-Home-Assistant-ta)

# 安装 Home Assistant 应用（加载项）

完整的 Toolkit 仪表盘，以 Home Assistant 应用的形式运行。这是它的理想归宿：Home Assistant 始终开机，所以计划、安全守护和历史记录采集都能全天候工作。

> **你需要 Home Assistant OS 或 Supervised。** 应用（加载项）在 **HA Container**
> 或 **HA Core** 上并不存在 — 在这些版本上，请改用 **[Docker](Install-Docker-zh)** 安装包。它是同一个
> 应用程序。

> ### 📛 “加载项”现已改名为“应用”
> Home Assistant **2026.2**（2026 年 2 月）在整个界面中把**加载项**改名为**应用**。
> 它们的工作方式没有任何变化 — 只改了名称。本页使用新的
> 名称，并在括号中注明旧名称。如果你的 Home Assistant 早于 2026.2，
> 请在下文看到**应用**和**应用商店**的地方，改找**加载项**和**加载项商店**。


> **从 v2 Beta 加载项迁移过来？** beta 仓库即将关闭。请添加下方的官方仓库，从中安装
> **Lymow Toolkit**，然后停止并卸载 beta 加载项。它是一个独立的加载项，拥有自己的数据，因此
> 请在官方加载项中登录一次 — 两者同一时间只能运行一个（它们都使用主机网络）。

## 1. 添加仓库

1. 在 Home Assistant 中，前往 **设置 → 应用**，然后选择 **安装应用**。
   *（2026.2 之前：**设置 → 加载项 → 加载项商店**。）*
2. 打开右上角的 **⋮** 菜单 → **仓库**。
3. 粘贴这个 URL，然后点击 **添加**：

   ```
   https://github.com/AppGuy77/lymow-toolkit-downloads
   ```

**快捷方式：** [**在你自己的 Home Assistant 上打开应用商店**](https://my.home-assistant.io/redirect/supervisor_store/) — 这个链接会自动为你找出实例的地址，所以无需输入任何地址。即使 Home Assistant 调整了界面布局，它也依然有效 — 2026.2 正是这种情况。然后从上面的第 2 步继续。

## 2. 安装

在商店列表中找到 **Lymow Toolkit** — 如果没有立即显示，请刷新页面 — 然后点击 **安装**。

该应用是**为你的机器下载的现成版本**（自 v2.1.7 起不再在本机上构建），所以在网络良好的情况下，首次安装只需一两分钟。每次更新时，Home Assistant 都会删除上一个版本的镜像。支持的架构：`amd64`、`aarch64`、`armv7`。

## 3. 启动并打开

点击 **启动**，然后点击 **打开 Web UI**，并用你的 Lymow 账户登录。

**“通过 Google 登录”** 和 **“通过 Apple 登录”** 在这里无需任何额外设置即可使用 — 它们会直接在仪表盘中打开一个运行在本机上的浏览器（该应用为此内置了 Chromium），你在其中登录 Google 或 Apple，之后它会自动完成。无需复制粘贴。使用 Apple 时，请输入你的 Apple 账户邮箱和密码，以及 6 位验证码。然后请参阅 **[首次运行与登录](First-Run-and-Sign-In-zh)**。

> **在性能较弱的 Home Assistant 系统上**（较旧的 Raspberry Pi、小型虚拟机），Google 或 Apple 登录
> 可能会**很慢或很困难** — 它会在本机上运行一个真正的浏览器，内存有限或磁盘较慢
> 都可能让它吃力。电脑、Mac 或更快的机器则能轻松应对。如果在小型设备上
> Google 登录无法弹出，请改为**使用你的邮箱和密码登录** — 它完全不需要
> 那个浏览器。

> **更新到 v1.50.0 后的首次设置**（新增侧边栏面板的那个版本）：如果
> 更新后面板或你的割草机实体立刻显得不对，请打开 **设置 → Home
> Assistant → Home Assistant 与自动化**，在勾选 **割草机设备及其实体** 和 **仪表盘和“Lawn”区域** 的情况下关闭 **启用 Home Assistant 与自动化**，然后再重新打开 — 如有需要，**重复
> 几次**，直到它正常显示为止。这是 ingress 变更后的一次性磨合，
> 而不是你的割草机出了故障。

## 值得了解的说明

- **两种进入方式，都可用。** 从 **v1.50.0** 起，Toolkit 会出现在 Home Assistant 的侧边栏中（ingress）：点击它就会在 HA 内打开，使用你的 Home Assistant 登录 — 无需端口、无需第二个密码，并且可通过 Nabu Casa 远程访问使用。下面的直接地址仍和以前完全一样可用，而且有一件事仍然需要它：手机 QR 码链接（扫码的手机并不在 Home Assistant 内）。旧的独立摄像头实体自 v1.50.2 起已停用 — 实时摄像头现在位于 Toolkit 面板中，更新会为你移除旧实体。

- **端口 8787。** 该应用运行在 Home Assistant 主机自己的网络上，所以局域网中的任何设备都能直接访问 `http://<home-assistant-ip>:8787` — 这正是手机访问开箱即用的原因。如果另一个应用已经占用了 8787，Toolkit 会使用下一个空闲端口并一直保留它，它的链接会显示实际端口 *(v2.9)*。Home Assistant 面板从 Supervisor 获得自己的端口。对于普通 `http://` 页面上的浏览器，WiFi 摄像头画面经由同一网络使用端口 **18788-18799**（UDP + TCP）；在 Home Assistant OS 上无需开放任何端口。
- **保持启动状态。** *开机启动* 默认开启。计划割草和故障自动恢复都由该应用运行，所以如果它停止了，这些就不会发生。
- **你的数据会被保留。** 登录信息、设置和地图备份保存在该应用的持久数据文件夹中，每次更新和重建后都会保留。
- **也想要实体？** 这个应用是 Toolkit 仪表盘。Toolkit *还*可以把你的割草机作为一个拥有约 70 个实体和按钮的设备发布到 Home Assistant 中，并为它生成一个仪表盘 — 请参阅 **[Home Assistant 中的割草机](Home-Assistant-Entities-zh)**。无论 Toolkit 是作为这个应用运行，还是运行在其他任何机器上，这都可以使用。 **[d3dfantasy99/Lymow-HA](https://github.com/d3dfantasy99/Lymow-HA)** 是获取实体的另一条途径；所有这些都可以共存，但有下面这一个注意事项。

> ### ⚠️ 每个 Lymow 账户只能有一个连接
> Lymow 云端**每个账户只允许一个连接**。如果官方手机应用、第二个
> Toolkit 安装（比如一台 NAS *和*这个应用）或其他集成同时登录，
> 它们就会轮流把对方踢下线。Toolkit 会检测到这种情况，并在页眉中
> 明确提示（“另一个应用正在使用此账户”），而不是去争夺
> 连接 — 但解决办法是只运行**一个** Toolkit，并在不使用官方应用时
> 将其关闭。请参阅 **[故障排除](Troubleshooting-zh)**。

## 自动更新

有新版本发布时，Home Assistant 会在加载项页面上显示 **更新** 按钮，Toolkit 也会在自己的页眉中显示 ⚠️。

如果想不按任何按钮就完成更新，请在加载项页面上开启 **自动更新**。旁边的 **看门狗** 会在加载项停止时将其重启 — 对于一台正在被监控的割草机，值得开启。**v2.8.1 会为你把两者各开启一次**（Home Assistant 会确认此更改），Toolkit 的更新标签页会显示这两个开关，方便你再把它们关掉。

加载项的更新由 Supervisor 负责，它本来就知道如何安全地完成更新，所以 Toolkit 在这里不会尝试自我更新。

## 更新

发布新的 Toolkit 版本时，Home Assistant 会在应用页面上显示 **更新** 按钮。点击它即可 — 你的登录信息、设置和备份都会保留。

## 卸载

在应用页面 → **卸载**。这会删除该应用及其数据。如果还要停止跟踪该仓库：**⋮ → 仓库** → 删除该 URL。

## 遇到问题？

- **Toolkit 没有出现在商店中** → 刷新页面，然后重新加载浏览器。确认仓库 URL 完全按上文添加。
- **下载时安装或更新失败** → 通常是网络慢或连接中断造成的。请重试，并查看该应用的日志以了解实际错误。
- **检查更新时什么都没有显示，而且 Home Assistant 自己的存储或日志页面也打不开** → Home Assistant 的磁盘很可能已满：可用空间不足 2 GB 时，Home Assistant 会拒绝加载项更新。打开 Toolkit，查看 **高级数据 → Toolkit 电脑**，那里会显示该磁盘的可用空间。v2.1.7 之前的版本每次更新都会留下一个镜像；请在 Home Assistant 控制台中一次性清理它们（`login`，然后 `docker image prune -a -f`），然后重启 Home Assistant。
- **Web UI 打不开** → 确认该应用已 **启动**，然后查看它的 **日志** 标签页。

更多内容请参阅 **[故障排除](Troubleshooting-zh)**。
