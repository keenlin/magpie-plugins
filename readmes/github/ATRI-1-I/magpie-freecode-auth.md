# magpie-freecode-auth

[![GitHub Stars](https://img.shields.io/github/stars/ATRI-1-I/magpie-freecode-auth?style=flat-square)](https://github.com/ATRI-1-I/magpie-freecode-auth/stargazers)
[![License: MITNC-1.0](https://img.shields.io/badge/license-MITNC--1.0-blue.svg)](./LICENSE)
[![Magpie Plugin](https://img.shields.io/badge/Magpie-Plugin-purple.svg)](https://usemagpie.ai)

为 [Magpie](https://usemagpie.ai) 和 [OpenCode](https://opencode.ai) 接入 freecode 的免费模型。

无需安装或运行 freecode 桌面端，通过浏览器登录后即可使用账户中的免费额度。

## 功能

- 浏览器登录 freecode，无需桌面应用
- 自动读取账户可用的免费模型
- 支持在 Magpie 和 OpenCode 中使用
- 登录过期后自动续期
- 查看账户今日剩余免费额度
- 在账号并发上限时自动排队和重试
- 支持 Windows 导入已有桌面端登录
- 支持自定义 API 和登录服务地址

## 优势

- 安装简单，直接从 GitHub 使用
- 无需单独启动桌面端
- 自动同步账户中的模型
- 支持跨平台浏览器登录
- 登录后自动处理续期
- 可在 Magpie 中直接查看模型和额度

## 安装

```sh
magpie plugin add github:ATRI-1-I/magpie-freecode-auth
magpie plugin login freecode
magpie provider test freecode
```

本地目录安装：

```sh
magpie plugin add ./magpie-freecode-auth
```

## 登录

运行登录命令后，Magpie 会打开 freecode 的浏览器登录页面：

```sh
magpie plugin login freecode
```

确认登录后，插件会自动保存登录状态并同步可用模型。

Windows 用户如果已经登录了 freecode 桌面端，也可以导入现有登录：

```sh
magpie plugin login freecode --desktop
```

## 模型

插件会从账户获取可用模型，常见模型包括：

- `freecode/free`：DeepSeek 4.1 Flash
- `freecode/muse-ember`：Muse Ember
- `freecode/gemini-neon`：Gemini Helium

地区不可用的模型会标记为需要海外网络。

## 查看额度

```sh
magpie quota freecode
```

## 自定义服务地址

```sh
magpie plugin options magpie-freecode-auth '{"api":"https://api.example","auth":"https://auth.example"}'
```

## 协议

[MIT + NO CLAUDE License (MITNC-1.0)](./LICENSE)，SPDX 标识为 `LicenseRef-MITNC-1.0`。

## 免责声明

本项目为非官方插件，与 freecode、Magpie 或 OpenCode 没有关联，也不代表其认可或支持。使用本插件即表示您自行承担相关风险，并应遵守适用服务条款和当地法律法规。
