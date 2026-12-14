# SandBase

SandBase (api.sandbase.ai) as a provider in magpie and OpenCode: one key for a live LLM catalog, a USD balance with its daily free-API allowance, and tools that can discover, price and run SandBase capabilities.

## Sign-in

- **What it signs in to**: a SandBase organization, with an API key created in the SandBase Console under *Developer → API Keys* (`sk-…`).
- **How**: the plugin row asks for the key and checks it with `GET /v1/account/balance` before anything is saved. Setting `SANDBASE_API_KEY` in the environment that starts magpie also works, and wins over the saved key.
- **Where it is kept**: in magpie's own credential store, handed back through the host's `getAuth`. The plugin never writes the key to disk, never takes it as a tool argument, and never logs it.
- `SANDBASE_BASE_URL` overrides `https://api.sandbase.ai` (an https origin, no path).

## Models

`GET /v1/models?type=llm` on every catalog refresh, cached for 5 minutes. SandBase's LLM catalog is live and account-independent, so the list follows the gateway instead of a snapshot: 135 chat models at the time of writing. Image, video, audio and embedding models are not declared as providers on purpose (only chat models are listed), and data APIs are not models at all. A model's authoritative price is `sandbase_inspect` / `sandbase_model_get`, not a static table.

## Usage card

The account card shows two windows:

- **余额 / balance** — USD, from `GET /v1/account/balance`, with a bar over *balance + today's spend* (`/v1/account/history`).
- **免费次数 / free calls** — the daily free-API allowance from MCP `sandbase_account` (`free_api_quota`: `remaining/daily_limit`, resets 00:00 UTC). This allowance covers **data APIs only**; model calls are billed per token against the USD balance.

## Tools

| Tool | What it does | Billed |
| --- | --- | --- |
| `sandbase_account` | Balance plus today's free-API allowance | no |
| `sandbase_models` | List models and API capabilities (`GET /v1/models`) | no |
| `sandbase_model_get` | One model's schema, capability tags and price card | no |
| `sandbase_discover` | Natural-language catalog search with pricing (MCP gateway) | no |
| `sandbase_inspect` | Input schema, live pricing, call template | no |
| `sandbase_run` | Run a model, data API or Agent Service | yes (opt-in) |
| `sandbase_run_get` | Poll an async run's status and output | no |
| `sandbase_passthrough` | Call `/v1/api/{vendor}/{path}` directly | yes (opt-in) |
| `sandbase_chat` | OpenAI-compatible chat completions | yes (opt-in) |
| `sandbase_embedding` | Embeddings | yes (opt-in) |
| `sandbase_image` | Text to image | yes (opt-in) |
| `sandbase_history` | Recent calls with cost, tokens and latency | no |
| `sandbase_task_cost` | One task's cost and usage | no |
| `sandbase_skills` | Workspace skills or the public skill catalog | no |

## Options

`{"allowPaid": true}` (or `SANDBASE_ALLOW_PAID=true`) enables the billed tools. Discovery, pricing, balance, history, polling and publishing stay free.

## Rules

- Only `sandbase_run`, `sandbase_passthrough`, `sandbase_chat`, `sandbase_embedding` and `sandbase_image` can spend money.
- Data APIs whose pricing carries `free_quota` are free for the first `daily_limit` settled calls per organization each day, shared across those APIs and reset at 00:00 UTC; model calls always come out of the USD balance.
- An async run returns a `run_id`: poll it with `sandbase_run_get`. Running it again is a second, billed job.

## Not covered

The E2B-compatible sandbox (`sandbox.sandbase.ai`) and `/v1/agents/*` session and MCP-connection management are outside this plugin.
