🌐 [🇬🇧 English](Home-Assistant-Entities) · [🇳🇱 Nederlands](Home-Assistant-Entities-nl) · [🇩🇪 Deutsch](Home-Assistant-Entities-de) · [🇫🇷 Français](Home-Assistant-Entities-fr) · [🇪🇸 Español](Home-Assistant-Entities-es) · [🇩🇰 Dansk](Home-Assistant-Entities-da) · [🇫🇮 Suomi](Home-Assistant-Entities-fi) · [🇸🇪 Svenska](Home-Assistant-Entities-sv) · [🇨🇿 Čeština](Home-Assistant-Entities-cs) · [🇸🇰 Slovenčina](Home-Assistant-Entities-sk) · [🇭🇺 Magyar](Home-Assistant-Entities-hu) · [🇪🇪 Eesti](Home-Assistant-Entities-et) · [🇱🇻 Latviešu](Home-Assistant-Entities-lv) · [🇱🇹 Lietuvių](Home-Assistant-Entities-lt) · [🇮🇹 Italiano](Home-Assistant-Entities-it) · [🇵🇹 Português](Home-Assistant-Entities-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Home-Assistant-Entities-pl) · [🇭🇷 Hrvatski](Home-Assistant-Entities-hr) · [🇸🇮 Slovenščina](Home-Assistant-Entities-sl) · [🇳🇴 Norsk bokmål](Home-Assistant-Entities-nb) · [🇲🇾 Bahasa Melayu](Home-Assistant-Entities-ms) · [🇮🇳 தமிழ்](Home-Assistant-Entities-ta)

# Home Assistant 中的割草机

这里有两样不同的东西都叫“Home Assistant”，值得弄清楚你想要的是哪一个：

| | 它是什么 |
|---|---|
| **[应用（加载项）](Install-Home-Assistant-zh)** | 完整的 Toolkit 仪表盘，运行在你的 Home Assistant 设备上。 |
| **本页** | 把你的割草机作为一个设备发布**到** Home Assistant 中，带有可用于自动化的实体。 |

两者可以配合使用，也可以只运行其中一个。本页讲的是第二个。

---

> **没有 Home Assistant？** 同样的通知可以直接发到你的手机，无需任何应用，也无需 Home Assistant：
> **[推送通知](Push-Notifications-zh)**。一次只能使用一个渠道 — 打开其中一个会关闭另一个。

## 你能得到什么

一个带有大约 **70 个实体**的设备：电量、状态和错误、RTK 定位、精度、卫星数和修正数据时延、WiFi 或 4G 及信号强度、割草高度、刀片转速和行驶速度、本次割草的面积、时间和进度、累计总量、地图清单、固件和序列号。

**RTK fix**（RTK 定位）是 Toolkit 的判定结果，而不是原始标志：它是割草机的定位标志，在 RTK 接收机自己的最新读数显示固定解或浮点解时会被提升 — 与精度守护判断所依据的值相同（v2.2.2）。原始标志仍以 **Position quality**（定位质量）的形式保留。

最有用的两个是 **Current zone**（当前区域）和 **Current channel**（当前通道）。割草机这两个都不报告 — 是 Toolkit 根据它的位置对照你的地图推算出来的。在区域重叠的地方，Current zone 是正在割的那个区域 — 即当前割草任务选中且尚未完成的区域 — 而不是恰好包含割草机的某个多边形。**In dock channel**（在充电站通道内）变为开启，是一个干净利落的车库门触发条件，比单凭状态去猜要好得多。

打开 **允许 Home Assistant 控制割草机** 会添加割草机实体（开始、暂停、回充）、回充（保留任务）、回充并取消任务、取消任务、清除错误、自检以及一个灯光开关，让你的自动化和通知按钮可以操作割草机。打开它时会询问割草机应始终保持与云端的连接，还是只响应命令 *(v2.8.6)* — 请参阅 **[设置](Settings-Tab-zh)** 中的 **始终保持连接**。遥控驾驶不是 Home Assistant 实体：它是仪表盘上 Toolkit 自己的遥控视图。**恢复出厂设置永远不会对外开放。**

> 从 v1.50.2 起，不再有单独的摄像头实体或摄像头开关 — 实时摄像头位于
> 仪表盘的遥控卡片中（即嵌入在下方的 Toolkit 自己的遥控标签页）。如果你有旧的
> 摄像头实体，更新时会自动将其移除。

---

## 实体名称

割草机的实体以割草机的名称命名：**`sensor.johnny_5_battery`**、`switch.johnny_5_led`、`lawn_mower.johnny_5_mower`（空格会变成下划线）。新实体会自动获得这样的名称。你已有的实体会保留旧名称（例如 `sensor.device_3ee0c0ecf1e4_battery`），直到你在**设置 → Home Assistant → 实体名称**中重命名它们：

| | |
|---|---|
| **预览** | 显示每个实体的旧名称和新名称、将被更新的自动化、脚本、场景和仪表盘，以及所有必须手动修改的内容。不做任何更改。 |
| **立即重命名** | 保存一份备份，重命名实体（它们的历史记录会随之迁移），并更新使用它们的自动化、脚本、场景和仪表盘。保存在 YAML 文件中的项目会列出来，并附上需要手动做的确切修改。 |
| **下载** | 将这些项目按**现在的样子**或**使用割草机名称 id** 保存下来，下方附有每个旧名称和新名称的列表，便于查找和替换。 |
| **恢复 / 更新** | 先备份将被替换的内容，再把下载的（或编辑过的）文件放回 Home Assistant。 |

关闭**启用 Home Assistant 与自动化**时会先保存同样的备份；打开它时会以割草机的名称命名实体，并更新使用它们的内容。

## 开启

**设置 → Home Assistant** 有两个容器，各有自己的开关。**手机通知**在上面，不需要任何其他东西。**Home Assistant 与自动化**在它下面：只有一个开关，**启用 Home Assistant 与自动化**。

Home Assistant 通过 MQTT 与这类设备通信，因此它需要一个 broker：**Mosquitto broker** 加载项。

- **在 Home Assistant 加载项上**：如果还没有安装 Mosquitto，开关上方会出现一个 **安装 Mosquitto** 按钮，它会在新窗口中打开该加载项的页面；在 Mosquitto 运行之前开关一直是灰色的，之后会自动变为可用，无需刷新。开启后，加载项会从 Home Assistant 的 Supervisor 获取 broker 登录信息，并自动添加 MQTT 集成、“Lawn”区域和仪表盘。不需要地址，不需要密码，也不需要访问令牌。如果之后 Mosquitto 停止了，设置会提示你在 设置 → 加载项 → Mosquitto broker 中启动（或安装）它 — Home Assistant 不允许一个加载项启动其他加载项 *(v2.8.1)*。
- **在 Windows、Docker、Linux 或 macOS 上**：先打开开关上方的 **Home Assistant 地址与访问令牌（非加载项运行时必填）** 并填写它们（令牌来自你的 Home Assistant 个人资料 → 安全 → 长期访问令牌）。然后开关会完成所有设置；如果你的 Home Assistant 支持加载项，还会通过该令牌安装并启动 Mosquitto。

**在开启之前**，Toolkit 会查找任何可能冲突的东西并请你确认：Lymow-HA 集成（它和 Toolkit 共用同一个 Lymow 云端连接，会互相把对方踢下线）、已经引用 Lymow 的自动化、指向其他 broker 的 MQTT 集成 — 以及以前安装过的 Toolkit：它的割草机设备、仪表盘和“Lawn”区域会原样沿用，旧的 broker 登录信息会被删除。

**它会自我修复。** 每次启动时，一旦割草机上线，Toolkit 就会检查 Home Assistant 是否响应、broker 是否接受保存的登录信息、割草机的实体是否存在，只要有任何不对，就会自动重新运行设置。它唯一无法修复的是被 Home Assistant 拒绝的令牌：面板会说明这一点并要求你提供新的令牌。你永远不需要清除数据重新开始。

## 它创建的仪表盘

每台割草机一个仪表盘，以割草机的名称命名：一行概览显示电量、状态和错误，下方是从 Toolkit 嵌入的 Toolkit 自己的**遥控视图** — 实时摄像头和摇杆。仅此而已：遥控驾驶不通过 Home Assistant 实体进行，也没有驾驶按钮、没有“位置”卡片和“控制”卡片。所有实体仍在割草机的设备页面和“概览”中，供你的自动化使用。

在 Windows、Docker、Linux 和 macOS 上，仪表盘位于 Home Assistant 侧边栏中，图标是机器人。在加载项上，侧边栏条目就是 Toolkit 本身，因此仪表盘要从“概览”或通过它的地址进入。

## 手机通知

**设置 → Home Assistant → 手机通知** — 它有自己的容器和自己的开关（v1.60.2）。它**不需要**“启用 Home Assistant 与自动化”、broker 或任何设置：推送通过 Home Assistant 本身发送到每一部装有 Home Assistant Companion 应用的手机。在加载项上完全不需要设置；在 Windows、Docker 或 Linux 上，它使用下方“Home Assistant 与自动化”容器中的 Home Assistant 地址和访问令牌。

消息故意写得很短 — 手机以割草机的名称作为标题，正文说明它正在做什么：

| 割草 | 回充与充电 | 问题 | Toolkit 操作 |
|---|---|---|---|
| 割草已开始：前院、后院草坪 | 正在返回充电站充电 — 任务剩余 | 错误：刀片电机堵转 | 计划 工作日 失败：… |
| 正在继续任务：后院草坪 | 正在返回充电站充电 — 任务完成 | 紧急停止 | 计划 工作日 已跳过：… |
| 区域完成：后院草坪 | 已充满 | 错误已清除 | Toolkit 已更新到 1.60.2 |
| 任务完成：3 个区域，412 m²，58 min（41%） | 停在院子里 | 在后院草坪被困 | Toolkit 更新失败 |
| 任务已取消 / 任务在 41% 结束 — 未完成 | | 被抬起 | 需要你处理：自动继续已放弃 |
| 在后院草坪暂停 / 已暂停：RTK 精度低 | | 离线 / 恢复在线 | 暂停未确认，仍为割草中 |
| | | 地理围栏锁定 | 安全守护 RTK 精度失败 |
| | | 充电故障 | 安全停止：… |
| | | 割草机消息 #15 | 第 1/2 遍完成 / 多遍割草已停止：… |
| | | | 重新登录 Lymow |
| | | | 割草已取消：不是 Toolkit 启动的 |

原因和结果合为一条推送：当 Toolkit 因 RTK 精度或基站链路丢失而暂停割草机时，“已暂停”这一条会带上原因，片刻之后割草机自己发出的“已暂停”不会重复推送；由 Toolkit 执行的继续操作会包含在“正在继续任务”这一条中（“正在继续任务：后院草坪，RTK 恢复”）。**正在继续任务** 会写出本次任务中割草机尚未完成的第一个区域 — 也就是它正在前往的地方，即使它是从充电站出发也是如此。**每趟回充电站只推送一条** *(v2.8.5)*，在结果确定后发送：“正在返回充电站充电 — 任务剩余”（“充电并继续”关闭时为“任务剩余，不会自行继续”，因下雨返回时还会加上“（下雨）”）、“— 任务完成”、“— 任务已取消”或“— 任务在 41% 结束”。中途充电就是这一条推送，之后是“正在继续任务”；这种情况下不会发送“已充满”。因错误而回家的行程由该错误自己的推送说明。回充中、在充电站、下雨和低电量回充仍会触发 Home Assistant 事件，但不会推送到手机。“错误”会等待十秒以获取故障名称。

**每条通知都有自己的开关。** **选择通知…** 会打开全部 31 条消息的完整列表 — 每条消息一行，各带一个开/关开关、手机上将显示的确切文字，以及一个 **测试** 按钮，可以立即把这条消息发送到你的手机。每个分组都有全部开启 / 全部关闭，还有默认设置和搜索框；按钮旁边的数字显示开启了多少条。整个账户共用这一个列表，保存在 Toolkit 上，所以每个浏览器看到的都一样。只有在“推送通知到 Home Assistant 应用”开启、所属分组开启且它自己的开关开启时，消息才会推送；事件实体仍然会为每个事件触发。消息及其按钮使用设置中设定的语言。通知上附带的 **暂停、继续、回充、停止并回充、取消任务和清除错误** 按钮与仪表盘按钮走同一条命令路径，因此需要开启 **允许 Home Assistant 控制割草机**。每个事件还会为每台割草机触发一个 Home Assistant **事件实体**，供你自己的自动化和音箱播报使用。

通知不依赖事件日志：即使关闭了 **记录事件**，通知也会照常发送。

---

## 关闭

关闭**启用 Home Assistant 与自动化**。发布随即停止，并会出现一个列表让你选择要移除的内容：割草机设备及其实体，以及仪表盘和“Lawn”区域（这两项默认勾选）。只有当 Home Assistant 中没有其他东西使用 MQTT 时，才会提供移除 MQTT 集成、其登录信息和 Mosquitto broker 的选项，并且默认不勾选 — 别人的 Zigbee 网桥或传感器绝不会随 Toolkit 一起被移除。在加载项上，Mosquitto 本身要在 设置 → 加载项 中移除：Home Assistant 不允许一个加载项移除其他加载项，所以列表会说明这一点 *(v2.8.1)*。你的设置和令牌会保留，所以再次开启只需点一下。关闭后就保持关闭，在加载项上也是如此。

## 遇到问题？

**“Home Assistant 已有一个 MQTT 集成…”** — Home Assistant 只允许一个 MQTT 集成，而你的割草机实体没有一个是通过现有的那个集成到达的，所以它指向的是另一个 broker。在 **设置 → 设备与服务 → MQTT** 下移除它，然后在不勾选移除项的情况下，把 **启用 Home Assistant 与自动化** 关闭再重新打开。如果你刚刚才打开数据推送，先等几秒钟再重试。

**Home Assistant 中什么都没出现** — 检查 **启用 Home Assistant 与自动化** 是否已开启，以及面板是否显示 **开。** 并附带实体数量。broker 地址、用户名和密码通常是问题所在。

**按钮和开关不见了** — **允许 Home Assistant 控制割草机**处于关闭状态。关闭时它们根本不会被发布，所以在 Home Assistant 中什么也找不到。

**“Home Assistant 拒绝了该令牌”**— 令牌可能被撤销，而且在某些恢复操作后会失效。创建一个新令牌并重新粘贴。

**“此 Toolkit 未在发布：broker 未确认连接。”** — 通常是 broker 登录信息在 Home Assistant 中被删除了。在不勾选移除项的情况下，把 **启用 Home Assistant 与自动化** 关闭再重新打开：它会发现登录信息已失效，创建一个新的并重新连接。你自己的 broker 永远不会被改动。

更多内容请参阅 **[故障排除](Troubleshooting-zh)**。
