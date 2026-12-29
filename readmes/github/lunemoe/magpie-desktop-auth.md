# magpie-desktop-auth

[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-blue.svg)](./LICENSE)
[![Magpie Plugin](https://img.shields.io/badge/Magpie-Plugin-purple.svg)](https://usemagpie.ai)

通用 Magpie 桌面会话授权桥接插件：浏览器设备码登录、DPoP 绑定令牌、自动续期、多账号并发隔离、额度窗口和按账号路由。适合接入采用同类桌面会话协议的自建或第三方服务。

公开仓库只包含通用传输与 Magpie 集成代码。真实服务的域名、请求头、客户端标识、模型、提示文案等全部放在独立的私有协议配置中，不进入公开代码、文档或提交历史。

## 工作方式

- `index.mjs`：通用 Magpie 插件、OAuth 设备流程、刷新锁、DPoP、账号槽位与流式响应处理。
- `profile.mjs`：协议配置加载器。按以下顺序寻找配置：
  1. 插件选项 `profile`（对象或 JSON 字符串）
  2. 插件选项 `profileFile` 或环境变量 `MAGPIE_DESKTOP_AUTH_PROFILE`
  3. 仓库根目录下的 `profile.local.json`（已加入 `.gitignore`）
  4. 本机 `gh` 登录可读的私有 GitHub 配置仓库，默认读取 `lunemoe/magpie-desktop-auth-profile` 的 `profile.json`
- `profile.example.json`：不含真实信息的配置示例，可用于自建协议或本地模拟。

如果不需要公开仓库安装，也可以直接把 `profile.local.json` 放在插件目录中。公开仓库安装时，只需本机 `gh` 已登录且能读取私有配置仓库。

## 安装

前置条件：Magpie，以及已登录并有权读取私有配置仓库的 `gh` CLI。

```sh
magpie plugin add github:lunemoe/magpie-desktop-auth
magpie plugin login desktop-auth
magpie provider test desktop-auth
```

首次加载时 Magpie 会自动准备其 Bun 插件运行时。安装后可检查插件是否已加载：

```sh
magpie plugin list --json
```

从本地源码安装：

```sh
magpie plugin add /absolute/path/to/magpie-desktop-auth
magpie plugin login desktop-auth
magpie provider test desktop-auth
```

当前目录就是项目根目录时，也可以运行 `magpie plugin add .`。

## 私有协议配置

公开仓库的默认行为是在找不到本地配置时，通过本机 `gh` 读取私有仓库 `lunemoe/magpie-desktop-auth-profile` 中的 `profile.json`。可以用环境变量或插件选项覆盖：

```sh
export MAGPIE_DESKTOP_AUTH_PROFILE_REPO=owner/private-profile-repo
export MAGPIE_DESKTOP_AUTH_PROFILE=/absolute/path/profile.local.json
export MAGPIE_DESKTOP_AUTH_DEBUG=1
```

也可以把配置放在插件目录的 `profile.local.json`，或通过 Magpie 插件选项传入路径。本地安装时，Magpie 用实际登记路径识别插件（可在 `magpie plugin list --json` 的 `plugins[].spec` 查看）：

```sh
magpie plugin options <installed-spec> '{"profileFile":"/absolute/path/profile.local.json"}'
```

配置字段可参考 [profile.example.json](./profile.example.json)。核心字段包括：

- `serviceName`、`helpUrl`：界面显示名称与帮助地址
- `api`、`auth`、`clientId`、`scope`
- `tokenPath`、`deviceCodePath`、`serverTimePath`、`usagePath`、`fundedModelsPath`、`sessionPath`、`inferenceBase`、`turnPath`
- `userAgent`、`clientVersion`
- `headers`、`flags`、`conversationPrefix`、`turnIdPrefix`
- `installation`、`salts`、`desktopImport`
- `seedModels`、`usage` 显示文案

测试与开发可以使用 `profile` 选项直接传入配置对象；不要将真实配置提交到本仓库。

## 功能

- 浏览器设备码登录，令牌到期自动续期
- 多账号独立登录、额度、并发与刷新锁
- 按剩余额度或轮换方式选择账号（由 Magpie 路由管理）
- 账号忙时排队重试，一个账号失败不影响其他账号
- 自动读取可用模型与每日额度，并展示额外的推广额度窗口
- DPoP 证明、Nonce 挑战与服务器时钟校准
- 推理进度信封拆包、流中断释放账号槽位、可取消的退避等待

## 模型与额度

模型列表来自账号实时读取；如果读取失败，会回退到配置里的 `seedModels`。具体模型 ID 与显示名称由私有配置和服务端决定。

```sh
magpie quota desktop-auth
magpie provider set desktop-auth routing=usage
magpie provider set desktop-auth routing=rotate
```

额度窗口名称与每日/推广窗口的显示文案来自协议配置的 `usage` 字段。

## 开发与验证

测试需要 Node.js 20 或更高版本，不需要真实账号或私有配置。测试通过 `test-profile.mjs` 提供中性的模拟协议，并启动本地模拟授权与推理服务：

```sh
npm test
```

测试覆盖首次登录时钟偏差、DPoP 与机器标识、多账号刷新与并发隔离、推理进度信封、内层 429 重试、流中断释放槽位和取消等待。模拟服务通过不代表线上协议始终不变；实际使用前请运行 `magpie provider test desktop-auth`。

## 常见问题

**插件已加载，但登录提示未加载协议配置？**

插件没有找到 `profile`、本地配置文件或私有配置仓库。检查 `gh auth status`、`gh api repos/lunemoe/magpie-desktop-auth-profile/contents/profile.json`，或在插件目录创建 `profile.local.json`。

**登录提示设备授权未批准？**

按登录页提示先在服务网页完成账号注册或首次设置，再使用同一账号重试。受限账号可能无法完成设备授权。

**模型返回地区限制？**

具体模型是否可用由服务端决定。模型列表仍会显示配置中的种子模型和地区备注；这不一定代表账号没有额度，可尝试其他模型。

**不同账号显示的额度相同？**

服务端可能按设备或出口 IP 共用额度池；插件仍分别保存每个账号的登录状态和并发槽位。

**登录提示 DPoP 或时钟错误？**

插件会优先使用服务器时间校准，并重试正负双方的时钟偏移。若系统时间偏差过大，仍请开启自动校时后重试。

## 安全与隐私

- `profile.local.json`、`*.local.json` 不应提交；仓库的 `.gitignore` 已排除 `profile.local.json`。
- 公开仓库不保存令牌、Cookie、私钥或真实协议配置。令牌由 Magpie 的登录存储管理。
- 请只将私有配置仓库授权给你自己的 `gh` 账号。公开安装依赖本机已有的 `gh` 登录读取私有配置，不会把配置写入公开仓库。

## English

A generic Magpie desktop-session authorization bridge: browser device-code sign-in, DPoP-bound tokens, automatic renewal, isolated multi-account concurrency, quota windows and quota-aware routing.

The public repository contains only generic transport and Magpie integration code. Real endpoints, headers, client identifiers, models and labels live in a separate private protocol profile and never enter public source or history.

### Install

Requires Magpie and a `gh` CLI login that can read the private profile repository.

```sh
magpie plugin add github:lunemoe/magpie-desktop-auth
magpie plugin login desktop-auth
magpie provider test desktop-auth
```

The loader resolves the profile from: plugin option `profile`, `profileFile` / `MAGPIE_DESKTOP_AUTH_PROFILE`, `profile.local.json` beside the plugin, or the private GitHub repository `lunemoe/magpie-desktop-auth-profile` (overridable with `MAGPIE_DESKTOP_AUTH_PROFILE_REPO`). See [profile.example.json](./profile.example.json) for the neutral schema.

### Development

With Node.js 20+:

```sh
npm test
```

The tests use neutral local mock profiles and servers; they do not require a real account. Run `magpie provider test desktop-auth` after installing against the real profile.

## License

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE). SPDX identifier: `LicenseRef-MITNC-1.0`.

## Disclaimer

本项目为非官方社区插件，与 Magpie 无关联，也未获其认可或支持。使用者自行承担风险，并遵守适用法律及所接入服务的使用条款。

This is an unofficial community plugin, not affiliated with or endorsed by Magpie. Use at your own risk and comply with applicable laws and the terms of any service you connect.
