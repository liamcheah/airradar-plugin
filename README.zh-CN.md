# Air Radar

[English](README.md)

为你的 AI 助手提供公司和经济研究：数据来自官方公开来源，并用通俗的语言解读。每个回答都注明日期和来源。

- **服务器地址：** `https://airradar.pro/api/developer/mcp/public`（Streamable HTTP）
- **登录：** 不需要
- **权限：** 只读。不能下单、转账或修改任何账户。

## 可以这样问

- Air Radar 今天怎么看苹果公司？为什么？
- 英伟达还在增长吗？给我看最新业绩。
- 比较苹果、微软和好市多的增长、利润率和负债。
- 特斯拉最近向 SEC 报告了哪些重要事件？
- 本周有没有公司高管买入自家公司的股票？
- 未来两周有哪些重要的美国经济数据公布？目前通胀如何？

## 工具

| 工具 | 返回内容 | 官方来源 |
| --- | --- | --- |
| `search_companies` | 按公司名称查找股票代码 | SEC |
| `get_company_report` | 公司综合报告：业绩强、中或弱，附依据、近期变化和后续关注点 | SEC |
| `get_company_financials` | 收入、利润、利润率、增长、现金和负债 | SEC |
| `compare_companies` | 并排比较 2 至 5 家公司 | SEC |
| `get_company_filings` | 近期公告及其含义 | SEC |
| `get_insider_trades` | 公司内部人士的买卖记录 | SEC |
| `get_treasury_yields` | 美国国债收益率曲线及其变化 | 美国财政部 |
| `get_exchange_rates` | 约 30 种货币的每日参考汇率 | 欧洲央行 |
| `get_futures_positioning` | 大型投机者在 24 个期货市场的持仓 | CFTC |
| `get_economic_calendar` | 即将公布的美国经济数据和美联储决议 | BLS、BEA、美国人口普查局、美联储 |
| `get_economic_indicators` | 美国通胀、就业、工资和利率 | BLS、美联储 |

Air Radar 是独立服务，未获上述任何机构认可或背书。

## 安装

在应用的 MCP 设置中添加上面的服务器地址即可，类型选择 Streamable HTTP。工具说明见 https://airradar.pro/mcp/public-data（英文）。

Qwen Code：

```
qwen extensions install liamcheah/airradar-plugin:airradar-market-intelligence
```

## 限制

公司数据只涵盖向美国 SEC 提交报告的公司，部分外国公司只公布年度数据。不提供实时价格、预测、交易信号或投资建议。

## 隐私

本插件不会在你的电脑上运行任何代码。你的助手只会把工具参数（例如股票代码）发送给 Air Radar。隐私政策：https://airradar.pro/privacy

## 支持

support@airradar.pro
