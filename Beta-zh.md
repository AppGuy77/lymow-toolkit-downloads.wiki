🌐 [🇬🇧 English](Beta) · [🇳🇱 Nederlands](Beta-nl) · [🇩🇪 Deutsch](Beta-de) · [🇫🇷 Français](Beta-fr) · [🇪🇸 Español](Beta-es) · [🇩🇰 Dansk](Beta-da) · [🇫🇮 Suomi](Beta-fi) · [🇸🇪 Svenska](Beta-sv) · [🇨🇿 Čeština](Beta-cs) · [🇸🇰 Slovenčina](Beta-sk) · [🇭🇺 Magyar](Beta-hu) · [🇪🇪 Eesti](Beta-et) · [🇱🇻 Latviešu](Beta-lv) · [🇱🇹 Lietuvių](Beta-lt) · [🇮🇹 Italiano](Beta-it) · [🇵🇹 Português](Beta-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Beta-pl) · [🇭🇷 Hrvatski](Beta-hr) · [🇸🇮 Slovenščina](Beta-sl) · [🇳🇴 Norsk bokmål](Beta-nb) · [🇲🇾 Bahasa Melayu](Beta-ms) · [🇮🇳 தமிழ்](Beta-ta)

# Lymow Toolkit v2 Beta — 已关闭

**v2 Beta 已结束。** v2.7.0 是面向所有人的正式版 Lymow Toolkit，发布在官方仓库： https://github.com/AppGuy77/lymow-toolkit-downloads — 它有自己的 wiki： https://github.com/AppGuy77/lymow-toolkit-downloads/wiki 。v2.7.0 是 beta 渠道上的最后一个版本，该渠道在其发布两周后关闭；此后这里不会再发布任何新内容。

## 你需要做什么

- **Windows、Linux、macOS：** 什么都不用做。你的 Toolkit 一旦装上 v2.7.0 更新，就会自动跟随正式版发布。如果你还在使用较旧的 beta 版，请从 https://github.com/AppGuy77/lymow-toolkit-downloads/releases/latest 安装 v2.7.0 — 它会直接覆盖安装 beta 版，并保留你的登录、设置、地图和历史记录。
- **Home Assistant 加载项：** 加载项属于安装它的那个仓库，因此无法自行迁移。请在应用商店中添加官方仓库 `https://github.com/AppGuy77/lymow-toolkit-downloads`，从中安装 **Lymow Toolkit**，在其中登录一次，然后停止并卸载 beta 加载项。两者同一时间只能运行一个 — 它们都使用主机网络的 8787 端口。请参阅[安装 — Home Assistant](Install-Home-Assistant-zh)。
- **Docker：** 把你的 compose 文件指向 `ghcr.io/appguy77/lymow-toolkit:latest`（原为`ghcr.io/appguy77/lymow-toolkit-v2-beta`），然后运行 `docker compose pull && docker compose up -d`。你的 `./data`不受影响。请参阅[更新](Updating-zh)。

在加载项或容器从官方仓库或镜像运行之前，Toolkit 会在页眉下方显示一行**迁移到官方仓库**，并附上链接；之后它会自行消失。

## 报告问题

错误报告： https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose — 或者到 [Facebook 群组](https://www.facebook.com/share/g/1Jc7YfPStf/)。安全问题：请参阅 [报告错误与安全问题](Reporting-Bugs-and-Security-zh)。
