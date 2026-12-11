# 期权组合与异动工具参考

以下参考 `futu-mcp` 工具定义；具体能力和实时权限以当前连接的 MCP server 为准。行情和组合报价不代表本插件支持交易。

## 波动率微笑

`quote_option_iv_smile` 必填标的 `symbol`，可选 `expire_time`（`yyyy-MM-dd`，省略时使用最近到期日）和指数标的所需的 `index_option_type`。返回各行权价的看涨、看跌和平均隐含波动率，单位为百分比；支持范围以实际响应为准。

## 期权组合与报价

- `quote_option_strategy_spread`：必填 `symbol`、`expire_time`、`strategy`，获取支持的价差及默认价差；可选 `filter_standard` 和适用的美股指数 `index_option_type`。
- `quote_option_strategy`：上述参数加可选 `spread`，返回组合合约；跨期策略 `strategy=15`（日历）或 `16`（对角）还需 `far_expire_time`。方向不会自动推断。
- `quote_combo_option_quote`：`combo_list` 内每个组合的 `legs` 需明确提供合约 `code`、`quantity` 和 `side`（`BUY`/`SELL`）。仅获取组合行情；返回报价、买卖盘、成交量等，不包含希腊值、IV 或盈亏平衡点。

组合策略支持美股（含部分美股指数期权）和港股股票/ETF 期权，港股指数及日股不支持该组合查询；港股不支持备兑及领口策略。美股备兑行情可包含正股腿，港股组合报价不支持正股腿。多个组合策略的响应打包方式不同，按实际腿列表识别，不能仅凭策略名猜测买卖方向。报价及可用性以实时权限和实际响应为准。

## 衍生品异动

`quote_unusual_derivatives` 必填 `symbol`，可选 `time_range`（自然日，默认 7）、`language_id` 和单个 `analysis_dimensions`。省略筛选器查询所有维度；多个指定维度分别查询，不假设 MCP 参数接受数组。需要相应实时行情权限；`data.code=1` 且内容为空表示窗口内无异动。异动摘要不等于交易建议或实际订单。
