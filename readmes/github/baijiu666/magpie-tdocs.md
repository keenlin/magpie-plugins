# magpie-tdocs

Magpie 的腾讯文档 AI provider。

## 使用须知

- 权利人、原作者或任何人不希望被使用，请通过本仓库 Issues 或 PR 联系维护者。
- 仅供个人学习、研究与自用，限本人真实账号及授权账号；禁止商业转售、共享账号、批量注册、刷取奖励；遵守腾讯文档与 Magpie 条款，账号、额度与数据风险自担。
- 本项目是独立第三方实现，与腾讯官方无关。

## 安装

```bash
magpie plugin add github:baijiu666/magpie-tdocs
```

## 使用

- 浏览器登录：打开 https://docs.qq.com/desktop（受控一次性窗口），聊天经 `agentgateway` SSE；模型目录读取 `GET /api/v6/agentgateway/models?channel=home`，当前 16 个模型。
- 工具调用为 JSON 格式转换器提示词模拟，带一次性 `request_id` 与标签转义。
- 支持图片内联/上传、每日签到任务、额度卡片与导出账号；实现依据与逆向对账见 `docs/reverse/tdocs/`。

## 模型与计费

- 16 个：`auto`、`hy4std`、`hy4flash-free`、`minimax-m4`、`deepseek-v4.1-flash`、`glm-5.4`、`glm-5.3`、`glm-5.3-flash`、`glm-5.2`、`minimax-m3.1-flash`、`kimi-k3.1-pro`、`kimi-k3-2`、`kimi-k2.8-preview`、`deepseek-v4-pro`、`step-5`、`mimo-v2.6-pro`。
- 无促销时 `rate` 取目录 `billing.multiplier`（>0 才写）；`auto` 倍率浮动不写 `rate`；`hy4flash-free` 标 `free: true`（目录倍率 0，实测 0 积分）。
- 促销徽章每次从目录 `badges` 读取，当前 16 个 `badges: []`。`limited_free`（限时免费）→ `free: true`，`original_multiplier > 0` 时写 `rateWas`，不写 `rate`、不加计费 tag；`night_discount`（夜间折扣）不标 `free`，`rate` 用折前 `original_multiplier`（无效则 `multiplier`），不写 `rateWas`。两种并存按限时免费（倍率不冲突时）；`limited_free` 遇正 `multiplier` 冲突时不标 `free`、按 `billing` 保守展示；未知徽章忽略。
- `hy4flash-free` 是目录倍率 0 + 实测 0 积分的永久免费模型；`limited_free` 是限时促销，以目录 `badges` 为准，撤下后下一轮刷新恢复报价。两种促销无真实目录样本，仅 fixture 测试，未实测。`limit.context` 取 `context_windows` 最大档与 `max_input_tokens` 的较大值，`limit.input=max_input_tokens`；`variants` 取 `thinking_levels` 全档 + `default_thinking_level`（`auto`、`mimo-v2.6-pro` 的默认 `high` 也建档），`can_disable_thinking:true` 才加 `disabled`（当前全 false）。`limit.output` 只在有依据时写：`hy4std` 64000（TokenHub Hy4 模型页 `maxOutputToken:64k`）、`hy4flash-free` 40000（旧 hy4 实测 39,973 tokens 截断）；其余 14 个不写并标未测。目录缓存 5 分钟；`refresh` 强制刷新，失败回退上次目录并显示原因。

## 已知限制

- 工具调用为 JSON 格式转换器提示词模拟，非原生 tools；仅 `deepseek-v4.1-flash`、`deepseek-v4-pro` 声明 `toolcall`（旧实测），其余 14 个未测不声明。
- 16 个模型上下文边界未逐模型压测；`limit.output` 只有 `hy4std`（上游模型文档）与 `hy4flash-free`（旧实测）；其余 14 个无接口/JS 定义、未实测，不写 `limit.output`；`context_window` 未证明生效，插件不发；`can_disable_thinking:true` 分支未实测。
- 服务端自有 `TOOL_CALL_*` 事件忽略；无视频生成。

## 许可

MIT
