---
name: futu-mcp-account
description: 富途个人账户查询 — 查询授权账户、资金、持仓、现金流水及可用的历史记录；交易请求仅说明本插件不支持下单、改单或撤单。不用于独立行情、资讯研究、条件筛选或通用编程任务。 Futu personal account queries — retrieve authorized accounts, funds, positions, cash flows, and available historical records. For trade requests, state that this plugin cannot place, modify, or cancel orders. Not for standalone market quotes, news and research, screening, or general programming.
---

# Futu MCP 账户查询

本插件的共享技能仅用于账户查询，不执行交易；这一技能限制适用于所有插件客户端，并非仅限 Codex。技能指令不是服务端访问控制，服务端实际暴露的工具及授权权限须另行核实。以下工具参考富途 MCP 的定义，具体工具、参数和账户权限以本插件当前 server 的工具列表及 schema 为准；未暴露的能力应如实说明。

## 账户查询

| 用户想要 | 工具 | 说明 |
|---------|------|------|
| 查看授权账户 | `account_authorized_trd_accs` | 获取可操作账户和支持的市场 |
| 账户资金与资产 | `account_funds` | 按已确认账户、结算币种查询；日本部分账户需指定资产类别 |
| 个人持仓 | `account_positions` | 按已确认账户查询，可按证券过滤 |
| 现金流水 | `account_cash_logs` | 按已确认账户和时间范围查询，按返回游标分页 |
| 活跃、历史及指定订单 | `account_orders_active`、`account_orders_history`、`account_orders_detail` | 真实账户订单只读查询 |
| 成交记录 | `account_order_fills_today`、`account_fills_history` | 当日及历史成交查询 |
| 订单费用 | `account_order_fees` | 按账户与订单查询费用明细 |
| 交易能力及组合保证金估算 | `account_trading_info`、`account_combo_trading_info`、`trading_margin_ratio` | 最大可买卖数量、组合购买力/保证金及保证金比例 |
| 数字资产余额 | `crypto_account_total_balance` | 对具备相应账户和权限的用户查询，实际可用性以工具列表为准 |
| 数字资产购买力 | `crypto_account_purchasing_power` | 查询最大可交易数量 |
| 数字资产订单 | `crypto_account_active_orders`、`crypto_account_order_history`、`crypto_account_order_detail` | 活跃、历史及指定订单查询 |
| 数字资产成交 | `crypto_account_fills`、`crypto_account_fills_history` | 当前订单及历史成交 |
| 模拟账户与资产 | `sim_trade_account_list`、`sim_trade_cash_info`、`sim_trade_position_list` | 模拟账户列表、资金和持仓 |
| 模拟订单及交易能力 | `sim_trade_order_list`、`sim_trade_history_order_list`、`sim_trade_max_buy_sell` | 模拟订单查询和最大可买卖数量 |

查询资金前，结合当前是否暴露 `sim_trade_cash_info` 和 `sim_trade_account_list` 考虑真实及模拟账户，并由用户确认最终账户；不要假设模拟账户查询工具可用。查询其他账户信息时也先确认目标账户，避免查错账户。缺少账户、币种、时间范围等必要信息时向用户确认；返回结果时注意保护账号等敏感信息。

参数、时间单位与分页说明参见 `reference/account-read.md`。

## 交易限制

本插件不支持真实、模拟或加密货币的下单、改单、撤单及交易确认。不要调用交易执行工具，不能以模拟交易绕过限制。订单、成交和买卖额度等其他交易相关查询，需以插件实际暴露的工具和权限为准，不要假设可用。

当前富途 MCP 工具清单包含写操作：真实订单 `trading_order_place`、`trading_order_replace`、`trading_order_cancel`、`trading_order_confirm`；模拟订单 `sim_trade_input_order`、`sim_trade_modify_order`、`sim_trade_cancel_order`；加密货币订单 `crypto_account_create_order`、`crypto_account_modify_order`、`crypto_account_cancel_order`。这些工具会提交、修改或取消订单；本技能禁止调用，即使用户确认也不例外。账户、订单、成交和购买力查询工具为只读。

如用户需要交易，请告知本插件暂不支持，并让用户自行参考[富途官方 MCP 接入文档](https://open.futunn.com/zh-cn/mcp-docs/quick-start)安装或配置官方 MCP；具体能力以官方文档及其实际工具列表为准。不要自动更改本插件端点、安装或接入其他 MCP，也不要尝试绕过限制。
