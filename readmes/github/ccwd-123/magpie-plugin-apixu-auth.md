# magpie-apixu-auth

> Magpie 插件（OpenCode provider plugin）：把 **API福利站（apixu.online）** 账号接进 [Magpie](https://usemagpie.ai)，用账号里的模型额度、看余额与签到进度、每个北京日自动签到。

## 功能

| 能力 | 站点接口 | 说明 |
| --- | --- | --- |
| 浏览器网页登录 | `https://apixu.online/login` | 拉起临时 Chrome/Edge 窗口，在真实登录页登录，CDP 读取 `localStorage` 会话后自动关闭窗口 |
| 模型对话 | `https://apixu.online/v1`（OpenAI 兼容） | 用账号的 API Key（`sk-…`）动态拉 `/v1/models` 并转发对话 |
| 余额 / 签到进度 | `GET /checkin/api/status`、`GET /api/v1/auth/me` | 额度卡片显示 `$余额` 与「每日签到 今日已签到 +$3.00 · 连续 1 天 · 明日 +$6.00」 |
| 每日自动签到 | `GET /checkin/api/status` → `POST /checkin/api/claim` | 已签到直接返回「今日已签到」；未签到才领取，成功后记下金额与连签天数 |
| 自动续期 | `POST /api/v1/auth/refresh` | 有 `refresh_token` 的账号到期前 1 小时自动换新（令牌轮换并保存） |

登录状态过期（401）时，额度卡、模型列表、签到都会带 `signIn: "expired"`，Magpie 会提示该账号重新登录。

## 安装

把这个目录放进 Magpie 的文件目录（例如 `D:\magpie\magpie-apixu-auth`），然后：

```powershell
magpie plugin add "D:\magpie\magpie-apixu-auth"
```

或填写本仓库地址：

```powershell
magpie plugin add github:ccwd-123/magpie-plugin-apixu-auth
```

插件是本地文件夹安装（Magpie 直接引用这个目录），**安装后不要删或移动这个文件夹**。

## 登录方式

### 1. 浏览器网页登录（推荐，自动续期 + 自动签到）

1. 用一个**独立的临时配置目录**拉起本机的 Chrome / Edge（找不到 Chrome 就用 Edge，也可用环境变量 `APIXU_BROWSER` 指定浏览器路径），打开 `https://apixu.online/login`。不会动你日常浏览器的登录状态和配置。
2. 在弹出的窗口里像平时一样登录（邮箱密码、邮箱验证码等都可以）。
3. 登录成功后，插件通过本地回环的 Chrome 调试端口（CDP）读取窗口里的 `localStorage`：`auth_token`、`refresh_token`、`auth_user`、`token_expires_at`。
4. 用 `auth_token` 读账号信息并准备模型用的 API Key：优先复用账号下「已启用且已绑定分组」的密钥（名字带 Magpie 的优先）；没有就自动新建一把名为 `Magpie` 的密钥并绑定分组——默认选 **0.097x 的「gpt稳定版」分组**（按倍率 0.097 匹配，找不到才退回名字带「稳定版」或第一个可用分组）。
5. 立即关闭临时浏览器窗口并删除它的配置目录；只保存令牌和 API Key，**不保存密码**。

之后由 `refresh_token` 自动续期：令牌默认 24 小时有效，到期前 1 小时 magpie 调 `/api/v1/auth/refresh` 换新并保存新的 `refresh_token`。

> 同一个站点可以登录很多个账号：每登录一次就多一个账号（按邮箱区分），额度、签到、模型各自独立。

### 2. 粘贴 API Key + 访问令牌（备用，不自动续期）

- API Key：站点「API 密钥」页复制（`sk-…`）。
- 访问令牌：浏览器 F12 → Application → Local Storage → `https://apixu.online` → `auth_token`（一段 JWT）。
- 该令牌约 24 小时过期且不会自动续期，到期后需要重新粘贴；长期用请用方式 1。

## 自动签到

- 插件声明了 `auth.checkin`，Magpie 会把该供应商识别为「可签到」。
- 在 Magpie 设置里确认 **API福利站 → 每日签到** 是打开的（`settings.json` 的 `pluginCheckins.apixu` 为 `true`）。
- Magpie 每个北京日为每个已登录账号调用一次；已签到不会重复领。

## 目录结构

```
magpie-apixu-auth/
├─ index.mjs       # 插件本体：供应商配置、登录方法、模型、用量、签到、续期
├─ browser.mjs     # 浏览器网页登录：临时配置启动浏览器 + CDP 读取 localStorage
├─ package.json    # magpie 插件元数据（名称、图标、简介）
└─ README.md
```

## 说明

- 站点新建的 API Key 必须绑定分组（`group_id`）才能用，否则 `/v1/models` 返回 403「API Key is not assigned to any group」。自动新建时会自动绑定分组（默认 0.097x 的 gpt稳定版）。
- 登录窗口 5 分钟内没完成登录会超时失败，重新点一次登录即可。
- 模型单价、分组倍率由站点决定，本插件不计算费用；`$余额` 来自账号本身。
- 「粘贴 API Key + 访问令牌」方式的访问令牌以明文存在 `~/.config/magpie/plugin-auth.json`（仅当前用户可读），与 Magpie 其他插件一致。

## License

MIT
