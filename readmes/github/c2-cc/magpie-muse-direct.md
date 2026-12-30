# Muse Direct for magpie

**不运行 muse2api、不需要 Python、不经过中间 API 服务。** 插件在 magpie 的 Bun 宿主里直接通过 Chrome DevTools Protocol（CDP）驱动 Muse 网页，把文本回复转换为 OpenAI Chat Completions / SSE。

> 当前版本：`0.1.0`。首版仅开放纯文本对话，明确关闭结构化工具调用、图片和视频能力。

## 工作方式

```text
Agent → magpie → 本插件 → Chromium CDP → muse.ai/thread/new
```

每个 Magpie 登录账号使用独立的 Chromium BrowserContext，Cookie 不共享。每次请求打开新的 Muse 会话，回复结束后尝试读回轮换后的 Cookie，并写回 Magpie 的账号凭据。

## 必要条件

- 支持 OpenCode v1 供应商插件的 magpie 版本。
- Chromium / Chrome，或者一个可访问的浏览器级 CDP 地址。
- Muse 已登录 Cookie，至少包含有效的 `hatch_sess`。

**“无 muse2api 后端”不等于“无浏览器”。** Chromium 不打进 npm 插件包。桌面端可以由插件自动启动本机已安装的 Chromium；Android 版 Magpie 若无法启动本机 Chromium，则必须提供另一台设备上的 CDP。普通 Android Chrome 默认并不开放 CDP，因此不能承诺在 Android 上只安装本插件即可运行。

## 安装

直接从 GitHub 添加：

```bash
magpie plugin add github:c2-cc/magpie-muse-direct
magpie plugin login muse-direct
```

也可以下载源码后从本地文件夹加载：

```bash
magpie plugin add /绝对路径/magpie-plugin-muse-direct
magpie plugin login muse-direct
```

登录时填写：

1. **Muse Cookie**：支持 `name=value; name2=value2`、浏览器扩展导出的 Cookie JSON 数组，或包含 `cookies` 数组的 JSON。
2. **CDP 地址**：默认 `http://127.0.0.1:9222`。
3. **Chromium 路径**：自动检测失败时填写。
4. **启动方式**：推荐“自动启动本机 Chromium”；已有 CDP 时可选“只连接已有 CDP”。

测试：

```bash
magpie provider test muse-direct
```

然后在 Agent 中选择：

```text
muse-direct/muse-chat
```

## 使用已有浏览器 CDP

在没有显示器的 Linux 环境中，例如：

```bash
chromium \
  --headless=new \
  --remote-debugging-port=9222 \
  --remote-debugging-address=127.0.0.1 \
  --remote-allow-origins='*' \
  --user-data-dir="$HOME/.cache/magpie-muse-chromium" \
  about:blank
```

不要把无鉴权的 CDP 端口暴露到公网。跨设备使用时仅绑定可信内网，或通过 SSH 隧道访问。

## 可选配置

也可以在 `plugins.json` 对应插件项中传入：

```json
{
  "spec": "/absolute/path/magpie-plugin-muse-direct",
  "options": {
    "cdpUrl": "http://127.0.0.1:9222",
    "chromiumPath": "/usr/bin/chromium",
    "autoLaunch": true,
    "headless": true,
    "timeoutMs": 300000
  }
}
```

账号登录时填写的 CDP 地址和 Chromium 路径优先于全局 `options`。

## 验证状态

- 已在 **magpie 0.1.7830** 的真实插件宿主中成功加载，并识别 `muse-direct` 供应商。
- 已使用 **Bun 1.5.0** 完成 4 项自动测试（13 项断言），覆盖插件配置、Cookie 解析、模拟 CDP 对话、Cookie 轮换和 OpenAI SSE。
- 测试命令：`bun test tests/core.test.mjs`。
- **尚未完成真实 Muse 会话测试**：制作环境访问 `muse.ai` 超时且未安装 Chromium，因此实际网页 DOM 兼容性仍需在可用环境中确认。

## 当前限制

- **仅纯文本对话**；图片、文档、视频输入会明确返回不支持。
- **不支持 `tools` / `tool_choice` / 工具结果消息**，不能把它当作工具调用完整的编程模型。
- 不包含 `/images/generations` 和 `/videos` 适配。
- 每个账号同时处理一个请求，避免 Muse 页面和会话互相干扰。
- 依赖 Muse 网页 DOM；上游改版后，输入框、发送按钮或回复气泡选择器可能需要更新。
- 不实现 One-Tap 自动续签；Cookie 失效后需要重新导入。

## 安全说明

Cookie 由 Magpie 保存在插件登录凭据中，本插件不会把 Cookie 发往 Muse 和本机/指定 CDP 之外的服务。不要在 Issue、日志或截图中公开 Cookie、CDP WebSocket 地址和 Magpie 的 `plugin-auth.json`。

## 来源

页面交互思路及部分 DOM 选择器适配自 [czg86389-hub/muse2api](https://github.com/czg86389-hub/muse2api)，原项目采用 MIT 许可证。本插件是独立的 JavaScript/Bun 实现，不导入或运行原项目的 Python 服务。
