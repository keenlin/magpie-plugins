# SandBase

SandBase（api.sandbase.ai）的 magpie 供应商插件。提供模型目录和账户余额卡。

[English](./README.en.md)

## 登录

API key 在 SandBase Console 的 Developer → API Keys 创建，`sk-` 开头。

插件行填入 key 后，先用 `GET /v1/account/balance` 验证，通过才由宿主保存。也可设环境变量 `SANDBASE_API_KEY`，优先于保存的 key。

key 存在 magpie 的凭证库，插件通过 `getAuth` 取用，不写盘、不记日志。

`SANDBASE_BASE_URL` 可覆盖默认地址，须为 https 源且不带路径。

## 模型

取 `GET /v1/models?type=llm`，缓存 5 分钟。模型 id 保留网关原样，含斜杠的（如 `openai/gpt-6.2-sol`）照搬。

只收聊天模型。`image` / `video` / `audio` / `embedding` 与 `type=api` 的数据 API 不进供应商列表。

## 账户卡

两个窗口：

- **余额**：USD，来自 `GET /v1/account/balance`。进度条分母为「余额 + 今日已花」，今日已花取自 `/v1/account/history`。
- **免费次数**：每日免费数据 API 调用数，来自 MCP `sandbase_account` 的 `free_api_quota`，UTC 00:00 重置。

免费次数只覆盖数据 API。模型调用按 token 从 USD 余额扣费。

## 不含

- E2B 兼容沙箱（`sandbox.sandbase.ai`）。
- `/v1/agents/*` 的会话与 MCP 连接管理。
- 任何工具注册。本插件只提供供应商与账户视图，请求由 magpie 网关发出。
