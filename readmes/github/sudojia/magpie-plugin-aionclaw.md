# AionClaw Magpie / Agent2API 插件

适用于 [AionClaw](https://cloud.aionclaw.cn/) 的独立 Magpie / Agent2API 提供商插件。

## 安装

在 Agent2API 的插件搜索中搜索 **AionClaw**，或使用 GitHub 仓库地址安装：

```text
sudojia/magpie-plugin-aionclaw
```

也可以直接填写：

```text
https://github.com/sudojia/magpie-plugin-aionclaw
```

安装后到「账号」页面添加 AionClaw 账号。

## 登录方式

### AionClaw 网页登录（推荐）

1. 选择「AionClaw 网页登录」。
2. 插件会在网关电脑上启动一个独立的临时 Chrome / Edge 配置目录并打开 AionClaw 官方登录页。
3. 在官方页面按其提供的方式完成登录；插件不接管验证码。
4. 插件读取登录会话、校验账号并自动关闭临时浏览器。

插件不会复用或修改你的日常浏览器配置。如果系统找不到 Chrome / Edge，可以设置环境变量：

```powershell
$env:AIONCLAW_BROWSER = "C:\Path\To\chrome.exe"
```

### 导入本机登录态

选择「导入本机登录态」后，插件会只读读取**网关所在电脑**上已登录的 AionClaw 客户端：

- `~/.claw-cloud/auth.json`
- Windows 上通常为 `%APPDATA%\AionClaw\aionclaw.sqlite`
- 也兼容 macOS、Linux 的常见 AionClaw 数据目录

插件只接受与 AionClaw API 来源匹配的客户端凭据，不会修改客户端数据库或登录文件。若没有找到登录态，请先在网关电脑的 AionClaw 桌面客户端中登录，或改用网页登录。

### 手动填写凭据 / 导入凭据文件

支持粘贴以下内容：

- AionClaw `access token`
- 包含 `accessToken` / `token` 的 `auth.json`
- JSON 凭据文件

AionClaw 当前签发的是单枚 30 天 JWT，没有公开的 refresh-token 续期接口；令牌过期后请重新登录或重新导入客户端登录态。插件不会尝试调用不存在的刷新接口。

## 网关与模型

插件使用 OpenAI Chat Completions 兼容协议：

```text
https://api.aionclaw.com/v1
```

如果检测到 AionClaw 桌面客户端的本机 token proxy，并且本机客户端保存的访问令牌与当前账号完全一致，会使用：

```text
http://127.0.0.1:<动态端口>/v1
```

本机网关不匹配、不可用或返回网关错误时会自动回退到云端接口。可以在插件设置中关闭「使用 AionClaw 本机网关（同账号）」。这样可以避免把网页登录或其他账号的请求误算到桌面客户端账号上。

请求会附带 AionClaw 使用的 `qy_llm_source: LOCAL` 请求头。模型目录优先读取账号可用的 `/v1/models`；若接口暂时不可用，会读取 AionClaw 公开的内置模型目录作为兜底。

## 积分与用量

账号页会读取 AionClaw 的积分概览：

```http
GET https://api.aionclaw.com/point/overview
Authorization: Bearer <token>
```

### 每日免费积分

插件在 Agent2API 的签到中心调用 AionClaw 官方 `POST /point/dailyFree` 接口：

- 接口返回 `received: true` 时显示为已领取，并展示本次发放的积分数；
- 接口返回 `received: false` 时显示为今日已领取；
- 令牌失效、网络异常或上游错误会明确显示失败原因；AionClaw 令牌有效期约 30 天，过期后需要重新登录。

积分总览仍会通过 `GET /point/overview` 展示。

## 安全说明

- 令牌仅保存在 Agent2API 账号凭据中。
- 插件不会把令牌写入插件目录、README 或日志。
- 网页登录使用独立临时浏览器目录，退出时清理。
- 导入本机登录态只读访问 AionClaw 文件，不修改客户端状态。
