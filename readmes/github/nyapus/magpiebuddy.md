# opencode-codebuddy-auth

把 `iJetLi/deepseek-harness-codearts` 的 **CodeBuddy 渠道**（腾讯 CodeBuddy IDE 订阅）移植成的 magpie / OpenCode 供应商插件。插件结构参考了 `magpie-community/opencode-workbuddy-auth`。

- 插件提供方（provider）：`codebuddy`
- 上游地址：`https://copilot.tencent.com`
- 接口协议：OpenAI Chat Completions（`@ai-sdk/openai-compatible`）
- 无运行时依赖，单文件 `index.mjs`

## 支持的能力

| 能力 | 说明 |
| --- | --- |
| 浏览器登录 | `external-link-v2` 轮询登录：`POST /v2/plugin/auth/state` → 打开 `authUrl` → 轮询 `/v2/plugin/auth/token` 与 `/v2/plugin/login/account`，自动识别企业/团队账号 |
| 登录续期 | `POST /v2/plugin/auth/token/refresh`，请求头带 `X-Refresh-Token`、`X-Auth-Refresh-Source: ide-main`；`rotating: true`，提前 5 分钟续期；401 时自动续期并重试一次 |
| 模型发现 | `/console/enterprises/<enterpriseId 或 personal>/models` + `/v3/config` 合并，过滤 `auto`、内部/补全/画图/短输出模型，解析上下文、图片、推理档位、积分倍率与限时促销 |
| 对话转发 | `POST /v2/chat/completions`，补齐 `X-Domain`、`X-Product: CodeBuddy`、`X-Product-Code: codebuddy`、`X-Agent-Purpose: conversation`、`X-IDE-Name/Type/Version`、`X-Conversation-ID`、`X-Conversation-Request-ID`、`X-Conversation-Message-ID`、企业头 |
| 积分余额 | `POST /v2/billing/meter/get-user-resource`，汇总有效资源包的 `CycleCapacityRemainPrecise` |
| 每日签到 | `POST /v2/billing/meter/checkin-activity-status` + `/daily-checkin`；区分 `claimed / done / inactive / failed`，不会把「已签到记录写入失败」误判成已领取 |
| 企业账号 | 支持 `enterpriseId` 请求头、企业模型 scope，以及 `<企业>.sso.copilot.tencent.com` 等云端企业域名切换 |
| 默认模型 | 内置 16 个兜底模型（Hy4 preview、Hy3、DeepSeek-V4、GLM-5.x、Kimi、MiniMax 等），拉取失败时仍可用 |

## 安装

### 本地文件夹（开发调试）

```sh
magpie plugin add ./magpie-codebuddy-plugin
magpie plugin
magpie plugin login codebuddy
magpie provider test codebuddy
```

login 会打印 `https://copilot.tencent.com/login?platform=ide&state=…`，在浏览器里登录 CodeBuddy 后自动完成。

### 从 GitHub / npm

```sh
magpie plugin add github:<owner>/<repo>
# 或发布到 npm 后
magpie plugin add npm:opencode-codebuddy-auth
```

## 在 magpie 里的使用

登录成功后，模型列表会出现 `codebuddy/<model>`，例如 `codebuddy/deepseek-v4.1-flash`：

```sh
magpie ls
magpie opencode codebuddy/deepseek-v4.1-flash
```

CodeBuddy 拥有独立额度：在 magpie 的供应商设置里可看到「积分」余额窗口和每日签到按钮。

## 目录结构

```
magpie-codebuddy-plugin/
├── package.json      # 插件元数据（magpie.name/summary、keywords 含 magpie-plugin）
├── index.mjs         # 插件实现（config / auth / provider / chat.headers）
├── index.test.mjs    # 21 个 bun test 用例
└── README.md
```

## 测试

```sh
cd magpie-codebuddy-plugin
bun test
```

当前 21 个用例全部通过，覆盖：配置声明、token/账号解析、模型过滤与合并、促销时段、登录轮询、续期、401 重试、企业域名改写、余额汇总、签到状态分类。

真实 magpie v0.1.7984 沙箱验证：

```
✓ added ./magpie-codebuddy-plugin
loaded:  provides ["codebuddy"], files: [".../index.mjs"]
magpie plugin login codebuddy --no-open
→ 打印真实登录链接 https://copilot.tencent.com/login?platform=ide&state=…
```

## 来源与差异说明

- 登录、刷新、请求头、模型解析、积分与签到逻辑来自 `deepseek-harness-codearts` 的 `src/buddy-oauth.ts`、`src/buddy-adapter.ts`、`src/buddy.ts`、`src/credits.ts`、`src/product.ts`。
- 插件外壳、401 续期重试、模型展示字段（`rate`/`rateWas`/`free`/`variants`）、`same` 账号判重参考 `magpie-community/opencode-workbuddy-auth`。

未移植的部分（如需可继续加）：

1. 桌面端凭据导入、API Key 登录方式（deepseek-harness 的 CodeBuddy 渠道只做浏览器登录）。
2. WorkBuddy 插件里的系统提示词改写、工具 schema 兼容、语音（TTS/ASR）等适配逻辑；当前对话请求体原样转发。
3. 企业自定义模型端点 `/console/enterprises/<id>/config/models` 的合并（目前用企业 scope 的 `/models` + `/v3/config`）。
4. 长期签到任务、旅行/盲盒等成长活动接口（`buddy-growth.ts` 中的活动接口）。