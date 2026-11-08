🌐 [🇬🇧 English](Remote-Access-and-Phone) · [🇳🇱 Nederlands](Remote-Access-and-Phone-nl) · [🇩🇪 Deutsch](Remote-Access-and-Phone-de) · [🇫🇷 Français](Remote-Access-and-Phone-fr) · [🇪🇸 Español](Remote-Access-and-Phone-es) · [🇩🇰 Dansk](Remote-Access-and-Phone-da) · [🇫🇮 Suomi](Remote-Access-and-Phone-fi) · [🇸🇪 Svenska](Remote-Access-and-Phone-sv) · [🇨🇿 Čeština](Remote-Access-and-Phone-cs) · [🇸🇰 Slovenčina](Remote-Access-and-Phone-sk) · [🇭🇺 Magyar](Remote-Access-and-Phone-hu) · [🇪🇪 Eesti](Remote-Access-and-Phone-et) · [🇱🇻 Latviešu](Remote-Access-and-Phone-lv) · [🇱🇹 Lietuvių](Remote-Access-and-Phone-lt) · [🇮🇹 Italiano](Remote-Access-and-Phone-it) · [🇵🇹 Português](Remote-Access-and-Phone-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Remote-Access-and-Phone-pl) · [🇭🇷 Hrvatski](Remote-Access-and-Phone-hr) · [🇸🇮 Slovenščina](Remote-Access-and-Phone-sl) · [🇳🇴 Norsk bokmål](Remote-Access-and-Phone-nb) · [🇲🇾 Bahasa Melayu](Remote-Access-and-Phone-ms) · [🇮🇳 தமிழ்](Remote-Access-and-Phone-ta)

# 远程访问与你的手机

这是两件不同的事，经常被混淆：

1. **在你自己的 Wi-Fi 上**——通过 `http://<computer-IP>:8787` 访问 Toolkit。开箱即用，
   没有任何数据离开你的网络。
2. **不在家时**——一个在任何地方都能用的免费安全链接，**无需创建账户、无需设置路由器，
   也无需端口转发**。

## 在家庭 Wi-Fi 上

找到运行 Toolkit 的那台电脑的地址：

| 操作系统 | 方法 |
|---|---|
| Windows | 在 PowerShell 中运行 `ipconfig` → **IPv4 地址** |
| macOS | Apple 菜单 → 系统设置 → Wi-Fi → 详细信息 |
| Linux | `hostname -I` 或 `ip addr` |
| Home Assistant | 你的 Home Assistant 机器的 IP |

然后在你的手机上（连接同一个 Wi-Fi）：`http://<that-IP>:8787`。

如果连不上，几乎总是主机上的**防火墙**造成的——请参阅
**[故障排除](Troubleshooting-zh)**。

## 不在家时——永久链接

在 **[设置](Settings-Tab-zh)** → 手机访问与通知中，Toolkit 会给你一个
可通过互联网在任何地方使用的链接。

- **永久有效。** 割草机或 Toolkit 重启后，地址**保持不变**。（在
  旧版本中，地址每次重启都会变，这就是保存的二维码会失效的原因。这个问题已经修复。）
- **显示前先验证。** Toolkit 会在显示二维码之前检查链接确实能连通——
  所以你永远不会扫到一个失效的链接。
- **无需账户，无需改动路由器。** 你的电脑是主动*向外*连接的；没有任何端口转发。
- **仍受你的仪表盘密码保护。** 这个链接不会取消身份验证。

## 关闭外出访问

有些人更希望 Toolkit **只能**从自己的网络访问——例如你已经在用 VPN 回家的情况。
为此有一个开关，就在仪表盘顶部栏中 **QR** 按钮的旁边，名为 **外出访问**。它默认**开启**。

**“关闭”实际上做了什么。** 它不只是隐藏链接——它会**关闭外出隧道**。
`mower-xxxx.lymowtk.cc` 地址对所有人都会失效，包括你自己，你的任何东西都无法从互联网访问。
此后手机二维码只会给出你的家庭地址（`http://your-ip:8787`），别无其他。

**VPN 仍然可用。** 开关关闭后，你仍可以通过 VPN 访问 Toolkit，因为 VPN 会让你的手机
处于你的家庭网络中——家庭地址直接就能用，无需额外设置。

**你不在家时无法关闭它。** 如果你正*通过*外出链接查看仪表盘，这个开关会变灰，
以免你不小心切断自己的连接。请在家里操作，或通过你的 VPN 操作。

**重新开启则在任何地方都可以**——外出链接会在几秒内自动恢复。

**开关旁标记的含义。** ✅ 外出链接已连通。⌛ **启动中**——正在连接。红色的
❌ 会附带一个简短原因：**密钥被中继拒绝 — 正在重新注册** 会在大约 30 秒内自行恢复。
**地址已被此账户下的另一个 Toolkit 使用** 表示有第二个 Toolkit 登录了同一个
Lymow 账户——例如一个 Home Assistant 加载项和一台电脑——并在你的地址上作出了应答；同一时间只有一个能占用
这个地址，而这个 Toolkit 每 30 秒会再检查一次，在另一个离开后接管。**正在从此 Toolkit 的旧副本收回地址**
表示这台电脑上旧版本遗留的隧道仍占用着这个地址，新版本正在收回它，这需要几秒钟。**中继拒绝了此地址
— 正在重新注册** 表示这个地址后面没有任何人，而中继还不知道此 Toolkit 用于该地址的密钥；
它会自行重新注册。**无法访问中继** 表示这台电脑目前无法连接到中继服务器。**服务未运行** 表示
外出访问已关闭，或者它的辅助程序没有在这台电脑上运行。

**它会被记住。** 这个设置在 Toolkit 重启、电脑重新开机和更新后都会保留。如果你把它关闭，它会一直
保持关闭，直到你重新开启。

## 添加到手机主屏幕

1. 在手机上打开 Toolkit——扫描设置中的**二维码**，或直接输入地址。
2. 使用浏览器的**添加到主屏幕**：
   - **iPhone/iPad（Safari）：** “共享”按钮 → *添加到主屏幕*
   - **Android（Chrome）：** ⋮ 菜单 → *添加到主屏幕* / *安装应用*
3. 现在它就像一个应用图标——全屏显示，没有浏览器界面元素。

扫描一次二维码并保存。它会一直有效。

## 🔒 安全——请务必阅读这一部分

外出链接会让你的仪表盘**可以从互联网访问**。它仍受你的仪表盘密码保护，但这个密码
现在是互联网与一台带刀片的机器之间唯一的屏障。

- **使用一个强度高且独一无二的仪表盘密码。** 不要用你在其他地方用过的密码。
- **只用局域网或 VPN 更安全。** 如果你从来不需要在外访问，就不要开启
  远程链接。如果你会用 VPN 连回家庭网络，那是最安全的选择。
- **不需要时就关闭它。** 使用 QR 按钮旁的**外出访问**开关
  （见[上文](#关闭外出访问)）——关闭会彻底关掉隧道，
  而通过 VPN 仍然可以进入。
- **错误密码有次数限制。** 连续五次登录失败会把那台设备锁定 15
  分钟。锁定按设备进行，所以猜你外出链接密码的人无法把*你*锁在外面。
- **任何拥有这个链接和你密码的人都能驾驶你的割草机。** 请据此对待。

这里没有共享账户，也没有第三方服务持有你的 Lymow 凭据——这个
链接只是通过隧道连到*你的* Toolkit——但暴露是真实存在的，所以请务必设置一个可靠的密码。

### 你的防火墙会看到什么

外出访问是从运行 Toolkit 的电脑到 **`relay.lymowtk.cc`、端口 2222** 的
**一个出站 SSH 连接**——一条在开关开启期间保持打开的反向隧道。你这边没有任何程序
监听传入连接，路由器上也不会打开任何端口。Firewalla 等安全产品可能会把它列为一个持久的 SSH
客户端连接；那就是 Toolkit。防火墙在它旁边显示的名称是中继服务器自己的地址。

Toolkit 每次连接时都会**验证中继的身份**。它固定（pin）中继的 SSH 主机密钥——
该密钥由 Toolkit 的 broker 发布，也随 Toolkit 一起附带——一旦密钥不同就拒绝连接，
因此没有任何东西能插在你的 Toolkit 和中继之间。如果你想自己核对，中继的指纹如下：

```
SHA256:PSTo1ssm3beH/0Q4asoFhqU9pafA2Na16D3YlzUsDTg  (ED25519)
ssh-keyscan -p 2222 -t ed25519 relay.lymowtk.cc | ssh-keygen -lf -
```

密钥不匹配时，外出访问开关旁会显示 ❌ **中继身份不匹配 — 拒绝连接**。
Toolkit 每分钟会重新检查已发布的密钥，一旦再次匹配就会自动重新连接。

### 关闭它

在 **[设置](Settings-Tab-zh)** 中关闭远程链接。在 Linux 和 macOS 上，你还可以在安装时
完全跳过辅助程序的安装：

```bash
sudo LYMOW_NO_REMOTE=1 bash install.sh
```

无论哪种方式，局域网访问都不受影响。

## 计划需要用到它吗？

**不需要。** 无论你能否看到仪表盘，计划都会从运行 Toolkit 的电脑上触发。
远程访问纯粹是为了让*你*能在别处查看并按按钮。

## 故障排除

**二维码或链接没有出现。**
它会在你登录 Lymow 账户之后出现，而且只在 Toolkit 验证链接能连通之后才出现。
启动后请稍等片刻。

如果手机界面一直只显示你的**家庭 WiFi 地址**（`http://192.168.x.x:8787`），
请阅读它下方的说明——从 **v1.46.3** 起，它会告诉你外出访问的辅助程序是否
仍在下载，或者外出访问为什么无法启动。

这个辅助程序在 Windows、Docker 和 Home Assistant 上是自带的，在 **Linux 和
macOS** 上则需要下载。如果安装时下载没有完成，外出访问就永远无法启动——
在 v1.46.3 之前的版本上甚至不会有任何提示。**请更新到 v1.46.3 或更新版本**：Toolkit
会在启动时以及每次你重新开启外出访问时自行安装辅助程序。无需手动安装任何东西。

要直接检查，请在运行 Toolkit 的机器上执行：

```bash
curl -s localhost:8787/api/remote | grep -o '"cloudflared":"[a-z]*"'
```

`"ok"` 表示辅助程序正常，问题出在别处；`missing`、`broken` 或 `failed` 表示
辅助程序本身有问题。安装程序还会把它做了什么写入你 Toolkit 文件夹中的
`vendor/cloudflared/install.log`。

**之前能用，现在不行了。**
检查 Toolkit 是否仍在运行，以及那台机器是否能上网。如果你的网络连接中断过，
链接会在网络恢复后自行重新建立。

**我根本不想用它。**
请参阅上文的“关闭它”——局域网访问照样正常。

更多内容见 **[故障排除](Troubleshooting-zh)**。
