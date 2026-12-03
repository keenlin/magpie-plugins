# marvis-proxy-magpie-plugin

把 [Marvis Proxy](https://github.com/yy158358/Marvis-proxy-public) 作为供应商接进 [Magpie](https://github.com/yetone/magpie) 的插件。

安装后 Magpie 会多出一个 `Marvis Proxy` 供应商，Agent 里可以选 `marvis/<模型>`；模型列表从本地反代的 `/v1/models` 实时读取，登录时填的 API Key 会加到每个请求上。

## 安装

```sh
magpie plugin add github:yy158358/marvis-proxy-magpie-plugin
magpie plugin login marvis
```

`magpie plugin login marvis` 会问你要 API Key——填 Marvis Proxy 控制台「密钥」页里新建的那把（`mvk_…`）。也可以直接在 Magpie 窗口的**插件**页里添加这个插件再登录。

确认装好了：

```sh
magpie plugin            # marvis (Marvis Proxy, 6 models)  signed in
magpie provider test marvis
```

## 前提

- 机器上有 **Python 3** 和 `tar`（Windows 10 自带；macOS 不支持，见下）。
- 插件和反代在**同一台机器**上（插件里写死的是回环地址）。
- Marvis Proxy 不需要提前装：插件会自己部署。

## 自动部署

插件第一次加载时会检查 `127.0.0.1:8088/health`。不通的话：

1. 拉取 [Marvis-proxy-public](https://github.com/yy158358/Marvis-proxy-public) 的最新 Release（`tar.gz`）；
2. 解压到 `~/.marvis-proxy`（可用 `MARVIS_PROXY_HOME` 改）；
3. 用 `python3 serve.py` 在后台启动，端口取你配置里的端口；
4. 轮询 `/health`，最多等 20 秒。

已经装过但没在跑，就只做第 3、4 步。

不想要这个行为：

```sh
MARVIS_PROXY_AUTODEPLOY=0 magpie
```

**部署不等于能用**：Marvis Proxy 自己的账号（cookie）和设备指纹（`qimei36`）必须你在它的控制台里配置，插件不会也不能替你登录。新装好的实例 `accounts` 是 0，打开 `http://127.0.0.1:8088` 控制台加号、填指纹之后才能出结果。

macOS 上 Marvis Proxy 本身不支持，插件会直接拒绝部署；Windows 用系统自带的 `tar.exe` 解包。

端口不是 8088，或者反代在另一台机器上，设环境变量再启动 Magpie：

```sh
MARVIS_PROXY_BASE=http://192.168.1.20:8088 magpie
```

（远端时记得把 Marvis Proxy 的 `config.json` 里 `host` 改成 `0.0.0.0`。）

## 这个插件做了什么

| 钩子 | 行为 |
| --- | --- |
| `config` | 注册 `marvis` 供应商，模型列表来自 `/v1/models`（读不到时退回一个内置条目） |
| `auth.loader` | 给每个请求加 `Authorization: Bearer <你的 key>`，发往本地反代 |
| `provider.models` | 登录后再问一次 `/v1/models`，拿到真实模型和能力标记（工具调用、推理、图片） |

插件本身不缓存、不代理、不记录任何内容；你的 key 只发给 `127.0.0.1:8088`。

## 不用插件也可以

Magpie 的「自定义 provider」直接填下面三个字段同样能用，插件只是省掉手动填、并让模型列表自动跟着反代走：

| 字段 | 值 |
| --- | --- |
| OpenAI Chat Base URL | `http://127.0.0.1:8088/v1` |
| Anthropic URL | `http://127.0.0.1:8088` |
| Responses URL | 留空 |

## 许可

MIT
