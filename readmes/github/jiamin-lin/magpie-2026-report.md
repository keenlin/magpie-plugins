# Magpie 2026 年度报告插件

这是一个独立的 Magpie page 插件。安装后会在 Magpie 窗口中添加一套竖版年度卡片，页面在本机离线运行，读取当前 Magpie 的 `usage:day` 聚合结果，生成 2026 年 1 月 1 日至当前可用日期的年度回顾。

## 一键安装

在 Magpie 中运行：

```text
magpie plugin add github:jiamin-lin/magpie-2026-report
```

也可以打开：

- https://usemagpie.ai/p/github/jiamin-lin/magpie-2026-report
- `magpie://plugin?name=github:jiamin-lin/magpie-2026-report`

## 数据与隐私

- 页面只申请 `usage:day`，使用本机 Magpie 已聚合的请求数、Token、活跃日、模型和 Agent 字段。
- 页面不读取 API 密钥、登录凭据、账号信息或聊天正文，也不发送网络请求。
- 2026 年没有记录时会显示空的年度状态。小时粒度不是 `usage:day` 的返回字段，因此页面不会伪造“最活跃小时”。
- 页面中的费用只使用 Magpie 返回的聚合费用字段。它代表 Magpie 的统计值，不等同于实际账单。

## 页面与素材

页面资源、字体回退、Logo 和音乐都随插件本地打包。模型家族使用本地整理的官方标识资源，缺少对应家族时使用名称徽章。背景音乐和动效支持系统的减少动态效果设置。

“保存卡片”通过 Magpie 的 `magpie.image.save` 桥接保存当前页 PNG。在 Magpie 外部直接打开 `page/index.html` 时不会提供这个桥接，页面仍可浏览，但导出按钮不会写入文件。

## 开发检查

```bash
node --check page/app.js
magpie plugin add ./
```

插件采用 Magpie 官方 page 插件约定，脚本均为本地外部文件，页面不使用 `fetch`、WebSocket、Cookie 或内联脚本。
