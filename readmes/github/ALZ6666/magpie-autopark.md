# autopark — 余额不足自动关供应商

当某个供应商的模型返回**余额不足 / 额度不足**，并且这个供应商下面**没有其它可用模型**时，自动把这个供应商**关掉**（magpie 里的 off），这样路由就不会再反复去试它、也不会在日志里刷一堆失败。

装法跟其它 magpie 插件一样：

```sh
# 从 GitHub 安装
magpie plugin add github:ALZ6666/magpie-autopark

# 或者本地目录安装
magpie plugin add /path/to/magpie-autopark
```

> 它是一个 magpie **gateway hook**（`magpie.hooks`），跑在 magpie 自己的 Bun 宿主里，不需要 node_modules、不需要构建。

## 它怎么判断

触发信号有两路，按可靠性排序：

1. **`rests.json`**（主）— magpie 自己写的「因余额/额度不足而休息」记录。一个 key 供应商（URL + API key 型）的余额是全账号共享的，它一旦因为 credit/quota 休息，就等于它下面所有模型都不可用了 → 命中你的条件，直接关。这是最准的，不依赖解析报错文本。
2. **`usage.jsonl`**（兜底）— relay 类供应商有时不写 rests.json，就扫新增行的 `err`/`error`，以及成功行里 `fallback` 字段（magpie 倒换到别家成功时，失败那家的报错就在这里）的余额关键词。

匹配余额的关键词（可在 options 里改）：`余额不足`、`额度不足`、`insufficient`、`out of credit`、`out of balance`、`payment required`、`余额`、`额度`、`credit.*(exhaust|0|empty)`、`quota.*(exhaust|insufficient)`，以及 HTTP **402** 直接判定。纯限流（`rate limit` / `rpm` / `tpm`）排除，不会误关。

## 余额恢复（签到到账 / 窗口重置）后自动重新打开

magpie 会周期性重读每个供应商的余额；**窗口重置或签到到账**时，它会把 `rests.json` 里那条休息记录删掉。插件盯着这个信号：我们关掉的供应商，一旦不再出现在 `rests.json` 里，就调 `provider/on` 自动重新打开——签到拿回的额度能立刻用上。

- 只动**我们自己关过**的供应商（有 `autopark-state.json` 记录），不会误开你**手动**关掉的。
- 重新打开后记录清除；它若再次欠费，会被重新检测并关闭。
- 关掉这个行为：`magpie plugin options autopark '{"recover": false}'`（那关掉就是永久的，得手动开）。

## 只关 key 供应商，默认不关订阅

默认 `disableKeyProviders: true`、`disableSubscriptions: false`：

- **key 供应商**（API key + URL 型，如 SiliconFlow、各种 relay、自建反代）：余额全账号共享，没别的模型可用 → 自动关。✅
- **订阅账号**（Claude/Codex/WorkBuddy 等浏览器登录的多账号）：一个账号没额度了，magpie 本来就会自动切到同供应商的其它账号，不该整个关掉。默认不动。想关就把 `disableSubscriptions` 设为 `true`。

## 第一次装是干跑（dryRun）

装好后**默认 `dryRun: true`**：它只会在日志里打印「会关闭 XX 供应商」，**不会真的关**。先看一两天日志确认判断准确，再关掉干跑：

```sh
magpie plugin options autopark '{"dryRun": false}'
```

查看它关掉了哪些供应商（记录在 `~/.config/magpie/autopark-state.json`）：

```sh
cat ~/.config/magpie/autopark-state.json
```

## 需要一个 admin gateway key

真正关供应商要调 magpie 的管理 API（`POST /v1/magpie/admin/provider/off`），需要一个带 admin 权限的 gateway key。插件会自己从 `caller-keys.json` 找第一个 `admin: local` 的 key。没有的话建一个：

```sh
magpie gateway-key add autopark
magpie gateway-key admin <上面返回的 id> local
```

注意：magpie 默认给 agents 用的那个「Magpie」共享 key 不能设 admin（它是 sharing key），要单独建。`local` 表示只能从本机调用，本插件就在本机跑，够用。

## 选项

`magpie plugin options autopark '<json>'` 改：

| 字段 | 默认 | 说明 |
|---|---|---|
| `enabled` | `true` | 总开关 |
| `dryRun` | `true` | 只打印不关 |
| `disableKeyProviders` | `true` | 管 key 供应商 |
| `disableSubscriptions` | `false` | 管订阅账号（多账号） |
| `recover` | `true` | rests 记录消失（余额恢复/签到到账）后自动重开我们关过的 |
| `patterns` | 见上 | 余额关键词（正则） |
| `excludePatterns` | 限流词 | 命中就排除 |
| `matchStatuses` | `[402]` | 这些状态码直接判定 |
| `matchAny4xx` | `true` | 4xx 且文本带余额词也判定 |
| `providers` | `[]` | 白名单（空=全部） |
| `except` | `[]` | 黑名单，永不关这些 |

---

## English

**autopark** is a [magpie](https://usemagpie.ai) gateway hook. When a provider's models answer *insufficient balance* or *out of quota* and it has nothing else to serve, it switches that provider **off**, so routing stops retrying it. When magpie later reads the balance as back — a daily check-in grant, a renewed window, a top-up — it switches it **back on** by itself.

- Key providers (API key + URL) are managed by default; multi-account subscriptions are left to magpie's own account switching.
- Only providers this hook switched off are ever reopened; the ones you turned off yourself are never touched.
- `dryRun` is on by default: it logs and switches nothing until you turn it off.
- Needs a gateway key with `admin: local` to call the management API; the hook finds the first one in `caller-keys.json`.

Install: `magpie plugin add github:ALZ6666/magpie-autopark` — or, once listed, `magpie plugin add @magpie-community/gateway-autopark`.
