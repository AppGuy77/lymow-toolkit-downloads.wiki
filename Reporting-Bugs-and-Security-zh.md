🌐 [🇬🇧 English](Reporting-Bugs-and-Security) · [🇳🇱 Nederlands](Reporting-Bugs-and-Security-nl) · [🇩🇪 Deutsch](Reporting-Bugs-and-Security-de) · [🇫🇷 Français](Reporting-Bugs-and-Security-fr) · [🇪🇸 Español](Reporting-Bugs-and-Security-es) · [🇩🇰 Dansk](Reporting-Bugs-and-Security-da) · [🇫🇮 Suomi](Reporting-Bugs-and-Security-fi) · [🇸🇪 Svenska](Reporting-Bugs-and-Security-sv) · [🇨🇿 Čeština](Reporting-Bugs-and-Security-cs) · [🇸🇰 Slovenčina](Reporting-Bugs-and-Security-sk) · [🇭🇺 Magyar](Reporting-Bugs-and-Security-hu) · [🇪🇪 Eesti](Reporting-Bugs-and-Security-et) · [🇱🇻 Latviešu](Reporting-Bugs-and-Security-lv) · [🇱🇹 Lietuvių](Reporting-Bugs-and-Security-lt) · [🇮🇹 Italiano](Reporting-Bugs-and-Security-it) · [🇵🇹 Português](Reporting-Bugs-and-Security-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Reporting-Bugs-and-Security-pl) · [🇭🇷 Hrvatski](Reporting-Bugs-and-Security-hr) · [🇸🇮 Slovenščina](Reporting-Bugs-and-Security-sl) · [🇳🇴 Norsk bokmål](Reporting-Bugs-and-Security-nb) · [🇲🇾 Bahasa Melayu](Reporting-Bugs-and-Security-ms) · [🇮🇳 தமிழ்](Reporting-Bugs-and-Security-ta)

# 报告错误与安全问题

## 🐞 发现了错误，或想要新功能？

**[提交 issue](https://github.com/AppGuy77/lymow-toolkit-downloads/issues/new/choose)**——有一个表单会一步步引导你完成。

### 什么样的报告才真正能被修复

1. **你的版本**——显示在仪表盘页头。
2. **你的平台**——Windows `.msi`、macOS、Linux、Docker 或 Home Assistant 加载项。
3. **你预期的结果**与**实际发生的情况**，以及大致的时间。
4. **事件日志**。前往 **[高级数据](Advanced-Data-Tab-zh)** → 事件日志 → **⬇️ 下载（.txt）**，涵盖出问题的那段时间。这是你能附上的最有用的东西，没有之一。
5. 对于 RTK、链路或“它离线了”之类的问题：附上 **RTK 日志导出**（CSV 或 TXT），以及链路热力图 ⚙️ 中的**掉线日志**——请参阅 **[RTK 与链路热力图](RTK-and-Link-Heat-Maps-zh)**。

### ⚠️ 公开粘贴任何内容之前

> **绝不要包含**：
> - 你的 **Lymow 账户电子邮件或密码**
> - **原始地图或 GPS 数据**——你的地图就是**你的房产边界**，而坐标
>   会准确暴露你的住址
> - 显示你的地址、你所在街道或可识别周边环境的截图
>
> issue 表单中有一个隐私复选框作为提醒。请对地图截图进行模糊处理或裁剪，并
> 用相对位置描述地点（“棚子后面那个远角”），而不是用坐标。

如果维护者需要坐标级别的数据来诊断问题，他们会私下向你索取。

---

## 🔒 发现了安全漏洞？

**请私下报告，绝不要在公开的 issue 中报告**。

👉 **[报告漏洞](https://github.com/AppGuy77/lymow-toolkit-downloads/security/advisories/new)**

这会创建一个只有维护者可见的**私密安全公告**。完整条款见仓库的 **[安全策略](https://github.com/AppGuy77/lymow-toolkit-downloads/blob/main/SECURITY.md)**，其中包括：

- **支持的版本**——最新版本
- **7 天内确认**的目标
- **协调披露**——在细节公开之前留出修复时间
- 为善意研究提供**安全港**
- **范围**——哪些算、哪些不算
- **运营者指南**——如何安全地运行 Toolkit

**请不要公开发布可用的漏洞利用代码**。本软件驱动的是在人们院子里工作、带有刀片的机器；在修复送达用户之前，公开的漏洞利用会让真实用户面临风险。

---

## 💬 只是有个问题？

**[Facebook 群组](https://www.facebook.com/share/g/1Jc7YfPStf/)** 是合适的地方——那里有大约 5,400 位 Lymow 车主，通常已经有人遇到过你的问题。请先查看 **[故障排除](Troubleshooting-zh)** 和 **[常见问题](FAQ-zh)**；它们涵盖了大部分情况。

---

## 🙏 特别需要的反馈

**故障恢复需要真实世界的数据**。实际存在的错误代码远比任何一块草坪能产生的要多。如果你的割草机报出一个代码，而 Toolkit 处理了它——无论处理得好坏——请告诉我们：

- **哪个代码**（事件日志会用通俗易懂的文字写出它的名称）
- **Toolkit 做了什么**——恢复了、陷入循环，还是放弃了？
- **你预期的结果**

正是这些反馈让 **[安全守护](Safety-Guards-and-Auto-Recovery-zh)** 对每个人都变得更好。

---

## 本项目无法提供帮助的事项

- **硬件故障、保修和维修** → 请联系 Lymow。这是一个独立的社区项目，与 Lymow 没有任何关系。
- **官方 Lymow 应用中的建图问题** → 请联系 Lymow。在 Toolkit 的
  **[遥控标签页](Remote-Tab-zh)** 中进行的地图编辑（重命名、删除、合并和拆分区域，以及 ✏️ 编辑地图，v2.11.0）属于
  Toolkit 自己的功能——相关问题请在这里报告。
- **固件错误** → Toolkit 报告的是割草机所说的内容；它无法改变固件的行为。
