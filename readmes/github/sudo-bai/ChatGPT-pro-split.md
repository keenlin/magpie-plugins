# ChatGPT pro split

chatgpt订阅额度切分

[在 Magpie 中打开](https://usemagpie.ai/p/github/sudo-bai/ChatGPT-pro-split) · [下载发布包](https://github.com/sudo-bai/ChatGPT-pro-split/releases/latest) · [查看窄屏面板](docs/panel-mobile.png) · [反馈问题](https://github.com/sudo-bai/ChatGPT-pro-split/issues)

把同一账号的周额度分给自己的两个本地客户端。新一周从零用量开始时，Key A、Key B 各有整周的 **50%**。每笔请求结算后，达到上限的 Key 再发模型请求会得到 **HTTP 429**。另一把 Key 在自己和账号都还有余额时继续使用。两把 Key 不互借余额，也没有本地五小时滚动窗口。为分清每笔消耗，请求串行进行，连续短请求通常需要等待约 30 秒。

**精度边界**　插件能按已确认的账本拦截下一笔请求。Magpie 提供的是账号级已用百分比，无法在请求前得知它会消耗多少。最后一笔可能超过上限，取整和上报延迟也会影响归属。首次启用时如果本周已经用了 20%，两把 Key 各分得整周的 40%。

**使用范围**　[OpenAI 的 Pro 套餐说明](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers)列明 Pro 100 的 ChatGPT 和 Codex 共享周额度，没有五小时上限。[模型和功能仍可能有各自限制](https://help.openai.com/en/articles/20001516-managing-usage-with-gpt-6-astra-in-chatgpt-and-codex)。[个人账号限本人使用](https://help.openai.com/en/articles/10471989-openai-account-sharing-policy)，[使用条款](https://openai.com/policies/terms-of-use/)禁止把账号提供给他人。两把本地 Key 不产生额外席位或 OpenAI API 额度。多人使用请分别使用自己的账号或获授权的独立席位。

## 三步启用

适用于支持 `magpie.page.service`、账号列表和额度刷新接口的 [Magpie](https://github.com/yetone/magpie/blob/v0.1.7906/README.zh-CN.md)。宿主使用 Magpie 管理的 Bun。管理命令用 Node.js 22.13+ 或 Bun 1.5.0，均需支持 `node:sqlite`。无需 `npm install`。下方命令使用 Bash。

### 1. 安装插件

**从旧版本升级**　v1.0.2 更改了插件名称和仓库地址。先等待请求结算，在 Magpie 的已安装插件页移除旧条目，然后用新地址安装。保留原来的 `weekly-split/` 账本目录，沿用原有的 A、B 两把 Key，跳过 `init`，在新插件目录运行 `node cli.mjs status` 核对用量。

先在 Magpie 中启用自己的 Codex 账号，确认额度页能显示本周用量及重置时间。插件使用现有登录和模型列表，无需另行登录或向插件提供 OpenAI 密码。**以下两种安装方式任选其一**，不要重复安装。

**从 GitHub 安装**　点击[插件详情](https://usemagpie.ai/p/github/sudo-bai/ChatGPT-pro-split)后选择安装，或用 CLI 运行下面的命令。默认安装仓库当前版本。

```bash
magpie plugin add github:sudo-bai/ChatGPT-pro-split
magpie plugin list
```

安装完成后进入插件目录。以下命令适用于默认布局和绝对路径的 `XDG_CONFIG_HOME`。如果用便携版，请进入其配置目录下的 `plugins/node_modules/chatgpt-pro-split`，并按下方“路径与端口”指定账本位置。

```bash
cd "${XDG_CONFIG_HOME:-$HOME/.config}/magpie/plugins/node_modules/chatgpt-pro-split"
```

**从本地目录安装**　从 [Releases](https://github.com/sudo-bai/ChatGPT-pro-split/releases) 下载 `chatgpt-pro-split-1.0.2.zip` 及 `SHA256SUMS`。在下载目录运行以下命令。Magpie 会登记这个目录，安装完成后请保留其路径。

```bash
sha256sum --check SHA256SUMS &&
  unzip chatgpt-pro-split-1.0.2.zip &&
  cd chatgpt-pro-split &&
  magpie plugin add "$PWD" &&
  magpie plugin list
```

列表应显示插件已启用和 `ChatGPT pro split` 页面。如果 Magpie 尚未运行，在另一个终端运行 `magpie serve` 并保持运行。已运行桌面端或 `magpie web` 时，使用现有实例即可。首次安装后服务未出现，可在没有进行中请求时重启 Magpie。

### 2. 选择账号并生成本地 Key

以下命令都在插件目录中运行。先查看列表，确认有启用的 `codex/…` 账号。

```bash
node cli.mjs accounts
```

只有一个已启用账号时，运行一次初始化，然后同步。初始化会把两把新 Key 打印到当前终端，仅显示一次，请立即保存在自己的密码管理器中。不要在录屏、共享终端或 CI 日志中运行。

```bash
node cli.mjs init
node cli.mjs sync
```

有多个账号时，用下列命令替换上面的 `init` 和 `sync`。输入 `accounts` 列出的邮箱或完整的 `codex/<ID>`。同名的本机账号若无法唯一对应额度卡片，插件会拒绝绑定。

```bash
read -r -p '要绑定的邮箱或 codex/<ID> ' account
node cli.mjs init --account "$account"
node cli.mjs sync
unset account
```

`init` 只写本地账本。首次成功同步或首次成功读取周额度时，账本锁定账号身份。选错账号但还未绑定时可用下文的 `select` 命令更正。已绑定时无法切换账号，避免用换账号的方式重分本周额度。`sync` 读取额度，不发起模型请求。没有额外用量的新周应显示 A、B 各剩 50%。

### 3. 设置客户端

| 设置项 | 值 |
| --- | --- |
| Base URL | `http://127.0.0.1:3489/v1` |
| API Key | 初始化时显示的 A 或 B，前缀为 `sk-ws-` |
| 模型 | 选择 `GET /v1/models` 返回的一个 `codex/…` ID |
| 只读面板 | [浏览器打开账本](http://127.0.0.1:3489/) 或 Magpie 侧栏里的“ChatGPT pro split” |

**以侧栏面板底部显示的实际地址为准。** 默认端口为 `3489`。当两个插件默认端口相同时，Magpie 可能自动调配空闲端口。默认的 `3425` 是 Magpie 原网关。这个插件只处理经过新入口的请求。ChatGPT 官方网页、其他设备、Magpie 原入口、其他插件和自动预热仍可能消耗同一份周额度。不要向不受信任的客户端提供原网关或其凭据。

![示例账本，A 剩余整周的 20%，B 剩余 38%，合计剩余 58%](docs/panel-desktop.png)

上图使用模拟用量。所有百分比均以整周为 100%。

以下命令只查额度和模型。用 Bash 的隐藏输入读取本地 Key，经标准输入交给 curl，避免把明文写进命令历史或 curl 参数。若 `curl` 启用了全局代理，`--noproxy '*'` 仍会让这次查询直连本机。

```bash
read -r -s -p '输入本地 Key ' split_key
printf '\n'
weekly_split_request() {
  printf 'Authorization: Bearer %s\n' "$split_key" |
    curl --noproxy '*' --silent --show-error --header @- "$@"
  printf '\n'
}
weekly_split_request http://127.0.0.1:3489/v1/quota
weekly_split_request http://127.0.0.1:3489/v1/models
```

例如，A 已使用整周 12%，其上限为 50%，查询会得到类似以下的 JSON。`reset_at` 和 `read_at` 都是 UTC 时间，面板使用浏览器本地时区。

```json
{
  "key": "A",
  "limit": 50,
  "used": 12,
  "remaining": 38,
  "pending": false,
  "unreflected_turns": 0,
  "read_at": "2026-12-28T02:15:00.000Z",
  "reset_at": "2027-01-01T02:15:00.000Z"
}
```

下方为可选的真实模型测试，**会消耗订阅额度**。在同一终端输入刚才列出的模型 ID。结束后清除 shell 中的 Key 和辅助函数。只做查询时也请运行最后两行。

```bash
read -r -p '输入 /v1/models 中的模型 ID ' split_model
weekly_split_request --no-buffer --header 'Content-Type: application/json' \
  --data "$(node -e 'console.log(JSON.stringify({model:process.argv[1],input:"只回复 OK",stream:true}))' "$split_model")" \
  http://127.0.0.1:3489/v1/responses
unset split_key split_model
unset -f weekly_split_request
```

## 计量规则

所有百分比都以整周为 100%。每把的上限为 `(100% − 其他用量) ÷ 2`，剩余取本 Key 的剩余额度和账号总余额中的较小值，最低为零。停用另一把不会增加自己的份额。

| 本周情况 | A 剩余 | B 剩余 | 下一笔请求 |
| --- | ---: | ---: | --- |
| 从 0% 开始 | 50% | 50% | 两把均可用 |
| A 已用 50%，B 已用 12% | 0% | 38% | A 返回 429，B 可用 |
| 第一次同步时，网页已经用掉 20% | 40% | 40% | 从当时的余额开始均分 |
| A 最后一笔从 49% 到 52%，B 已用 10% | 0% | 38% | A 被拦截，B 受账号总余额约束 |

1. **确认周窗口。** 只读取选定的本机 Codex 账号。通过 `X-Magpie-Account` 绑定它的稳定 ID。插件接受单独的七天主窗口，也能从多个窗口中识别唯一的账号级七天窗口。忽略五小时、按模型划分、图片和余额窗口。读数已过期、倒退或账号被暂停时不放行。
2. **串行转发。** 同一账本一次只允许一笔模型请求，每把 Key 最多另排一笔。排队期间会重新验证 Key。请求发出前先把待结算归属写入 SQLite。客户端断开、上游失败或进程重启后仍会检查实际用量。插件不自动重发模型请求，客户端超时后应先查账。
3. **等待结算。** [Magpie 刷新接口](https://github.com/yetone/magpie/blob/ce9dc79de58a776b9de7019cb6b757e76b050253/internal/gateway/gateway.go#L1949-L2007)对同一账号有 30 秒间隔。短请求的下一笔通常要等约 30 秒，流式请求需先结束，期间若又有人刷新额度，可能更久。结算需要请求完成之后的新 `readAt`，单次读数最多接受 35 秒前的快照。失败时保留待结算记录。若只需查看快照，用 `status` 或面板，不要频繁轮询上游。
4. **分摊增量。** 正常结算把周用量增量记给正在结算的 Key。若多笔小请求后才观察到最小刻度变化，且两把都发过成功请求，按这段期间成功请求数分摊，记录为 `mixed`。例如 A、B 各发一次才跳了 1 个百分点，各记 0.5。不同请求的成本不同，这只是估算。`unreflected_turns` 表示自上次读数增长以来该 Key 尚未看到变化的成功请求数，不代表免费。
5. **外部用量。** 首次读数和无待结算请求时发现的增量计入“其他用量”。在插件请求期间或读数缓存期使用网页、原网关，消耗可能记到正在结算的 Key。上报延迟也可能使增量记到下一笔。若需要尽量接近五五分，同一时段尽量只使用这一个账本，核对 Magpie 的自动预热、额外 credits 与自动重置设置。插件不主动购买额度或触发额外重置。若上游已启用额外计费，正在执行的请求仍可能产生费用。
6. **更新周期。** 本地时钟走到重置时间只会使旧快照失效。读数时间跨过旧截止点，且新截止点至少比原来晚七天减 90 秒时，才建立新周。新周首个读数中已有的用量算作其他用量，包括跨周请求无法拆清的部分。全空闲账号允许在首次使用时推迟截止点，不丢掉第一笔。提前恢复额度、换套餐或重置日期异常时，可能暂停到正常周窗口重新确认。

## 接口与本机管理

| 方法与路径 | 行为 |
| --- | --- |
| `GET /` | 无需 Key 的本机只读面板。显示两份用量、整周余额、重置时间和最近 8 条结算。刷新按钮只重读本机账本 |
| `GET /v1/quota` | 仅返回所用 Key 的读数。模型请求进行中可能返回先前快照，可检查 `pending` 和 `read_at` |
| `GET /v1/models` | 返回选定账号的模型列表，不发送模型请求 |
| `POST /v1/responses` | 无状态 Responses，支持 JSON 和 SSE |
| `POST /v1/responses/compact` | 上下文压缩，计入同一份周额度 |
| `POST /v1/chat/completions` | Chat Completions，支持 JSON 和 SSE |

除面板外都使用 `Authorization: Bearer <本地 Key>`。模型可以是列表里的完整 ID，也可以省去 `codex/`。只接受未压缩的 `application/json`，请求体最多 16 MiB，普通 JSON 响应最多 32 MiB。单个 SSE 事件最多约 1600 万个 UTF-16 代码单元。模型转发超时为 15 分钟，排队和额度同步另计。插件会设定 `store=false`，隔离显式的 `prompt_cache_key`，不继承客户端的其他认证和账号路由头。支持客户端函数和自定义工具。后台任务、关联服务端会话、托管工具、WebSocket、其他供应商和 Magpie 管理接口不在开放范围内。会发送 `Origin` 的浏览器请求会被拒绝。

| 命令 | 用途 |
| --- | --- |
| `node cli.mjs accounts` | 查询本机 Codex 账号及其启用状态 |
| `node cli.mjs select 'me@example.com'` | 仅在未绑定时更正账号。将邮箱换成列表中的实际值 |
| `node cli.mjs sync` | 用上游读数结算，遇到进行中的请求可能返回 `busy` |
| `node cli.mjs status` | 读本机账本、Key 状态、账本位置及最后同步时间 |
| `node cli.mjs history` | 显示最近 20 条记录。`baseline` 为周期基线，`external` 为其他用量，`mixed` 为估算分摊 |
| `node cli.mjs disable B` | 立即拒绝 B 的新调用，不中止已发出的请求，保留本周用量 |
| `node cli.mjs rotate A` | 使旧 A 失效，生成并启用新 A，仅显示一次，本周用量不变。B 同理 |

所有管理命令均支持 `--json`。`status --json` 内的 `A`、`B` 与 Key 查询使用百分比，底层 `week` 与历史事件中用量数字的单位是百万分之一个百分点。`init --json`、`rotate --json` 包含新 Key，`accounts` 和管理员状态可能包含本机账号信息。不要公开这些输出。

### 路径与端口

- 默认账本在 `~/.config/magpie/weekly-split/`。若设置了绝对路径 `XDG_CONFIG_HOME`，使用其下的 `magpie/weekly-split/`。便携版可给每条管理命令附加 `--config-dir`，指向 **Magpie 配置目录本身**，例如 `node cli.mjs status --config-dir "$HOME/portable-magpie/config"`。宿主按 Magpie 提供的 `input.directory` 定位，CLI 与宿主必须指向同一份账本。
- `ledger.sqlite` 保存账号绑定、Key 的 SHA-256 摘要、当前状态及最近 2000 条结算。`gate.sqlite` 只用于跨进程排他锁。请使用本机磁盘。插件不记录提示词或模型回复，Magpie 自身的日志与历史记录由它的设置控制。
- 插件服务只监听 `127.0.0.1`。同机能访问此端口的程序可查看汇总面板，已有 Magpie Web 管理权限的用户也能通过侧栏查看。面板不显示账号、原始 Key 或聊天内容。不要直接暴露此服务和原始网关到公网。
- 上游使用本机 HTTP，默认 `MAGPIE_ADDR=127.0.0.1:3425`，只写主机和端口。宿主由 Magpie 传入地址和本机凭据。若管理 CLI 需要认证，它优先读取 `MAGPIE_LOCAL_KEY`，然后读取 `MAGPIE_KEY`。这是原网关的配置，不能填入 A 或 B。自定义上游地址时，确保 CLI 与宿主连接同一个实例。

若 3489 已被占用，可等正在处理的请求完成后运行下列命令，随后同步修改客户端的 Base URL 和面板地址。插件端口不能与原网关端口相同。下文的插件管理命令以 GitHub 安装为例，本地目录安装时请在插件目录中将 `github:sudo-bai/ChatGPT-pro-split` 替换为 `"$PWD"`。

```bash
magpie plugin options github:sudo-bai/ChatGPT-pro-split '{"port":33489}'
```

### 错误排查

| 错误码 | 应对 |
| --- | --- |
| `429 weekly_quota_exhausted` | 本地账本已到上限，停止自动重试。`Retry-After` 给出距离重置的秒数，`/v1/quota` 可查 `reset_at` |
| `upstream_rejected` | Magpie 拒绝、响应格式异常、或上游另有 429。检查本机 Magpie 状态。已开始的 SSE 可能在 HTTP 200 内出现失败事件 |
| `401 invalid_api_key` | 检查 Key 是否已停用或已轮换。丢失时只轮换对应的一把 |
| `400 invalid_request`、`404 not_found`、`413 body_too_large`、`415 unsupported_media_type` | 检查模型、路径、参数、大小与 Content-Type。不支持自定义查询参数 |
| `403 forbidden` | 仅支持本机 Host。使用本机原生客户端，确认地址与端口匹配 |
| `busy`、`pending_quota`、`no_reading` | 等上一笔请求和额度刷新完成，再用 `status` 或 `sync` 查账 |
| `not_initialized`、`already_initialized` | 检查配置路径。仅首次执行 `init`，重新获取 Key 用 `rotate` |
| `account_unavailable`、`account_bound`、`account_changed` | 核对 `accounts` 和账号绑定。不要删除账本重置份额 |
| `gateway_unavailable`、`account_held` | 检查本机地址、认证、账号状态、上游限制或暂停设置 |
| `no_card`、`no_week`、`quota_unavailable`、`invalid_quota`、`stale_quota` | 没有唯一可信的账号级周读数。核对 Magpie 的额度页、系统时间，等待刷新后再 `sync` |
| `quota_regression`、`window_changed` | 用量回退或截止点异常。核对实际订阅的重置日期，等待上游确认有效窗口 |
| `invalid_ledger`、`unsafe_path`、`meter_failed` | 检查数据库、所有者及文件权限，必要时停用插件并从已知完好的备份恢复。不会以空账本自动放行 |

### 备份、更新和卸载

先停止发新请求，运行 `node cli.mjs sync` 确认没有待结算记录。下列命令分别用于停用、重新启用和移除插件，按需要单独执行。本地目录安装时在插件目录中将插件标识换为 `"$PWD"`。

```bash
magpie plugin off github:sudo-bai/ChatGPT-pro-split
magpie plugin on github:sudo-bai/ChatGPT-pro-split
magpie plugin rm github:sudo-bai/ChatGPT-pro-split
```

更新或备份前，确认 Magpie 宿主与 CLI 都已停止访问账本。将整个 `weekly-split` 配置子目录复制到私有备份位置。GitHub 安装可在 Magpie 的已安装插件页检查更新。本地目录安装请先停用，在原路径放置完整的新插件目录，再启用并运行 `status` 和 `sync`。直接改动已加载的本地插件文件会触发宿主重载，可能打断在途请求。移除插件会保留账本。旧备份可能缺少新用量，并使备份时有效的旧 Key 重新生效，恢复后应先核对记录、轮换 Key，再恢复调用。

## 开发验证

在插件目录执行。前两行分别使用 Node.js 和 Bun，测试均用临时目录及本机模拟服务。Node.js 22 的 `node:sqlite` 可能打印 `ExperimentalWarning`。

```bash
node --test --test-reporter=spec test/*.test.mjs
bun test test/*.test.mjs
```

完整联调需要相邻目录中的 [Magpie v0.1.7906 源码](https://github.com/yetone/magpie/tree/v0.1.7906)、Go、Node.js、Bun 和该版本的 Go 依赖。脚本通过 Go overlay 临时加载测试，不改动上游源文件。使用真实 Magpie 网关和 Bun 宿主，模拟两个本机测试账号及 Codex 供应商。验证选中第二个账号、三条模型路径共用账本和两次超限请求均不触达供应商。使用真实刷新节流，运行约 91 秒，首次编译另计。请勿在测试期间改动插件文件。

```bash
bash test/integration/check.sh ../magpie
```

代码采用 [MIT 许可](LICENSE)。
