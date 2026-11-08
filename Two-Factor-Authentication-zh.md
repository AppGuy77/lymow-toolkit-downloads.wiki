🌐 [🇬🇧 English](Two-Factor-Authentication) · [🇳🇱 Nederlands](Two-Factor-Authentication-nl) · [🇩🇪 Deutsch](Two-Factor-Authentication-de) · [🇫🇷 Français](Two-Factor-Authentication-fr) · [🇪🇸 Español](Two-Factor-Authentication-es) · [🇩🇰 Dansk](Two-Factor-Authentication-da) · [🇫🇮 Suomi](Two-Factor-Authentication-fi) · [🇸🇪 Svenska](Two-Factor-Authentication-sv) · [🇨🇿 Čeština](Two-Factor-Authentication-cs) · [🇸🇰 Slovenčina](Two-Factor-Authentication-sk) · [🇭🇺 Magyar](Two-Factor-Authentication-hu) · [🇪🇪 Eesti](Two-Factor-Authentication-et) · [🇱🇻 Latviešu](Two-Factor-Authentication-lv) · [🇱🇹 Lietuvių](Two-Factor-Authentication-lt) · [🇮🇹 Italiano](Two-Factor-Authentication-it) · [🇵🇹 Português](Two-Factor-Authentication-pt) · **🇨🇳 简体中文** · [🇵🇱 Polski](Two-Factor-Authentication-pl) · [🇭🇷 Hrvatski](Two-Factor-Authentication-hr) · [🇸🇮 Slovenščina](Two-Factor-Authentication-sl) · [🇳🇴 Norsk bokmål](Two-Factor-Authentication-nb) · [🇲🇾 Bahasa Melayu](Two-Factor-Authentication-ms) · [🇮🇳 தமிழ்](Two-Factor-Authentication-ta)

# 两步验证

两步验证（2FA）是加在 **Toolkit 自己的登录界面**上的第二把锁：解锁仪表盘需要你的应用密码，**再加上**手机上验证器应用生成的 **6 位验证码**。即使有人知道了你的密码，没有你的手机也进不来。

它是**可选的，默认关闭**，并且只保护 Toolkit — **你的 Lymow 账户登录不受影响。**

**任何标准的验证器应用都可以使用**：Google Authenticator、Authy、1Password、Bitwarden、Microsoft Authenticator，或者 iPhone 自带的验证器（设置 → 密码）。

---

## 场景 1 — 你已经在使用 Toolkit

1. 打开**设置 → 安全**。
2. 按**启用两步验证**。
3. 用你的验证器应用**扫描二维码** — 或者在应用中手动输入*设置密钥*。
4. **输入应用当前显示的 6 位验证码**。两步验证只有在通过这一步验证后才会开启，因此你永远不会在开启时把自己锁在外面。
5. **保存你的 8 个恢复代码**。它们只显示一次 — 请把它们存进密码管理器，或同样安全的地方。

从此以后，登录时会依次要求：密码 → 6 位验证码。

## 场景 2 — 全新安装

在**创建应用密码**界面上，你会看到一个**启用两步验证**开关。打开它，设置你的密码，同样的二维码设置流程（上面的第 3–5 步）就会在那里直接进行 — 在你看到仪表盘之前。如果你不打开这个开关，以后随时可以按场景 1 启用它。

---

## 日常使用

- **记住此设备 30 天** — 在你自己的电脑或手机上登录时勾选它，该浏览器在一个月内就不需要输入验证码。切勿在共用或公共电脑上勾选。
- **手机丢了**？输入你的一个**恢复代码**来代替 6 位验证码。每个代码只能使用一次。你可以在 设置 → 安全 中重新生成一组 8 个新的恢复代码（旧的那组随即作废）。
- **记住过的设备丢失或卖掉了**？设置 → 安全 → **忘记已记住的设备**会一次性让所有记住过的浏览器退出登录 — 每个浏览器下次登录时都会被要求输入验证码。
- **关闭它**需要当前的验证码（或一个恢复代码），因此走到一台未锁定的仪表盘前的人无法把它关掉。

## 须知

- **Home Assistant 用户在 HA 内永远不会被要求输入验证码** — 在面板打开之前，Home Assistant 已经为你完成了登录。直接地址（`:8787`）仍然需要密码 + 验证码。
- **完全被锁在外面了**？现有的**忘记密码？** 重置仍然有效，它会连同密码一起清除两步验证。与往常一样，重置还会让 Toolkit 退出你的 Lymow 账户 — 因此仅靠重置，任何人都无法接触到割草机。
- 验证码是标准的 6 位 / 30 秒类型（TOTP）。输错的验证码与输错的密码计入同一个防暴力破解锁定次数。
