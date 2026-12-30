# magpie-doubao-z

[![GitHub](https://img.shields.io/badge/GitHub-starandstill%2Fmagpie--doubao--z-181717?logo=github&style=flat-square)](https://github.com/starandstill/magpie-doubao-z)


把 **豆包（Doubao 个人版）** 的订阅 / 免费体验额度接成 [magpie](https://usemagpie.ai) 网关上的一组模型。

走的是**豆包桌面客户端实际使用的 AOP / SamanthaDoubao 协议通道**（抓包证实为 `POST https://www.doubao.com/chat/completion` 的 SSE 补丁流，配合 `/alice/user/launch`、模型菜单 SSR 与积分额度接口），**不是网页额度订阅**，也不依赖网页端的额度换算。

本项目 fork 自 [bowen-ye/magpie-doubao-work-auth](https://github.com/bowen-ye/magpie-doubao-work-auth)（原项目针对豆包工作），把协议参数、模型菜单、额度解析和本机客户端读取改成了个人版豆包桌面端实测可用的形态。

> 非官方插件，与字节跳动 / 豆包无关。接口来自本机 Reqable 抓包与实测，可能随客户端更新失效。

---

## 特性

- **桌面端 AOP / Samantha 协议**：`aid=582478`、`channel=win`、`doubao_device_platform=desktop`、`web_platform=desktop`、`runtime=web`、`SamanthaDoubao/<版本>` UA、SSE 补丁流。
- **实时模型菜单**：模型不是写死的，每次从账号 `/chat` 页 SSR 的 `modeSelectData` 现取，并和内置基线合并。当前测试的免费账号能看到 19 个模型（自动、豆包 2.2 Turbo、DeepSeek V4.1 Flash、豆包 2.1 Lite、Kimi K3.2 / K3.1 Pro、Qwen 4 Max、GLM 5.4、MiniMax M4、MiMo V2.6、Step 5 等，具体以你账号为准）。
- **真实倍率**：豆包返回的 `tag_list` 映射为 magpie 模型徽章（例如 `0.01x`、`0.08x`、`0.46x`；免费档显示为不计费）。
- **完整对话**：OpenAI 兼容 `/v1/chat/completions`、`/v1/responses`，流式/非流式、工具调用、`reasoning_content` 思考过程、图片输入（`image_url` 内联或远程）。
- **多账号**：每个账号独立保存凭据，凭据进插件保管库；支持 magpie 的故障切换 / 轮询。
- **额度与签到状态**：订阅额度、活动赠送额度、积分余额分开显示；签到只读状态，不代签（网页侧代签会消耗当天额度且不可回滚）。
- **即用即焚的会话**：每个请求创建临时会话，结束自动删除，不弄脏客户端侧边栏。
- **登录方式**：
  - 粘贴 Cookie（跨平台，最省事）
  - 临时浏览器窗口登录并自动抓 Cookie
  - 读取本机已登录的豆包桌面客户端（Windows / macOS；Windows 客户端运行时用 VSS 卷影快照读 Cookies）

## 安装

从 GitHub 安装（推荐，公开仓库）：

```sh
magpie plugin add github:starandstill/magpie-doubao-z
```

想锁定版本可以加 tag，例如 `github:starandstill/magpie-doubao-z#v0.1.0`。

本地开发时在仓库目录执行：

```sh
magpie plugin add ./magpie-doubao-z
```

装完先登录一次（交互式选择登录方式）：

```sh
magpie plugin login doubao
```

或者直接粘贴 Cookie / 从客户端读取（按提示输入）：

```sh
magpie provider test doubao     # 发一条测试对话
magpie quota doubao             # 看积分 / 活动赠送额度 / 签到
magpie models                   # 看 doubao/<model> 列表
```

magpie 的插件宿主默认开启时使用系统代理环境变量；如果访问豆包失败，检查 `HTTP_PROXY` / `HTTPS_PROXY` 是否指向可用代理。插件自己的 `fetch` 走宿主环境。

改完插件代码后，在 magpie 的插件页关掉再打开（或重启 magpie）即可重载。

## 登录方式

| 方式 | 需要客户端 | 说明 |
| --- | --- | --- |
| 粘贴豆包 Cookie | 不需要 | 从开发者工具或抓包复制完整 Cookie，至少包含 `sessionid` 或 `sessionid_ss`。`device_id` / `web_id` / `ttwid` 缺失时由 `/alice/user/launch` 补齐，`s_v_web_id` 作为指纹。 |
| 用浏览器登录豆包 | 不需要 | 插件开一个带调试端口的 Chrome / Edge 窗口，你登录后自动读取 Cookie。 |
| 从豆包客户端读取 | 需要已登录豆包客户端 | 数据目录留空会自动查找 `%LOCALAPPDATA%\Doubao\User Data` 等位置。客户端开着时 Cookies 被独占锁住，插件会用 VSS 卷影快照读取（需要管理员权限）；非管理员可先完全退出客户端，或改用粘贴 Cookie。 |

导入时会把 Cookie 存进插件自己的保管库（Windows DPAPI 加密；其他平台本地 key + AES-256-GCM）。之后客户端退出登录、切号或卸载都不影响已导入账号；凭据在服务端过期时才需要重新登录。

## 模型与倍率

模型菜单从 `https://www.doubao.com/chat` 的 SSR HTML 里解析，并与内置基线取并集；账号没订阅时也有基线可用。当前抓到的免费账号菜单示例：

| 模型 | 倍率 | 上下文 |
| --- | --- | --- |
| 自动 (`auto`) | 免费档 | 256K |
| 豆包 2.2 Turbo (`seed-2-2-preview`) | 0.05x | 256K |
| DeepSeek V4.1 Flash (`deepseek-v4-1-flash`) | 0.01x | 300K |
| 豆包 2.1 Lite (`seed-lite-7b`) | 0.01x | 256K |
| Kimi K3.2 Flash (`kimi-k3-2-flash`) | 0.08x | 300K |
| Kimi K3.1 Pro / 高速 | 0.95x / 1.44x | 300K |
| Qwen 4 Max / Qwen 3.8 Max / Qwen 3.8 Flash | 0.47x / 0.74x / 0.05x | 300K |
| GLM 5.4 / 5.3 / 5.3 Flash | 0.80x / 0.80x / 0.08x | 300K |
| DeepSeek V4 Pro | 0.46x | 300K |
| MiniMax M4 / 高速 | 0.38x / 0.76x | 300K |
| MiMo V2.6 Pro / Flash | 0.07x / 0.03x | 300K |
| Step 5 | 0.38x | 300K |

倍率是相对订阅的扣费系数，不是每百万 token 单价；magpie 的 `cost` 一律填 0，倍率放在 `rate` 字段渲染成徽章。模型 ID 做了稳定化处理，上游 key 写法变化不会让列表重复。

## 额度

`magpie quota doubao` 会请求：

- `/alice/commerce/sale/subscription/quota/summary/`，`{"product_line":"membership"}`：当前套餐、积分余额（`quota_remaining_amount`）、活动赠送额度、到期时间
- `/alice/commerce/sale/subscription/overview/`：套餐名与赠送权益
- `/alice/commerce/marketing/card/list/`：活动赠送卡
- `/alice/ug/campaign/v3/detail/`：只读签到状态

免费账号的额度通常显示为「免费体验 / 活动赠送额度」，例如：

```
doubao · 免费体验 · 鉄頭  subscription  活动赠送额度 不足 1 / 8,566 积分  每日签到（今日已签 连续 21 天）
```

服务端用字符串 `"<1"` 表示用量不足 1，插件按「不足 1」显示；`used_percent` 仍按服务端值展示进度。签到只展示状态，不代签。

## 协议细节（实测）

请求 `/chat/completion` 时使用的桌面端查询参数：

```
aid=582478 & real_aid=582478 & channel=win & client_platform=pc_client
device_platform=web & doubao_device_platform=desktop & web_platform=desktop
runtime=web & runtime_version=3.52.1 & pkg_type=release_version
version_code=20800 & samantha_web=1 & use-olympus-account=1
pc_version=2.43.6 & doubao_pc_version=2.43.6
os=windows & language=zh & chromium_version=147.0.7727.149
web_id / device_id / tea_uuid / fp / ttwid / web_tab_id / tz_name
```

请求头带 `Cookie`、`Agw-Js-Conv: str`、`Origin/Referer: https://www.doubao.com`，UA 为 `... Chrome/147.0.7727.149 Safari/537.36 SamanthaDoubao/2.43.6`。

流式返回是 SSE 事件（`SSE_ACK` / `FULL_MSG_NOTIFY` / `STREAM_CHUNK` / `STREAM_TIMEOUT_CONTROL` / `SSE_REPLY_END`），正文和思考过程通过 `STREAM_CHUNK` 的 `patch_op` 增量补丁下发；插件在 `lib/stream.mjs` 中按补丁语义还原。token 用量来自流内 `patch_object=50` 的 `context_window_usage` 上报值，上游自身还会额外拼约 1.2 万 token 的上下文。

## 已知边界

- 非官方接口，豆包客户端版本升级可能改变参数或事件格式；当前按 2.43.6 桌面端抓包适配。
- 工具调用是提示词模拟（上游 `/chat/completion` 不提供原生 tools / function calling），复杂工具调用可能不如原生 API 稳。
- 采样参数（`temperature` / `top_p` / `stop` 等）上游没有对应字段，会被忽略。
- 模型上下文长度由账号菜单决定（豆包系 256K，部分第三方 300K）。
- 网页侧签到不可用且代签会消耗当天额度，插件只读签到状态。
- Linux 只支持「粘贴 Cookie」；浏览器登录和读取桌面客户端只在 Windows / macOS 提供（macOS 未在本机实测）。
- 读取 Windows 客户端 Cookies 时的 VSS 快照需要管理员权限；否则请退出客户端后读取，或粘贴 Cookie。

## 文件结构

```
index.mjs                 插件入口：config / auth（登录、loader、usage、checkin）/ provider.models
lib/session.mjs           桌面会话、Cookie jar、launch、请求头、模型菜单 / 额度请求
lib/models.mjs            SSR 模型菜单解析、基线合并、magpie 模型形状
lib/protocol.mjs          OpenAI 请求 → 豆包提示词；工具调用 / 图片 / 压缩
lib/stream.mjs            SSE 补丁流解析、正文 / 思考 / 工具调用 / token 用量
lib/chat.mjs              /chat/completions 与 /responses 入口
lib/desktop.mjs           读取豆包客户端 Cookies（DPAPI + SQLite + VSS 快照）
lib/sqlite.mjs            极简 SQLite 读取器（含 WAL）
lib/vault.mjs             凭据保管库（DPAPI / AES-256-GCM）
lib/quota.mjs             积分 / 活动赠送 / 签到状态 → magpie usage
lib/checkin.mjs           签到只读与（已保留的）签到接口封装
lib/cookie-import.mjs     Cookie 头解析与设备标识推断
lib/cdp.mjs               临时 Chrome / Edge 调试端口登录
lib/image*.mjs            图片上传与格式识别
lib/diagnostics / errors / paths / lease / context / verify
```

## 致谢与许可

基于 [bowen-ye/magpie-doubao-work-auth](https://github.com/bowen-ye/magpie-doubao-work-auth)（MIT）修改；原作者与社区贡献者见 [CREDITS.md](CREDITS.md)。本 fork 的改动：

- 桌面协议参数改为个人版豆包桌面端（`aid=582478`、`channel=win`、`SamanthaDoubao` UA 等）
- 修正额度中 `"<1"` 用量的展示
- 客户端 Cookies 读取增加 VSS 卷影快照（客户端运行时可用），并允许 `web_id` 缺失时由 `launch` 补齐
- 项目名、包名改为 `magpie-doubao-z`，provider id 为 `doubao`
- 数据目录改为 `magpie-doubao-z`，并保留对旧环境变量 `DOUBAO_WORK_*` 的兼容

许可证：MIT，见 [LICENSE](LICENSE)。
