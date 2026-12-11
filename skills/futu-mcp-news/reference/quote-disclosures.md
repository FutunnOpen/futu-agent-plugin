# 公开持仓与异动工具参考

以下参考 `futu-mcp` 工具定义；工具、覆盖范围和权限以当前连接的 MCP server 为准。公开披露常有报告期和发布时间滞后，不等同于实时持仓。

## 人物公开持仓与交易披露

- `quote_influencer_holding_list`：必填 `influencer`，可选 `keyword`、排序字段、`page_flag`、`page_size`（最多 200）。
- `quote_influencer_holding_change`：必填 `influencer`，可选 `direction`（`BUY`/`SELL`）、`symbol`、排序字段、`page_flag`、`page_size`（最多 100）。
- 人物枚举：`PELOSI`、`JOSH_GOTTHEIMER`、`MARJORIE_TAYLOR_GREENE`、`GIL_CISNEROS`、`DONALD_TRUMP`。持仓估计值、成交金额区间、交易日期与披露日期应按响应原样说明；不要推断即时持仓或精确成交额。

以上接口首次省略 `page_flag`，后续传回响应游标，直到 `pagination.completed=true`。

## 机构持仓与配置

先以 `quote_institution_list` 的 `market` 和可选 `name` 查询 `institution_id`，或用 `quote_institution_popular` 查询热门机构。随后按需调用：

| 工具 | 关键参数 | 用途 |
|------|----------|------|
| `quote_institution_profile` | `institution_id`、`market` | 机构概况与披露日期 |
| `quote_institution_distribution` | `institution_id`、`market` | 行业配置 |
| `quote_institution_holding_list` | `institution_id`、`market`；可选 `keyword`、`change_type` | 机构持仓，最多每页 200 条 |
| `quote_institution_holding_change` | `institution_id`、`market`；可选 `change_type` | 建仓、清仓、增持或减持，最多每页 100 条 |
| `quote_institution_return_rate` | `institution_id`；可选 `compare_code` | 历史累计收益及基准对比 |
| `quote_institution_transaction_record` | `institution_id`、`code` | 单只股票的历史季度持仓变化 |

持仓和变动列表按 `page_flag` 分页至 `pagination.completed=true`；展示持仓日期、数据来源及统计口径，不将历史收益视为未来收益。

## 个股沪深港通

- `quote_stock_connect_hold_ratio`：必填 `symbol`，可选 `end`（`yyyy-MM-dd`，不含当日）、`limit`（最多 200）、`page_flag`；按响应分页。`hold_ratio` 为百分比。
- `quote_stock_connect_stock_flow`：必填 `symbol`，查询最新日/周/月/季度净流入，金额单位为人民币元。港股对应南向，A 股对应北向。

## 资金与日本融资融券异动

- `quote_unusual_capital`：必填 `symbol`；可选 `time_range`（自然日，默认 7）、`language_id` 和单个 `analysis_dimensions`。省略筛选器查询全部维度，需要多个指定维度时分别查询。需相应实时行情权限；`data.code=1` 且内容为空表示窗口内无异动。
- `quote_jp_short_credit`：必填日本股票 `symbol`，`count` 为 1–90，查询周度融资融券持仓。
- `quote_jp_short_deposit`：同样传日本股票 `symbol` 和可选 `count`，查询日本证券金融公司日度数据；不要把周度和日度口径混用。
