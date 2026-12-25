# opencode-keenkind-auth（KeenKind Magpie / OpenCode 供应商插件）

非官方社区插件，把 **KeenKind**（中国区 `keenkind.cn` / 国际区 `keenkind.ai`）的桌面端套餐模型接入 [magpie](https://usemagpie.ai)、OpenCode 以及支持 OpenCode/Magpie 脚本插件宿主的 **Agent2API**。

> 规范依据：官方插件开发文档 [usemagpie.ai/docs/zh/plugins](https://usemagpie.ai/docs/zh/plugins) 与官方社区仓库 [magpie-community/plugins](https://github.com/magpie-community/plugins)。已通过官方 `scripts/check.mjs` 规范检查（含 OpenCode 1.x、OpenCode 2.x 与 Magpie 三种加载方式）。

## 功能特性

- **浏览器 OAuth 登录（推荐）**：完整复刻 KeenKind 官方客户端的 PKCE 授权码流程（`client_id=app-web`、S256、本地回环 `http://127.0.0.1:<port>/oauth/callback`），支持选择中国区或国际区，支持多账号登录。
- **粘贴会话令牌 / 会话 JSON**：也可直接粘贴 `session_token`（`ki-…` 开头）或完整会话 JSON 快速测试。纯 `ki-` 令牌方式不自动续期。
- **自动续期（`auth.refresh`）**：令牌寿命到期前（默认提前 2 分钟）调用 `/api/v1/client/auth/refresh-resumable` 轮换 `access_token`、`session_token` 与 `refresh_token`；带 `Idempotency-Key` 幂等键与断点续刷（`refreshPending` / `refreshRequestId`），避免网络重试触发 `REFRESH_REPLAY`。
- **实时模型目录（`provider.models`）**：从 `/api/v1/models` 拉取当前账号可用的文本模型，自动识别上下文长度、最大输出、推理档位（`variants`）、视觉/工具调用能力、`is_free` 免费标记与价格倍率；按行内的 `native_responses` / `native_messages` 选择 Responses（`@ai-sdk/openai`）或 Anthropic（`@ai-sdk/anthropic`）协议，其余走 Chat Completions（`@ai-sdk/openai-compatible`）。
- **请求签名与必需请求头**：模型网关使用 `session_token`（`ki-…`）作为 `Authorization: Bearer`；自动附带官方客户端必需的 `Idempotency-Key`、`x-client-request-id`、`X-KeenKind-Product: desktop` 与 `X-Client-Metadata`。账号接口（`/api/v1/*`）使用 `access_token`。
- **用量卡片（`auth.usage`）**：读取 `/api/v1/client/plan-summary` 展示套餐积分与钱包可用积分。由于 KeenKind 免费模型（`is_free: true`）在钱包 0 积分时也可正常调用，积分窗口统一设为 `aside: true`（仅展示，不参与本地额度预检阻断，真实超额仍由上游状态码控制）。
- **签到（`auth.checkin`）**：按官方客户端顺序执行 `/api/v1/me/growth` → `/growth/check-in` → `/growth/claims`（`{"reward":"task:check_in"}`）。当服务端关闭成长活动（`growth.enabled=false`）时如实返回 `inactive` 并说明原因，不伪造签到成功。

## 为什么登录要用独立 OAuth 会话（重要安全说明）

KeenKind 的 `refresh_token` 是**单次轮换**的：每次刷新都会换发新 `refresh_token`，旧值立即作废（重复使用会报 `REFRESH_REPLAY` / `INVALID_SESSION`）。

因此：

- 本插件登录时会创建**属于插件自己的独立会话（独立 `session_id`）**，和桌面客户端的会话互不干扰，插件刷新令牌**不会挤掉桌面端登录**。本插件实测登录后桌面端 `client-session.json` 的令牌与过期时间保持原样。
- **不要**把桌面端 `client-session.json` 里的 `refresh_token` 直接拿去外部刷新，否则桌面客户端下次刷新会因旧 `refresh_token` 失效而掉线。
- 入口文件只导出插件函数（内部辅助函数全部在 `lib/` 子模块中，不导出到入口），符合 OpenCode 1.x、OpenCode 2.x、Magpie 与 Agent2API 的导出规则。

## 安装与使用

### 方式一：magpie 官方客户端（或 CLI）

按 [官方文档](https://usemagpie.ai/docs/zh/plugins)：

```bash
# 1. 添加插件（从本 GitHub 仓库安装）
magpie plugin add github:Alphadodog/opencode-keenkind-auth
# 也支持写缩写：magpie plugin add Alphadodog/opencode-keenkind-auth

# 2. 登录（在终端交互选择“浏览器登录 KeenKind”并选区域，或在 magpie 窗口插件页点击登录）
magpie plugin login keenkind

# 3. 测试模型与查看用量
magpie provider test keenkind
magpie quota
```

如果服务所在的 magpie 已有内置 `keenkind` 供应商 ID，Magpie 会按官方规则把插件供应商显示为 `keenkind-plugin`（此时登录与模型前缀用 `keenkind-plugin`）。OpenCode 同样支持（在 `opencode.json` 中配置 `"plugin": ["github:Alphadodog/opencode-keenkind-auth"]`（或本地文件夹路径）后执行 `opencode auth login`）。

**沙箱测试（不影响正在使用的 magpie 配置与登录态）**：

在 PowerShell 中运行：

```powershell
$tmp = Join-Path $env:TEMP ("magpie-sandbox-" + (Get-Random)); New-Item -ItemType Directory $tmp
$env:HOME = $tmp; $env:USERPROFILE = $tmp
magpie plugin add github:Alphadodog/opencode-keenkind-auth
magpie plugin login keenkind
```

在 GitHub 上架个人仓库（可选）：插件放在你自己的仓库并给仓库打上 **`magpie-plugin`** topic 即可，**不需要**向 `magpie-community/plugins` 提 PR（该仓库已不收外部新插件）。`package.json` 已内置 `magpie.name`、`magpie.summary`（中英双语）与 `magpie.icon`。

### 方式二：手动克隆源码使用

```bash
git clone https://github.com/Alphadodog/opencode-keenkind-auth.git
magpie plugin add ./opencode-keenkind-auth
magpie plugin login keenkind
```

### 方式三：Agent2API（已在 Windows 本机实测通过）

1. **安装脚本插件**（本地 `file:` 源，绕过社区目录限流）：

   请求 `POST http://127.0.0.1:3065/api/plugins/scripts/install`（Header 带 `Authorization: Bearer <Agent2API 网关 Key>`）：

   ```json
   {
     "source": "file:C:/Users/mim/.local/share/magpie-plugins/keenkind",
     "trusted": true
   }
   ```

   `trusted: true` 必填（脚本插件非系统沙箱，宿主强制要求确认信任来源）。轮询 `GET /api/plugins/startup` 直到 `scriptOperation.stage == "done"`。修改插件源码后，重新执行上面的安装请求即可原地更新（同一 `source` 会保留账号与模型启用状态）。

2. **登录账号**：
   - 面板方式：在「账号 / 登录」中选择 **KeenKind**，选「浏览器登录 KeenKind（推荐，自动续期）」→ 中国区 → 在打开的浏览器里确认授权（若浏览器未登录 keenkind.cn 网页端，需先登录网页端再点「同意授权」）。
   - API 方式（无需点面板按钮）：

     ```http
     POST http://127.0.0.1:3065/api/session/login/start
     Authorization: Bearer <网关 Key>
     Content-Type: application/json

     {"provider":"keenkind","methodIndex":0,"inputs":{"region":"china"},"mode":"external"}
     ```

     打开返回的 `url` 完成浏览器授权后，轮询 `GET /api/session/login/wait?state=<flow>` 直到 `done: true`。

3. **刷新并启用模型**：
   - 新插件首次登录不会自动进 `/v1/models`；若 Agent2API 的 `autoEnableNewModels` 为关，新发现的模型默认也是停用状态。需要手动启用要用的模型（面板「模型管理」→ 筛选 `KeenKind` → 启用；或调用接口）：

     ```http
     POST http://127.0.0.1:3065/api/models/refresh
     {"provider":"keenkind"}
     ```

     启用模型：`POST /api/models/state/batch`，body 为 `{"provider":"keenkind","enabled":true,"items":[{"id":"kimi-k3.1-pro","enabled":true}]}`（每个要启用的模型一项）。

4. **调用模型**：
   - `GET /v1/models` 里可看到 `kimi-k3.1-pro` 等裸名（未与其它供应商冲突时）及 `模型名/KeenKind`（或 `KeenKind/模型名`，取决于 `providerPrefixedModels` 格式）条目。指定带 `KeenKind` 的条目可确保路由到 KeenKind 账号而非同名模型的其它渠道。
   - 支持 `/v1/chat/completions`（流式与非流式）、`/v1/responses`、`/v1/messages`（Anthropic 格式）以及工具调用（`tools` / `tool_calls`）。
   - 用量查询：`GET /api/accounts/usage?id=<accountUid>`；手动刷新账号令牌：`POST /api/accounts/refresh` body `{"id":"<accountUid>"}`。

## 目录结构

```
package.json       # npm / Magpie 清单（magpie 字段含名称、双语简介、图标与并发上限）
index.mjs          # 完整插件钩子实现（config / auth / provider.models）
opencode.mjs       # OpenCode 1.x 与 Magpie 宿主加载入口（只导出插件函数）
opencode2.mjs      # magpie-community 官方 OpenCode 2.x 适配器（逐字节原版）
icon.svg           # 插件图标
lib/               # 内部实现模块（不由入口导出）
  constants.mjs    # 区域、端点常量、客户端元数据头构造
  http.mjs         # 信封解析、错误规范化、resumable 令牌续期
  oauth.mjs        # PKCE、本地回环 HTTP 回调接收、令牌换取与凭据粘贴解析
  models.mjs       # /api/v1/models 模型目录映射
  usage.mjs        # plan-summary 用量与 growth 签到实现
LICENSE            # MIT
```

## 许可证

MIT
