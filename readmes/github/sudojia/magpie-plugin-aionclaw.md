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

### 手机验证码登录

1. 选择「手机验证码登录」。
2. 输入中国大陆手机号，点击「获取验证码」。
3. 收到短信后输入 4 位验证码并登录。

验证码发送和登录使用 AionClaw 官方接口。由于 Agent2API 3.6.8 的 JS 脚本宿主尚未向脚本插件开放原生 `type: "sms"` 表单，本插件会打开一个只监听 `127.0.0.1` 的 AionClaw 手机号登录页，交互仍是手机号、验证码和「获取验证码」按钮。

### 导入本机登录态

选择「导入本机登录态」后，插件会只读读取**网关所在电脑**上已登录的 AionClaw 客户端：

- `~/.claw-cloud/auth.json`
- Windows 上通常为 `%APPDATA%\AionClaw\aionclaw.sqlite`
- 也兼容 macOS、Linux 的常见 AionClaw 数据目录

插件不会修改客户端数据库或登录文件。若没有找到登录态，请先在网关电脑的 AionClaw 桌面客户端中登录。

### AionClaw 网页登录

插件会启动一个独立的临时 Chrome / Edge 配置目录，打开 AionClaw 官网登录页。登录成功后读取网页会话并自动关闭临时浏览器，不会复用或修改你的日常浏览器配置。

如果系统找不到 Chrome / Edge，可以设置环境变量：

```powershell
$env:AIONCLAW_BROWSER = "C:\Path\To\chrome.exe"
```

### 手动填写凭据 / 导入凭据文件

支持粘贴以下内容：

- AionClaw `access token`
- 包含 `accessToken` / `refreshToken` 的 `auth.json`
- JSON 凭据文件

如果只有访问令牌而没有 refresh token，账号仍可用于网关调用，但不会自动续期。

## 网关与模型

插件使用 OpenAI Chat Completions 兼容协议：

```text
https://api.aionclaw.com/v1
```

如果检测到 AionClaw 桌面客户端的本机 token proxy，会优先使用：

```text
http://127.0.0.1:<动态端口>/v1
```

本机 proxy 不可用时会自动回退到云端接口。可以在插件设置中关闭「优先使用 AionClaw 本机网关」。

请求会附带 AionClaw 使用的 `qy_llm_source: LOCAL` 请求头。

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
- 令牌失效、网络异常或上游错误会明确显示失败原因。

积分总览仍会通过 `GET /point/overview` 展示。

## 安全说明

- 令牌仅保存在 Agent2API 账号凭据中。
- 插件不会把令牌写入插件目录、README 或日志。
- 手机号登录页只绑定 `127.0.0.1`，并校验随机登录状态。
- 浏览器登录使用独立临时用户目录，退出时清理。
- 导入本机登录态只读访问 AionClaw 文件，不修改客户端状态。
