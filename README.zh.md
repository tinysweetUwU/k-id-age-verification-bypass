# k-ID Age Verification Bypass

[![Support](https://img.shields.io/discord/1557983883704795217?style=for-the-badge&logo=discord&logoColor=white&label=Support&color=5865F2)](https://discord.gg/wkwsthag5D)
[![Status](https://img.shields.io/badge/Status-Working-success?style=for-the-badge)](https://discord.gg/wkwsthag5D)

> Discord 机器人自动帮你完成 **k-ID Age Verification**。

**语言:** [English](README.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Español](README.es.md)

<a href="https://ko-fi.com/tinysweet"><img src="https://storage.ko-fi.com/cdn/kofi2.png?v=3" width="145" alt="Support me on Ko-fi"></a>

---

### 快速开始

1. 加入支持服务器 → [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)
2. 获取密钥（购买或参与抽奖）
3. 使用脚本生成验证链接
4. 进入命令频道运行命令
5. 机器人回复 **Success** → 检查你的账号

### 联系与密钥

- 联系方式：**`tinysweet._.`**
- 购买密钥：加入服务器后私信 `tinysweet._.`
- 免费密钥：参加服务器内的抽奖活动

**支持服务器：** [https://discord.gg/wkwsthag5D](https://discord.gg/wkwsthag5D)  
**命令频道：** [点击打开](https://discord.com/channels/1557983883704795217/1558457990259155034)

### 可用套餐

| 套餐       | 详情                     |
|------------|--------------------------|
| `trial`    | 24 小时（限时）          |
| `1 day`    | 1 天                     |
| `7 day`    | 7 天                     |
| `30 day`   | 30 天                    |
| `lifetime` | 永久有效                 |

> 所有套餐与详情请查看网站：[https://tizenteam.xyz](https://tizenteam.xyz)

> 目前支持 **Credit Card**、**AgeKey** 和 **ID Scan**。  
> 使用 **ID Scan** 时，生成链接前请在面板 **Locale** 中选择 **Vietnamese (`vi`)**。  
> 使用 **Credit Card** 和 **AgeKey** 时，保持 **Locale** 为 **Default (no override)**。  
> 其他方法会返回 `Unsupported method`。

### 使用要求

- Discord 网页版：[discord.com/app](https://discord.com/app)
- Chromium 浏览器（Chrome / Edge / Brave）— Firefox 也可以
- 控制台（F12）

### 使用方法

**步骤 1 – 生成链接**

1. 在浏览器中打开 Discord 并登录需要验证的账号
2. 按 **F12** → 打开 **Console** 标签
3. 输入 `allow pasting` 并回车
4. 粘贴**完整脚本**（见 [English README](README.md) 底部）并回车
5. 点击浮动图标 → 打开面板
6. 选择验证方式：
   - **ID Scan**：生成链接前将 **Locale** 设为 **Vietnamese (`vi`)**
   - **Credit Card** / **AgeKey**：保持 **Locale** 为 **Default (no override)**
7. 点击 **Generate verification link**
8. 链接会自动复制。如果没有，点击 **Copy**

![Generate verification link](panel%20generate%20link.png)

**步骤 2 – 兑换密钥**（如果已经兑换过可跳过）

进入命令频道：  
👉 [https://discord.com/channels/1557983883704795217/1558457990259155034](https://discord.com/channels/1557983883704795217/1558457990259155034)

> 如果你已经有密钥并且已经运行过 `/redeem`，请跳过此步骤。

运行命令：

```
/redeem key:你的密钥
```

> 将 `你的密钥` 替换为你实际收到的密钥。

![Redeem key](redeem%20key.png)

**步骤 3 – 验证链接**

在同一频道运行：

```
/verify link:https://family.k-id.com/verify?token=...
```

![Verify link](verify%20link.png)

**步骤 4 – 成功**

机器人会回复成功消息：

![Success](success.png)

### 视频教程

[![完整分步视频教程](https://img.youtube.com/vi/c6zHyAJZEvM/maxresdefault.jpg)](https://www.youtube.com/watch?v=c6zHyAJZEvM)

> 观看完整分步教程: [https://www.youtube.com/watch?v=c6zHyAJZEvM](https://www.youtube.com/watch?v=c6zHyAJZEvM)

### 验证方式

| Method ID | 名称         | Vendor | 提供商           | 机器人支持 |
|-----------|--------------|--------|------------------|------------|
| 5         | Credit Card  | 1      | Provided by k-ID | 支持（默认 locale） |
| 3         | Video Selfie | 1      | Provided by k-ID | 不支持 |
| 1         | ID Scan      | 1      | Provided by k-ID | 支持（生成前选 **Vietnamese (`vi`)**） |
| 10        | AgeKey       | 1      | Provided by k-ID | 支持（默认 locale） |

套餐与详情：[https://tizenteam.xyz](https://tizenteam.xyz)

### 故障排除

| 问题                                 | 解决方法                                                                |
|--------------------------------------|-------------------------------------------------------------------------|
| Verification module unavailable      | 刷新页面并重新运行脚本                                                  |
| Request timed out after 20 seconds   | Discord API 较慢或被阻止。检查 Network 标签                             |
| 控制台阻止粘贴                       | 先输入 `allow pasting`                                                  |
| 图标不出现                           | 脚本可能报错。检查控制台错误信息                                        |
| 链接可以打开但验证失败               | 链接与会话绑定。请从需要验证的同一账号生成                              |
| 机器人提示 "No active key"           | 先运行 `/redeem`，或向 `tinysweet._.` 索取密钥                          |
| 机器人提示 "Link expired"            | 生成新链接后再次 `/verify`                                              |

> 完整脚本请查看 [English README](README.md) 底部。

### 免责声明

本项目为独立社区工具，**与 Discord、k-ID、Stripe、Veratad 或任何其他服务商均无关联、背书或合作关系**。所有名称、标志与商标均归各自权利人所有。

本内容按**原样**提供，不附带任何形式的保证。使用者需自行遵守所使用服务的相关条款与规则。

### DMCA 通知与下架

免责声明用于说明权属与非关联关系，**不是** DMCA 通知。根据 17 U.S.C. § 512(c)(3)，版权权利人或其授权代理人需发送书面下架通知，要求移除涉嫌侵权的内容。

如需对本仓库提交下架请求，请在 Discord 联系 **`tinysweet._.`** 并附上：

- 您本人或授权代理人的签名或电子签名
- 被指受版权保护的作品信息
- 本仓库中涉嫌侵权文件的准确位置
- 您的联系方式
- 善意声明，说明相关使用未获授权
- 准确性声明，并说明您有权代表权利人行事

有效请求将尽快得到核查与处理。

```
