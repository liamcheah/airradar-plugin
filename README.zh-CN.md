# Air Radar

[English](README.md)

为你的 AI 助手提供最新的市场研究数据：股票、ETF、指数、外汇、大宗商品、债券收益率和加密货币。每个结论都附有依据和测量时间。

- **服务器地址：** `https://airradar.pro/api/developer/mcp`（Streamable HTTP）
- **登录：** 不需要
- **权限：** 只读。不能下单、转账或修改任何账户。

## 可以这样问

- 从昨天到现在，哪些股票和大宗商品的趋势发生了变化？
- 英伟达现在走势如何？依据是什么？
- 比较苹果、微软和黄金的趋势和波动率。
- 本周有没有公司高管买入自家公司的股票？
- 未来 7 天有哪些重要的经济事件？

## 工具

| 工具 | 返回内容 |
| --- | --- |
| `get_market_radar` | 哪些市场在上涨、横盘或下跌，以及有哪些变化 |
| `get_asset_outlook` | 单个市场的趋势判断及其依据 |
| `compare_assets` | 并排比较 2 至 6 个市场 |
| `get_ai_council` | 多个 AI 模型对同一组事实的看法，以及分歧所在 |
| `get_insider_trades` | 美国上市公司内部人士的买卖记录，来自 SEC 公开文件 |
| `get_economic_calendar` | 即将公布的经济事件 |
| `get_market_news` | 近期新闻标题，附来源和链接 |
| `get_daily_brief` | 今日市场简报 |
| `search_assets` | 按名称查找正确的代码 |

## 安装

在应用的 MCP 设置中添加上面的服务器地址即可，类型选择 Streamable HTTP。各应用的步骤见 https://airradar.pro/mcp（英文）。

Qwen Code：

```
qwen extensions install liamcheah/airradar-plugin:airradar-market-intelligence
```

## 说明

数据只描述当前状况，不是预测、交易信号或投资建议。

## 隐私

本插件不会在你的电脑上运行任何代码。你的助手只会把工具参数（例如股票代码或搜索词）发送给 Air Radar。隐私政策：https://airradar.pro/privacy

## 支持

support@airradar.pro
