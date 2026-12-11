# 账户查询参数参考

以下参考 `futu-mcp` 工具定义；本插件的 `partner/mcp` 支持账户查询，但具体工具、参数和权限以当前连接的 server 为准。查询前确认用户指定的真实或模拟账户，展示结果时保护账户标识等敏感信息。

## 授权账户、资金和持仓

| 工具 | 参数 | 说明 |
|------|------|------|
| `account_authorized_trd_accs` | 无 | 返回授权账户及其 `acc_id` 和支持市场；用实际返回值识别账户。 |
| `account_funds` | `acc_id`、`currency` 必填；`asset_category` 可选 | 结算币种为 `HKD`/`USD`/`CNH`/`JPY`/`SGD`/`KRW`/`MYR`/`AUD`；日本融资及衍生品账户需传 `DOMESTIC` 或 `FOREIGN`。 |
| `account_positions` | `acc_id` 必填；`code`、`pl_ratio_min`、`pl_ratio_max`、`asset_category` 可选 | `code` 如 `US.AAPL`；盈亏比例为字符串，`0.2` 表示 20%；日本融资及衍生品账户需指定资产类别。 |
| `crypto_account_total_balance` | `acc_id` 必填 | 查询数字资产和各币种余额；需相应账户、工具和权限。 |

查询资金时，同时考虑是否暴露模拟账户查询工具，并由用户确认最终账户。不要根据账户列表自行决定替用户查询哪个账户。

## 现金流水

`account_cash_logs` 必填 `acc_id`、`begin_time`、`end_time`，时间均为 Unix **微秒**，结束时间不得早于开始时间。可选 `code`、`direction`（`IN`/`OUT`）、`page_size`（1–20，默认 10）和 `page_flag`。

首次查询省略 `page_flag`；后续传入上一页返回的 `page_flag`，直到 `completed=true`。按用户指定的时区转换查询区间并明确说明时间范围；未指定且影响结果时向用户确认。

## 可选模拟账户查询

仅在本插件实际暴露对应工具时，`sim_trade_account_list` 列出模拟账户，`sim_trade_cash_info` 使用 `acc_id` 查资金，`sim_trade_position_list` 使用 `acc_id` 和账户对应的 `market_id` 查持仓；不能假定工具已开放。模拟账户选择同样需用户确认。

本插件不支持下单、改单、撤单或交易确认。需要交易时，告知用户自行参考[富途官方 MCP 接入文档](https://open.futunn.com/zh-cn/mcp-docs/quick-start)安装或配置官方 MCP，不得自动切换或绕过限制。
