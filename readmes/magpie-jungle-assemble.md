# JungleAssemble

[Magpie](https://usemagpie.ai) 供应商插件：把 **星驰 XingChi、OmniAI、ChatflowsAI、轻享AI QingXiang** 接入同一个安装包，各自保留独立的模型列表和多账号。提供浏览器登录、API Key 选择导入、余额卡片、每日签到，以及按请求轮次触发的 Codex 原生压缩。

| 供应商 | 站点 | 供应商 ID | 模型命名空间 |
| --- | --- | --- | --- |
| 星驰 XingChi / XingChiAPI | [xingchiapi.com](https://xingchiapi.com) | `xingchi-tri` | `xingchi-tri/…` |
| OmniAI | [sub.omniai.cc](https://sub.omniai.cc) | `omniai-tri` | `omniai-tri/…` |
| ChatflowsAI | [ai.chatflowsai.com](https://ai.chatflowsai.com) | `chatflowsai-tri` | `chatflowsai-tri/…` |
| 轻享AI QingXiang / Gogo | [gogo.aiqingxiang.xyz](https://gogo.aiqingxiang.xyz) | `qingxiang-tri` | `qingxiang-tri/…` |

同名模型通过供应商前缀区分；已有的 `xingchiapi`、`omniai`、`chatflowsai` 等供应商保持独立。此为社区集成，使用各站点自己的账号、额度和服务条款。

- **自己安装使用**：阅读[使用指南](#使用指南)。
- **让 Agent 帮忙安装**：把[Agent 安装与操作](#agent-安装与操作)交给它执行。
- **调整行为**：查阅[配置参考](#配置参考)。

## 使用指南

### 安装

需要已安装并可运行的 Magpie。浏览器登录使用本机 Edge 或 Chrome；运行配置脚本需要 Node.js 20 或更新版本。

源码位于 [LinYuanovo/JungleAssemble](https://github.com/LinYuanovo/JungleAssemble)。独立仓库以插件包为根目录；在多插件工作区中，本包位于 `plugins/jungle-assemble/`。选择目录时确认其中的包名为 `magpie-jungle-assemble`。

**从独立仓库安装（PowerShell / Bash / Zsh）**

```sh
git clone https://github.com/LinYuanovo/JungleAssemble.git
cd JungleAssemble
```

然后在 PowerShell 执行 `magpie plugin add (Get-Location).Path`，或在 Bash / Zsh 执行 `magpie plugin add "$(pwd)"`。

**从多插件工作区安装（PowerShell）**

```powershell
Set-Location .\plugins\jungle-assemble
magpie plugin add (Get-Location).Path
```

**从多插件工作区安装（Bash / Zsh）**

```sh
cd plugins/jungle-assemble
magpie plugin add "$(pwd)"
```

独立下载的便携包已经以插件目录为根，可直接在解压目录执行 `magpie plugin add`，详见 [PORTABLE.md](PORTABLE.md)。从工作区复制到另一台电脑时，可先在工作区根目录运行 `npm run dist:jungle` 生成便携包。

也可以在 **Plugins → 安装本地插件** 中选择包含 `package.json` 的目录。安装后，Plugins 的 Installed 列表显示 JungleAssemble，Providers 中提供上表的四个供应商。

本地路径安装会使用这个目录中的代码，请保留它；更新源码后检查 Magpie 是否已重新加载，必要时重启 Magpie。本文的安装命令使用本地源码，不依赖 npm 或市场收录。

### 登录与选择 API Key

在 **Providers → 对应供应商 → Sign in** 选择浏览器登录，或者只运行你需要的供应商命令：

```sh
magpie plugin login xingchi-tri oauth
magpie plugin login omniai-tri oauth
magpie plugin login chatflowsai-tri oauth
magpie plugin login qingxiang-tri oauth
```

登录过程：

1. 插件打开站点登录页，由你完成登录及站点的人机验证。
2. 自动读取网页访问令牌和站点提供的刷新令牌，查询该账号的 API Key。
3. 打开本地 Key 选择页，由你选择一个或多个 Key，点击**导入**。
4. 每个导入的 Key 保存为该供应商下的一条账号记录。没有点击导入就不会保存 Key。

默认采用 `copy` 模式：读取并复制 Edge/Chrome 的部分真实配置到临时目录，在副本中清掉目标站点的登录状态、保留 Cloudflare 相关 cookie，方便连续登录不同账号。正常退出时关闭临时窗口并尝试删除副本，原配置保持不变。副本包含敏感浏览器数据，应只在可信设备上使用；可在供应商的 Plugin options 中关闭「使用真实浏览器配置登录」，改用全新临时配置。

**手动登录**也可用：

```sh
magpie plugin login xingchi-tri api
```

它依次询问 API Key、网页令牌、刷新令牌。后两项可留空；仅有 API Key 时可以调用模型，但余额和签到不可用。网页令牌可从站点登录后的 `localStorage.auth_token` 取得，刷新令牌对应 `refresh_token`；部分站点的签到页 URL 也提供可用的 `token`。这些都是凭据，请只在登录输入框内填写。

### 多账号与自动续期

同一供应商再次登录可添加账号；浏览器副本会重新要求登录，不直接沿用上一个站点账号。多选 Key 时，Usage 卡片通常以「邮箱 · Key 名称」区分。

要重新登录已有记录，使用 `--account`，并传入 Magpie 当前显示的账号标识：

```sh
magpie plugin login xingchi-tri oauth --account "user@example.com"
```

同邮箱有多条 Key 记录时，先确认要更新的具体记录，不要只凭邮箱猜测。API Key 用于模型请求，网页令牌用于余额和签到，两者用途不同。

保存了有效刷新令牌时，余额或签到遇到 401，插件会调用 `POST /api/v1/auth/refresh` 续期、写回新令牌并重试。轻享AI 的访问令牌已实测约 **24 小时**；其他站点和刷新令牌的寿命以站点策略为准。刷新令牌会轮换，失效后需要重新登录。

### 选择模型

登录后从 Magpie 实际列出的模型中选择，例如：

```text
xingchi-tri/gpt-6.1-sol
omniai-tri/gpt-6.1-sol
chatflowsai-tri/gpt-6.1-sol
qingxiang-tri/<该账号列出的模型>
```

模型清单来自账号的 `/v1/models`，可用性以账号实际权限为准。让 Codex、Claude Code、OpenCode 等客户端通过 Magpie 使用对应的完整模型 ID；路由组成员也使用这些 ID。

`xingchiapi/…` 等原有 ID 仍走原来的供应商，不会自动切到 JungleAssemble。

### 余额与每日签到

Usage 页面按账号显示余额、签到状态和 **Check in now / 立即签到**。星驰余额单位为积分，另外三家为 `$`。

自动签到默认关闭，在这里启用：

**Settings → Usage → Plugins → 对应供应商 → Daily check-in**

这是**供应商总开关**，覆盖其已登录且在用的账号；多个账号时可在供应商下分别关闭某个账号的自动签到。Magpie 负责调度、按账号记录结果和失败重试，插件负责调用站点接口。Magpie 需要保持运行，开启开关不表示立即完成签到；可用手动签到按钮确认结果。

同一网站账号导入多个 Key，模型凭据是多条，网站余额和每日奖励仍属于同一个网站账号，不会因此多领奖励。

### 自动压缩用什么模型

插件按请求轮次**触发压缩**，不另行调用摘要模型。默认对 Codex 的 Responses 请求计数，到第 **90** 次时发送一个客户端可见的上下文用量信号，让 Codex 发起自己的原生压缩请求；摘要模型由客户端请求和 Magpie 路由决定，通常沿用当前会话模型。

- 计数按供应商、账号、模型、会话隔离；压缩请求本身跳过计数。
- 信号只在返回客户端时应用，Magpie 用量账本保留上游真实 token 数。
- 非 Codex 客户端默认在轮次到达时**轮换发给站点的会话标识**，客户端继续携带历史；这不是生成摘要，也不会缩短上下文。是否被站点视作新会话取决于其实现。
- 目前验证的原生压缩路径是 **Codex + Responses**；Chat Completions、Anthropic Messages 不参与这套轮次计数。

90 是插件默认值，不代表各站点承诺的上限。请按实际限制预留余量，并让触发信号高于客户端当前生效的自动压缩阈值。不要让其他压缩插件同时匹配这些模型，以免重复触发。

### User-Agent 与浏览器设置

希望把客户端原始 User-Agent 发给供应商，可在源码目录执行：

```sh
node scripts/configure-magpie.mjs
```

它为四个插件供应商补上 `passHeaders: ["User-Agent"]`，保留其他配置，重复运行不会重复添加。若 `magpie data` 显示数据目录不在默认位置，显式传入该目录：

```sh
node scripts/configure-magpie.mjs "/path/to/magpie-data"
```

固定 UA 可直接填在供应商 **Advanced → Headers → User-Agent**。优先级是：**卡片固定 Header → 已启用的插件自定义 UA → 透传值 / 星驰的编程客户端 UA 兜底**。星驰可能拒绝非编程客户端 UA，返回 `client_not_allowed`；不应把它当作 API Key 失效。

### 常见问题

| 现象 | 检查方式 |
| --- | --- |
| 登录成功但没有模型 | 先查站点 Key 的权限和有效期，再刷新 Magpie 的模型列表；不要凭空添加模型名。 |
| 模型可用，余额或签到报错 | 检查网页令牌及刷新令牌；模型 API Key 仍可能有效。 |
| 再登录时总是同一个账号 | 使用默认 `copy` 模式，并在新窗口确认站点账号；`real` 模式可能沿用已有登录。 |
| Cloudflare 或验证码卡住 | 保留窗口由用户完成验证；可尝试复制真实 Edge 配置，不保证一定通过。 |
| 没触发压缩 | 核对使用的是 `-tri` 模型、Responses 协议、卡片压缩开关及客户端阈值。 |
| 找不到浏览器 | 设置插件 Options 的 `browser` 或环境变量 `MAGPIE_TRI_BROWSER` 为可执行文件路径。 |

## Agent 安装与操作

本节是面向自动化助手的操作规程。仅执行用户授权的安装、登录、配置或验证范围；网站登录、人机验证和 Key 选择由用户完成。

### 输入与安全边界

开始前确认：

- `PLUGIN_DIR`：包含本包 `package.json` 的**稳定绝对目录**；工作区源码对应 `plugins/jungle-assemble/`，便携包对应解压后的插件目录。确认包名为 `magpie-jungle-assemble`，并保留该目录供 Magpie 使用。
- `PLUGIN_SPEC`：已安装时使用 `magpie plugin list` 返回的真实 spec；首次本地安装时等于 `PLUGIN_DIR`。
- 目标供应商：只使用本 README 开头表格里的四个 `-tri` ID；登录哪些由用户决定。
- 数据目录：执行 `magpie data` 查询，不硬编码另一台机器的路径。

操作要求：

1. 变更前安全备份数据目录中的 `plugins.json`、`providers.json`、`settings.json`、`plugin-auth.json`（存在的文件）。备份留在本机受限目录，继承或收紧访问权限。
2. 保留现有供应商、账号、API Key、网页令牌和刷新令牌；日志只报告账号数量、脱敏标识和成功/失败，不输出凭据或整个认证文件。
3. 已安装且可用时先检查，不反复卸载重装。不要自动迁移内置供应商、登出账号、关闭无关插件或修改客户端默认模型。
4. 不直接探测真实 refresh token 的刷新接口：刷新会轮换凭据。使用插件的正常续期流程。
5. 配置写入后读回核对；若账号意外减少，停止后续写入并报告，不盲目拿旧备份覆盖可能已续期的认证数据。

### 执行顺序

**1. 盘点环境与安装状态（只读）**

```sh
magpie data
magpie plugin list --json
node --version
```

从插件目录的 `package.json` 确认包名为 `magpie-jungle-assemble`。四个供应商可能尚未登录；「插件已加载」和「账号已登录」是两个验收项。不要把本地 README 的修改当成已经发布到 npm 或市场。

**2. 首次安装**

PowerShell，在确认过的插件目录内：

```powershell
$plugin = (Get-Location).Path
magpie plugin add "$plugin"
```

Bash / Zsh，在确认过的插件目录内：

```sh
plugin="$(pwd)"
magpie plugin add "$plugin"
```

源码以本地路径运行，无需先执行 `npm install`。要启用真实 UA 透传，再从同一目录运行 `node scripts/configure-magpie.mjs`；数据目录非默认时传入实际路径。不要覆盖用户已有 Headers。

**3. 登录用户指定的供应商**

例如用户选择轻享AI：

```sh
magpie plugin login qingxiang-tri oauth
```

保持命令运行，等待用户完成站点登录、验证和本地 Key 选择页导入。只有收到成功结果才算登录完成。手动方式用 `api`，凭据通过交互输入，不拼到命令行、Options 或报告中。更新已有账号时使用明确的 `--account` 标识。

**4. 按需设置**

- 自动签到：在 Magpie 的 **Settings → Usage → Plugins** 开启目标供应商，核对每个账号的开关。不要向不存在的 `plugin options` 字段写签到配置。
- 压缩与 UA：先读取 `magpie plugin options "$plugin"`，区分供应商布尔开关与包级 JSON；保留原来的文本、数值和供应商覆盖值。
- CLI 支持把声明过的布尔键写到供应商开关，例如 `magpie plugin options "$plugin" '{"compress":true}'`。该包的四个供应商都声明了此键，因此此命令会同时影响四家；只调整一家时用那家的供应商编辑页。
- 包级 JSON 写入不是深合并。先与现有包级 Options 合并，再把完整 JSON 作为单个参数交给 `magpie plugin options`。仅需改包级配置时，不夹带同名卡片开关。
- 切换客户端模型、调整路由组、执行付费推理或手动签到，按用户授权分别进行。

**5. 分层验证与交付**

```sh
magpie plugin list --json
magpie models
magpie quota qingxiang-tri --json
```

把最后一条的供应商换成实际目标。`quota` 会查询站点，网页令牌过期时可能通过插件续期；不是纯本地读取。

完成标准：

- [ ] 已加载 JungleAssemble，列出四个供应商 ID，没有加载错误。
- [ ] 用户指定的账号已登录，实际模型列表中有对应的 `-tri/…` ID。
- [ ] 余额可读；若未导入网页令牌，明确报告余额/签到未配置，而不是宣称全部通过。
- [ ] 若用户要求签到，核对总开关、账号开关和实际签到结果；不得仅凭开关开启判断已签到。
- [ ] 原有账号和刷新令牌得到保留；可选推理验证经用户授权后单独报告。

交付时只列出安装 spec、加载版本、目标供应商、脱敏账号标识、检查结果和仍需用户完成的动作。压缩触发验证使用下面的本地 mock 验收，不向真实站点连发 90 次请求。

## 配置参考

### 两层配置

| 位置 | 适合设置什么 | 作用范围 |
| --- | --- | --- |
| Providers → 对应供应商 → Plugin options | 布尔开关 | 该供应商下所有账号 |
| Plugins → Installed → JungleAssemble → Options | 轮次、上下文、UA 字符串、浏览器模式等 JSON | 整个包，部分字段可按供应商覆盖 |

供应商卡片声明了五个开关：

| 键 | 默认 | 作用 |
| --- | --- | --- |
| `compress` | `true` | 是否启用该供应商的压缩计数 / 会话轮换；还需包级 `enabled` 开启。 |
| `codex-only` | `true` | 只对 `agents` 中的客户端发原生压缩信号；关闭后向所有客户端发信号。 |
| `rotate-others` | `true` | 为未走原生压缩的客户端轮换站点会话。 |
| `custom-ua` | `false` | 启用包级 `userAgent` / `userAgents`；卡片固定 Header 仍优先。 |
| `real-browser` | `true` | 使用复制配置或 `real` 模式；关闭则用全新临时配置。 |

卡片开关优先于对应的包级策略。在支持这些开关的 Magpie 上，想停用其他客户端轮换，应关闭 `rotate-others`；仅写 `otherAgents: "off"` 不能覆盖卡片的开启状态。Daily check-in 是 Magpie 的独立设置，不在这五个开关里。

### 包级 Options

以下是包提供的默认示例，也见 [examples/options.json](examples/options.json)：

```json
{
  "enabled": true,
  "providers": ["xingchi-tri", "omniai-tri", "chatflowsai-tri", "qingxiang-tri"],
  "roundLimit": 90,
  "roundLimits": {
    "xingchi-tri": 90,
    "omniai-tri": 90,
    "chatflowsai-tri": 90,
    "qingxiang-tri": 90
  },
  "contextWindowTokens": 1000000,
  "compactionRatio": 0.95,
  "models": [],
  "agents": ["codex"],
  "otherAgents": "rotate",
  "userAgent": "",
  "userAgents": {},
  "browserMode": "copy",
  "browserProfile": "Default",
  "browser": ""
}
```

| 字段 | 含义 |
| --- | --- |
| `enabled`、`providers`、`models` | 压缩总开关、参与供应商及可选模型白名单；`models: []` 表示全部，建议使用完整模型 ID。不是账号登录或签到开关。 |
| `roundLimit`、`roundLimits` | 默认请求次数和各供应商覆盖值；示例中四家都显式设为 90，改全局值时也要检查这些覆盖。请求次数包含工具续跑、失败重试，不等于用户发言数。 |
| `contextWindowTokens`、`compactionRatio` | 客户端信号为 `floor(context × ratio) + 1`，默认 950001；不是扩充上游真实上下文长度。 |
| `agents`、`otherAgents` | 原生压缩客户端名单（默认 Codex），以及其他客户端的 `rotate` / `off` 策略；卡片开关如上表。 |
| `userAgent`、`userAgents` | 全局及按供应商覆盖的 UA，需启用 `custom-ua`。 |
| `browserMode` | `copy`：复制配置；`temp`：全新临时配置；`real`：直接使用真实配置，需要先完全退出浏览器，可能沿用已有账号，使用后保留窗口。 |
| `browserProfile`、`browser` | 浏览器 profile 名（默认 `Default`）和可执行文件路径。 |

### 数据与安全

- 账号凭据由 Magpie 保存在数据目录的 `plugin-auth.json`；把 API Key、网页令牌和刷新令牌视作同等级密钥。
- 原生压缩计数保存在 `$XDG_CONFIG_HOME/magpie/plugins/tri-save/state.json`，未设置时为 `~/.config/magpie/plugins/tri-save/state.json`。只保留计数、时间和哈希窗口键，最多 512 个窗口；会话轮换计数保存在进程内。
- 当前插件计数和卡片 Headers 读取按 `XDG_CONFIG_HOME` / 用户主目录定位；UA 配置脚本还支持显式传入目录和 `MAGPIE_CONFIG_DIR`。使用非默认目录时，需核对 Magpie 进程的环境与实际读取位置。
- 临时浏览器副本包含 cookie 和站点存储；异常中断后如有残留，应在确认相关窗口已关闭后清理。不要上传副本、认证文件或带凭据的 HAR。

### 开发验证与市场元数据

在多插件工作区的 `plugins/jungle-assemble/` 源码目录按需要执行，先测试和验收，再检查打包内容。独立发布仓库和便携版只含运行文件；开发工具和测试保留在源码工作区：

```sh
npm test
node scripts/acceptance.mjs
npm run pack:check
```

单元测试检查登录、余额/签到、压缩、UA 与配置脚本；验收使用隔离 Magpie 数据目录及本地 mock，覆盖多账号、模型路由、JSON/SSE 信号、真实用量记账及其他客户端轮换。运行隔离验收需要本机有可用的 Magpie。打包检查是 dry-run，不执行发布。

市场展示与发现使用 `package.json` 的 `description`、`keywords`、`magpie.name` 和双语 `magpie.summary`。两份摘要都包含四家供应商的中英文名称及常见别名，每份保持单行且不超过 **300 个 UTF-8 字节**，避免被 Magpie 忽略。

- **市场内筛选**：匹配显示名、安装标识、当前语言摘要等字段，不直接搜索 README 或 `keywords`；因此每种语言摘要都要包含供应商名称。
- **npm 搜索**：使用包描述和关键词等索引，保留 `opencode-plugin` 关键词供 Magpie 识别，并补充各供应商名称；需要发布后等待 npm 索引。
- **GitHub 发现**：发布仓库为 [LinYuanovo/JungleAssemble](https://github.com/LinYuanovo/JungleAssemble)，默认分支根目录提供本插件的 `package.json`、入口和运行文件，并添加 `magpie-plugin` topic。npm 的 `repository` 与该仓库一致，`homepage` 指向仓库 README。多插件源码工作区通过 `plugins/jungle-assemble/` 维护本包，公开发布时从该目录选取运行文件。

本地修改元数据不会让尚未收录的插件自动出现在公共市场；发布后还需用四家供应商名称分别验证实际搜索结果。

格式与接口参考：[Magpie 插件文档](https://usemagpie.ai/docs/plugins)、[社区插件规范](https://github.com/magpie-community/plugins#writing-a-package)。

## License

MIT（见包元数据）。
