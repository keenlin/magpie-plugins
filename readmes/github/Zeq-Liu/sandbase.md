# SandBase

把 SandBase（api.sandbase.ai）接成 magpie / Agent2API 的供应商：一个 key，拿到实时模型目录、账户余额和 14 个工具。

English: [README.en.md](./README.en.md)

## 它到底做什么

装上并登录后有三块能力：

1. **供应商**。`GET /v1/models?type=llm` 拉到的聊天模型，会以 `sandbase/<模型名>` 出现在 magpie 的模型列表里，agent 直接这么调用即可。目录每 5 分钟更新一次，不是写死的快照。
2. **账号卡**。两张窗口：USD 余额（带进度条）、每日免费数据 API 次数。
3. **14 个工具**。目录检索、查价、执行、轮询、chat、向量、生图、历史、技能。

## 登录

- **登录什么**：SandBase 组织的 API key，在 Console 的 *Developer → API Keys* 创建，`sk-` 开头。
- **怎么登**：插件行会问要 key，插件先用 `GET /v1/account/balance` 验证，通过了才交给宿主保存。也可以设环境变量 `SANDBASE_API_KEY`，环境变量优先。
- **存在哪**：magpie 自己的凭证库，通过 `getAuth` 取回。插件不写盘、不当工具参数接收、不打印。
- `SANDBASE_BASE_URL` 可覆盖默认地址（必须是 https 源，不带路径）。

## 模型

跟着网关走，不是固定表。当前聊天模型约 135 个；`image` / `video` / `audio` / `embedding` 类型和 `type=api` 的数据 API 都不进 provider 列表（数据 API 本来就不是模型）。

想知道某个模型的准价，用 `sandbase_inspect` 或 `sandbase_model_get` 查实时定价，别信静态表。

## 账号卡上的两个数字

- **余额**：USD，来自 `GET /v1/account/balance`。进度条的分母是「余额 + 今日已花」，今日已花从 `/v1/account/history` 汇总。
- **免费次数**：每日免费数据 API 调用次数，来自 MCP `sandbase_account` 的 `free_api_quota`（`remaining/daily_limit`，UTC 00:00 重置）。

⚠️ 这两者用途不同：免费次数**只抵数据 API**。模型调用按 token 从 USD 余额里扣，一分免费额度也用不上。

## 工具

| 工具 | 作用 | 计费 |
| --- | --- | --- |
| `sandbase_account` | 余额 + 今日免费额度 | 否 |
| `sandbase_models` | 列出模型与 API 能力 | 否 |
| `sandbase_model_get` | 单个模型的 schema、能力、价格卡 | 否 |
| `sandbase_discover` | 自然语言检索目录，带价格 | 否 |
| `sandbase_inspect` | 入参 schema、实时价格、调用模板 | 否 |
| `sandbase_run` | 执行模型 / 数据 API / Agent Service | **是** |
| `sandbase_run_get` | 轮询异步任务 | 否 |
| `sandbase_passthrough` | 直连 `/v1/api/{vendor}/{path}` | **是** |
| `sandbase_chat` | OpenAI 兼容 chat completions | **是** |
| `sandbase_embedding` | 文本向量 | **是** |
| `sandbase_image` | 文生图 | **是** |
| `sandbase_history` | 最近调用的费用、token、耗时 | 否 |
| `sandbase_task_cost` | 单个任务的费用与用量 | 否 |
| `sandbase_skills` | 工作区 Skills 或公开目录 | 否 |

## 开关

`allowPaid` 默认 `false`。要花钱的只有上面标 **是** 的五个工具，打开方式：插件选项写 `{"allowPaid": true}`，或设 `SANDBASE_ALLOW_PAID=true`。

发现、查价、余额、历史、轮询、技能查询永远免费。

## 三条注意

1. 只有那五个工具会花钱。
2. 带 `free_quota` 的数据 API，每个组织每天前 `daily_limit` 次免费，共享、UTC 零点重置；模型调用始终从 USD 余额扣。
3. 异步任务拿到 `run_id` 后用 `sandbase_run_get` 轮询。再跑一次 `sandbase_run` 是新的计费。

## 不包含

E2B 兼容沙箱（`sandbox.sandbase.ai`）和 `/v1/agents/*` 的会话、MCP 连接管理不在这个插件里。
