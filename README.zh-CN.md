# Air Radar

[English](README.md)

为你的 AI 助手提供公司和经济研究：数据来自官方公开来源，并用通俗的语言解读。每个回答都注明日期和来源。

- **服务器地址：** `https://airradar.pro/api/developer/mcp/public`（Streamable HTTP）
- **登录：** 研究工具不需要登录。免费的 Air Radar 账户可以保存自选股、邮件提醒、决策笔记和研究内容，并搜索整个美国市场，首次使用时应用会请你登录。
- **权限：** 研究工具只读。经你允许后，账户工具可以修改你的自选股、邮件提醒、市场监测、已保存的决策和研究内容。任何工具都不能下单或转账。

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

使用免费账户还可以：

| 工具 | 作用 |
| --- | --- |
| `get_watchlist` | 查看自选股 |
| `add_to_watchlist` | 添加公司 |
| `remove_from_watchlist` | 移除公司 |
| `check_watchlist_changes` | 自上次查看以来的新财报、重要事件和内部人士交易 |
| `save_decision` | 记录你对一家公司的决定和理由 |
| `review_decisions` | 对照公司之后公布的业绩，回顾你的决定 |
| `delete_decision` | 删除一条已保存的决定 |
| `get_daily_check` | 每日一次的简短检查：自选公司的新消息、需要回顾的决定，以及未来两天的重要美国经济数据 |
| `set_company_alerts` | 公司公布业绩、发生重要事件或内部人士交易时，用邮件通知你 |
| `get_company_alerts` | 查看已设置的邮件提醒 |
| `remove_company_alerts` | 取消邮件提醒 |
| `save_research` | 把研究内容保存到你的账户 |
| `get_saved_research` | 查看已保存的研究内容 |
| `delete_research` | 删除一条研究内容 |
| `review_portfolio` | 一次检查最多 40 家公司，指出哪些需要细看 |
| `search_market` | 按增长、利润、规模、现金与债务、内部人士买入，筛选约 3,700 家美国公司 |
| `get_market_events` | 全市场的财报重述、更换审计师、破产、高管变动、并购和业绩公告 |
| `get_investor_holdings` | 38 家大型投资机构公布的持仓，以及买入和卖出 |
| `get_risk_changes` | 公司年报中新增和删除的风险 |
| `set_market_watch` | 持续搜索，有新结果时用邮件通知你 |
| `get_market_watches` | 查看市场监测 |
| `remove_market_watch` | 停止一项市场监测 |
| `get_account_status` | 你的方案、已用名额和每次显示的数量 |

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
