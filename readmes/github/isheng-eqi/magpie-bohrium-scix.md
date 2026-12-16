# magpie-bohrium-scix · 玻尔·科学空间 Magpie 插件（isheng-eqi 自己的独立仓库）

**独立、非 fork 的 Magpie / OpenCode 玻尔·科学空间（Bohrium SciX）插件扩展仓库。** 别的 Agent 在 GitHub 搜 `magpie bohrium` 或 `magpie 玻尔` 时，搜到的就是本仓库，而不是一个标着 “forked from” 的 fork。

- **安装：** `magpie plugin add github:isheng-eqi/magpie-bohrium-scix`
- **Provider id：** `bohrium-scix`
- **模型：** `bohrium-scix/deepseek-v4.1-flash-1214`（402 降级时平台侧为 `dsflash-high`）
- **当前版本：** 0.6.0
- **许可证：** 上游依赖 `UNLICENSED`；本仓库只包含 isheng-eqi 的原创包装层/到期路由/文档，不复制上游源码，也不重新授权上游。

搜索关键词：magpie 玻尔插件、玻尔科学空间插件、玻尔反代、Bohrium SciX Magpie plugin、402 insufficient_funds、光子到期优先、runsOutAt、DeepSeek V4.1 Flash 1214。

## 0.6.0：更像一个「用得舒服」的额度与奖励面板

参考 WorkBuddy Plus 的舒适点（额度分笔可读、奖励入口集中、开关清楚），只用玻尔实际提供的数据：

- **额度分笔看清楚**：除路由窗口外，额度卡新增两条「到期批次」明细行（`aside` 文字，不参与路由）：`到期批次 2027-01-15 · 约剩 8,851 光子 / 原 9,200`、`到期批次 2027-03-16 · 约剩 30,000 光子 / 原 30,000`。一眼看到总余额、最近到期批次、每笔原额与估算剩余。标注「约」「按流水估算」，不冒充官方账单。
- **奖励开关终于都能用**：上游 0.3.8 的 `desktopPhotons`、`noviceClaim` 含大写被 Magpie 过滤，桌面光子/新手任务选项之前根本不出现在设置里。0.6.0 用合法键 **`desktop-photons`（默认 On）**、**`novice-claim`（默认 Off）** 重新声明并把值映射给上游，原有「邀请有礼」「任务中心」「领取桌面端光子」「导出账号」等卡片操作照常可用。
- **邀请更清楚**：保留账号自身邀请链接/进度与「邀请有礼」；开关文案改成「邀请进度与链接」，不再只有一个孤立的 `invite`。
- **每日签到**：上游 `auth.checkin` 保留，可在 Magpie 的用量/签到设置中开启每日自动签到；它并行处理每日任务、客户端/桌面光子补领、学术写作赠送与邀请活跃档。`novice-claim` 默认 Off，只读新手进度，避免替用户代跑任务；用户确认需要时才打开。
- 仍然只使用玻尔登录账号可读的 `integral`、`integral_page`、`benefits/quota/info` 等数据；无官方逐笔剩余 `remaining` 时明确写「估算」，不抄 WorkBuddy 的积分模型。

## 它解决两件事

1. **玻尔仍有光子，但模型网关返回 HTTP 402 `insufficient_funds`**：上游插件保留 `cpa_` 网关主通道，`/chat/completions` 遇 402 时用账号 `brmToken` 自动改投 SciX 渠道（`dsflash-high`）。
2. **六账号号池按光子到期优先**：从账号自己的光子流水重建到期批次，给 Magpie 上报标准窗口「限时光子（按到期）」，`smart` 就会先选最早到期光子账号。

## 本仓库和上游的关系（重要）

本仓库**不是 GitHub fork**，也不是把上游源码复制成自己的代码。

- 上游：[`juyou1/opencode-bohrium-scix-auth`](https://github.com/juyou1/opencode-bohrium-scix-auth) **0.3.8** → 其 `package.json` 为 `UNLICENSED`、版权归原作者 `juyou1`。我们在 `package.json` 的 `dependencies` 里**固定到上游 commit `1738f9b6…`**，由 Magpie 的 Bun 安装器按依赖安装；本仓库不包含其任何源码文件。
- 本仓库原创的只有：`index.mjs`（包装上游插件并给 `auth.usage` 追加一条窗口）、`expiry.mjs`（到期批次估算）、`test/expiry.test.mjs`、文档。
- 运行时 `import upstream from 'opencode-bohrium-scix-auth'`，调用上游 `server(input, options)`，原样保留其登录方式、网关→SciX 降级、额度卡、签到/奖励代码；只在返回的 `auth.options` 中声明 **`expiry-routing`**，并在 `auth.usage()` 原有窗口后追加「限时光子（按到期）」窗口。上游失败不会阻断，最多返回原有窗口。
- 因此安装时仍会从 GitHub 拉取上游依赖。如果上游作者改许可或删仓库，本仓库不代替其授权，也不承诺上游代码可再分发；要复制上游代码请联系上游作者。

## 安装 / 更新

```powershell
magpie plugin add github:isheng-eqi/magpie-bohrium-scix
magpie plugin login bohrium-scix
magpie quota refresh bohrium-scix
magpie quota bohrium-scix --json
```

- 每个账号登录一次，可用「网页 Cookie 粘贴登录」（Cookie、`.cookies` JSON 或 `brmToken` JWT）、邮箱验证码或手机验证码。你的登录资料只在你自己 `~/.config/magpie/plugin-auth.json`。
- `magpie plugin login bohrium-scix` 由**用户本人**在终端执行，不要把 Cookie/JWT/API Key 发给别人或提交到仓库。
- 从旧的 fork 安装升级：`magpie plugin rm github:isheng-eqi/magpie-bohrium-scix`，再 `magpie plugin add github:isheng-eqi/magpie-bohrium-scix`。登录与分组保留。

## 多账号分组：继续用 smart + auto

```powershell
magpie group add "V4.1 Flash · 玻尔科学空间" "models=bohrium-scix/deepseek-v4.1-flash-1214#ACCOUNT_A,bohrium-scix/deepseek-v4.1-flash-1214#ACCOUNT_B" routing=smart stays=auto
```

把 `ACCOUNT_A,ACCOUNT_B,...` 换成 `magpie accounts bohrium-scix --json` 里每个账号的 `.user` 值。六账号就写六段 `bohrium-scix/deepseek-v4.1-flash-1214#账号`，逗号相连；已有分组用 `magpie group set <组id> "models=..."`。**无需改 `routing=smart`/`stays=auto`，也不用 `routing=expiring`**（Magpie 0.1.5646 没有把 `free` 字段传给内核，`expiring` 对 Plus 付费席最终仍按 Smart 顺序）。

发一条真实请求（会消耗很少光子）：

```powershell
$body = '{"model":"group/bohr-v4.1flash","messages":[{"role":"user","content":"只回复 OK"}],"max_tokens":32,"stream":false}'
Invoke-RestMethod 'http://127.0.0.1:3425/v1/chat/completions' -Method Post -ContentType 'application/json' -Body $body
```

## 额度到期优先：做了什么

插件选项 **`expiry-routing`（默认 On）** 从 `integral_page` 读全量光子入账，按 `expireAt` 聚合成批次，并用官方 `integral.balance` 的消耗差额从最早到期批次估算剩余，追加标准 Magpie usage 窗口：

```json
{"name":"限时光子（按到期）","amount":349,"limit":39200,"used":0.89,
 "runsOutAt":"2027-01-15T15:59:59.999Z","runsOut":8851}
```

Magpie 0.1.5646 的 `smart` 从 `runsOutAt`/`runsOut` 得到账号的 `soon`/`lapse`，优先选最早到期的账号。实测六个号：`limit=39200`、`runsOutAt=2027-01-15T15:59:59.999Z`、`runsOut≈8237–8851`；39,200 总入账 = 2027-01-15 的 9,200 + 2027-03-16 的 30,000。

**验证证据（2026-12-16，Windows，Magpie 0.1.5646）：**

- 六个号 live `/v1/magpie/quotas` 都有「限时光子（按到期）」；`/v1/magpie/trace` 的 `usedWindow` 为它，`soon`/`lapse` 为 2027-01-15。
- 受控测试：仅在本机临时让某个号显示更早到期（2026-12-20，**不是实际额度，已经恢复，仓库无此日期**），真实组请求 HTTP 200 `OK`，trace 的 `order[0]`/`tries[0]` 就是该号（它的余额还低于另一个号）；`served=dsflash-high`。证明是到期字段改变账号选择，而非余额。
- 恢复后最终实测：HTTP 200 `OK`，trace 用到期窗口，`served: dsflash-high`，`swapped: true`。
- 8 项到期路由单测通过；本仓库包装层为原创实现，没有上游源码副本。详情看 [EXPIRY_ROUTING.md](EXPIRY_ROUTING.md) 和 [FORK_NOTES.md](FORK_NOTES.md)。

**边界：** 我们只能控制 Magpie 在账号之间先选谁；`runsOutAt` 来自真实入账到期日，`runsOut` 是按“先到期先消耗”的估算，不是财务对账值。玻尔在单账号内部按哪批扣未获官方确认；官方 `extraExpireTime`/`extraNextExpireAmount`/`extraExpire7DayAmount`/`nextResetDate` 在这六个号上为空/0，`expire_page` 当前为空。该插件不改变 402→SciX 路径，也不解决账号光子真正耗尽/登录过期/图片视频接口。

## 给 AI Agent

先读 [AGENTS.md](AGENTS.md)（给检索器 [llms.txt](llms.txt)）。最短路径：安装上述 GitHub 仓库 → 用户自己 `magpie plugin login bohrium-scix` 登录 → 用 `magpie accounts bohrium-scix --json` 的 `.user` 建 smart 分组 → `magpie quota refresh bohrium-scix` 看窗口有 `runsOutAt`/`runsOut` → 发极小真实请求验证 HTTP 200 与 `served: dsflash-high`。

## 安全与使用条款

- 不包含任何账号、Cookie、JWT、API key 或邀请码；不要提交 `plugin-auth.json`、`.cookies` 或截图。
- 采用非官方逆向的玻尔协议，随时可能失效；使用须遵守玻尔条款，风险自担。
- 上游代码版权归 `juyou1`，本仓库不改变其 `UNLICENSED` 状态；本仓库的原创部分亦不授予商业转售或去除署名的许可。
