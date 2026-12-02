# magpie-plugin-megaseek

给 magpie 的 **MegaSeek**（<https://megaseek.dev>）供应商插件。

- 模型：`deepseek-v4.1-flash`（OpenAI 兼容，免费账号每天 100M tokens）
- 额度卡片：今日 tokens 已用/总量、重置时间、套餐到期、余额
- 并发：插件默认每账号最多 **2** 个在飞请求（套餐上限更小就取更小的），卡片上显示 `在飞 / 上限 / 排队`
- RPM：每账号每分钟最多 `limits.rpm` 次（Free = 10），插件自己排队；卡片上显示 `已用 / 上限`
- 多账号：magpie 的故障切换、额度比较、每账号代理都照常工作
- 批量导入：一行一个账号，自动合并进 magpie 的 `plugin-auth.json`

## 安装

直接从 GitHub（推荐）：

```bash
# 二选一
magpie plugin add github:SigridNyberg/magpie-plugin-megaseek
magpie plugin add SigridNyberg/magpie-plugin-megaseek
```

或从本地文件夹：

```bash
magpie plugin add /path/to/magpie-plugin-megaseek
```

在应用里：**插件 → 添加插件 → 填 `SigridNyberg/magpie-plugin-megaseek`**，然后在 **供应商 → MegaSeek** 登录。
仓库打了 `magpie-plugin` topic，也会出现在 **插件 → 发现 → 非官方插件 · GitHub** 里。
终端里也可以：

```bash
magpie plugin login megaseek    # 依次问 API key、session cookie、邮箱
magpie plugin                    # megaseek (MegaSeek, 1 model) signed in
magpie provider test megaseek    # ✓ chat
magpie quota                     # megaseek · Free · 今日 tokens 0.3% ↻…
```

登录时 **API key 必填**，`ms_session=…; ms_auth=1` 的 **session cookie 可选**。
cookie 只用于读取额度（`GET https://megaseek.dev/api/customer/me`）；不填也能正常发请求，
只是卡片上只能显示响应头带回的 `x-quota-*`。

## 批量导入账号

账号文件一行一个，格式：

```
email,password,apiKey,cookie,status,expiresAt,
```

例如：

```
you@example.com,your-password,msk-A-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx,ms_session=mss-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx.1798834805; ms_auth=1,ok,2027-12-02 20:57:35,
```

- `cookie` 里的分号、空格、下划线都原样保留；逗号要用双引号包起来（`"…"`）。
- `status`、`expiresAt`、`password` 可以留空；API key 和 cookie 会按内容自动识别，
  所以 `email,apiKey` 或 `apiKey,cookie` 这种短行也能导入。
- 同一个账号（按邮箱）在文件里出现多次时，后面的覆盖前面的；重复导入只更新，不会多出账号。

### 方式一：插件页面（推荐；服务器上用这个）

插件装好后，侧边栏 **Plugins → MegaSeek 批量导入** 会多出一页：

1. 把账号一行一个粘进文本框（或点「从文件读取」选本地的 txt）；
2. 页面会数出识别到几个账号；
3. 点 **保存并导入**。

页面把文本存进插件选项（`plugins.json` 里本插件那一项的 `options.batch`），
magpie 随即重启插件宿主，Bun 侧把文本合并进 `plugin-auth.json`。
几秒后到 **供应商 → MegaSeek** 就能看到新账号，不需要碰服务器上的任何文件。

- 「清空文本」只清掉 `options.batch`，**已经导入的账号不会被删除**。
- 导入完成后，插件会**自动把 `options.batch` 删掉**，`plugins.json` 里不留账号文本。
- 格式里的 `password` 只用于识别行，**不会写进任何配置**；账号只保留 API key + cookie。
- 页面在沙箱 iframe 里，不能联网，也不会把账号发到别处；导入是 magpie 自己的进程做的。

单个账号登录时也可以直接粘贴整行（`email,password,apiKey,cookie,…`）到 API key 输入框，
插件会自己拆出 key、cookie 和邮箱。

### 方式二：放进插件文件夹

把文件保存成插件目录里的 `accounts.txt`（或 magpie 配置目录里的
`megaseek-accounts.txt`），然后 **插件 → 把 MegaSeek 关掉再打开**。
插件启动时会解析并合并进 `plugin-auth.json`，日志里会写新增/更新了几个账号。

> 插件只在“插件宿主真的加载它”时运行：在应用里开关插件、`magpie plugin login megaseek`
> （按 Ctrl+C 退出即可）、`magpie provider test megaseek`、`magpie quota` 都会触发。
> 一个账号都没有时 `magpie quota` 可能直接跳过插件，这时用前两个命令。

也可以在插件选项里指定文件（绝对路径或相对配置目录的路径）：

```bash
magpie plugin options "<插件的安装路径或包名>" '{"accountsFile":"C:/Users/me/megaseek.txt","verifyOnImport":true}'
```

选项说明：

| 选项 | 默认 | 作用 |
|---|---|---|
| `accountsFile` | 空 | 账号文件路径，可以是字符串或数组 |
| `batch` | 空 | 插件页面保存的批量文本（一般不用手写） |
| `concurrency` | `2` | 每账号最多同时在飞的请求数；套餐的 `concurrency` 更小时取更小的 |
| `rpm` | `0` | 每分钟请求数上限；`0` 表示按套餐（Free = 10），设了就只能更低 |
| `autoImport` | `true` | 启动时自动导入上面这些文件和批量文本 |
| `verifyOnImport` | `false` | 导入后用 API 校验每个账号，结果写进日志 |
| `usageTimeoutMs` | `12000` | 读额度/校验的超时 |
| `baseUrl` | `https://api.megaseek.dev/v1` | 上游地址 |
| `siteUrl` | `https://megaseek.dev` | 控制台/额度站点 |

### 方式三：命令行导入（可校验、可 dry-run）

```bash
cd magpie-plugin-megaseek
node import.mjs accounts.txt --verify
# 或者用 magpie 自带的 bun
bun import.mjs accounts.txt
```

导入器会：

1. 解析每一行，报告坏行；
2. `--verify` 时先用 `GET /v1/models` 校验 key，再用 cookie 读一次额度；
3. 合并进 `plugin-auth.json`（自动备份成 `plugin-auth.json.megaseek.bak`），
   第一个账号占 `megaseek`，其余是 `megaseek#xxxxxx`；
4. 已存在的账号按 accountId/邮箱原地更新，不产生重复账号。

`--dir` 指定 magpie 配置目录（默认自动找 `$XDG_CONFIG_HOME/magpie`、
`~/.config/magpie`、`%APPDATA%\magpie`、`%LOCALAPPDATA%\magpie`）。
也可以从 stdin 读：

```bash
cat accounts.txt | node import.mjs -
```

### 方式四：一个账号一个账号登录

`magpie plugin login megaseek`，每个账号登录一次即可，magpie 会存成
`megaseek#xxxxxx`。

## 额度与并发怎么算

| 卡片 | 来源 |
|---|---|
| 今日 tokens | `/api/customer/me` 的 `quota.used` / `limits.daily_tokens`，重置时间 `quota.reset_at`（00:00 UTC） |
| 并发 | 套餐的 `limits.concurrency` 和插件选项 `concurrency`（默认 2）取小的；「在飞」是真实在途数 |
| RPM | 套餐的 `limits.rpm`（默认 10）和插件选项 `rpm` 取小的；「已用」是最近 60 秒真实发出的请求数 |
| 套餐 / 到期 / 余额 | `limits.plan_id`、`account.plan_expires_at`、`account.balance_cents` |

请求返回的 `x-quota-limit`、`x-quota-used`、`x-quota-remaining`、`x-quota-reset`
也会被记住；cookie 读不到（或没填）时就用最近一次响应头里的数字。

并发和 RPM 都发生在插件自己的 `fetch` 里：每个账号最多 `concurrency` 个在途请求（默认 **2**，
套餐上限更小就取更小的），最近 60 秒最多 `rpm` 次请求（默认按套餐，Free = **10**）。
多出来的排队，等前一个结束或窗口滑动（agent 取消时也会从队列里移除）。
要放宽就改大选项，例如：

```bash
magpie plugin options "<插件的安装路径或包名>" '{"concurrency":5,"rpm":10}'
```

所以不会把上游打到 429，也不会占着 magpie 的 `maxConcurrency` 名额空转。

## 兼容性

- OpenCode：本插件只用 `config` / `auth` / `provider` / `chat.headers` 这些钩子，
  `magpie.*` 字段 OpenCode 会忽略，所以也能直接给 OpenCode 用。
- 一个 magpie 账号 = 一个 MegaSeek 账号（email + key + cookie），账号之间不合并额度。
- 请求走用户在供应商/MegaSeek 上设置的代理；回环地址不走代理。

## 安全

`plugin-auth.json` 里只保存 API key 和 session cookie（文件权限 0600）。
格式里的 `password` 不写入；插件页面粘贴的文本在导入后自动删掉。
插件的包/文件夹里不含任何账号，`accounts.txt` 和 `plugin-auth.json` 都在 `.gitignore` 里。
cookie 等于账号登录态，别提交到仓库、别贴到聊天里。导入器不会把账号内容打印出来
（只显示 key 的前 10 位和后 4 位）。

## 目录

```
index.mjs             插件入口（config / auth / provider 钩子）
lib/megaseek.mjs      MegaSeek 接口：/v1/models、/api/customer/me、x-quota-* 头
lib/accounts.mjs      账号行解析、plugin-auth.json 合并
lib/gate.mjs          每账号并发闸门 + RPM 滑动窗口限流
import.mjs            批量导入命令行
page/                 插件页面（粘贴/选文件 → plugins.json options.batch）
accounts.example.txt  账号文件示例
test/run.mjs          解析与合并的单元测试
```
