# 行情分析工具参数参考

以下参考 `futu-mcp` 工具定义；实际可用性、权限和返回字段以当前连接的 MCP server 为准。

## 成交量分布

`quote_volume_profile` 必填 `symbol`、`begin_time`、`end_time`；时间为 Unix **秒**，必须对应实际 K 线点，`end_time` 不得早于 `begin_time`。`quote_cur_kline` 的毫秒时间戳需先除以 1000。

可选 `ktype`、`autype`（0–4）、`layout_mode`（`ROWS`/`TICKS_PER_ROW`）、`layout_count`（1–1000）和 `va_percent`（1–100）。检查实际生效时间与 `compute_status`：1=不可计算，2=完整，4=部分，8=合并价格行；8 可与 2 或 4 组合。

成交量通过细粒度 K 线在价格区间内均匀分布估算；上涨/下跌量依据收盘价是否不低于开盘价，**不是主动买入/卖出量**。数据覆盖不完整时不要描述为完整统计。

## 板块或指数市场宽度

`quote_plate_indicator` 必填 `symbol`、`begin_time`、`end_time`，时间为 Unix **微秒**。可选 `ktype`、`fields` 数组、`page_size`（最多 1000）和 `page_flag`。`fields` 可选择 `total_stock`、`rise_count`、`fall_count`、`new_high_52w`、`new_low_52w`、`stock_ma200`；省略则查询所有支持的指标。

按照响应的 `page_flag` 继续分页，其他参数保持不变，直到 `completed=true`。指标覆盖取决于标的和周期；缺失指标不能当作 0，实际返回的 0 应保留。

## 理论 K 线收盘时间

`quote_kline_close_time` 的 `req_item` 是最多 400 项的数组。每项提供市场或证券标识（`market_code`、`security_id`、`src_code_item`，按此优先级选择）、`kline_type_v2` 和 `time_list`。`time_list` 中每个 `time_key` 为正数 Unix **微秒**。

`kline_type_v2.base_type`：3=日、4=周、5=月、6=季、7=年；`custom_number` 为周期倍数。逐项检查成功状态；缺失的收盘时间不是 0，整体成功也不代表每一项都成功。实际覆盖以响应为准。

## 相似走势与技术异动

- `quote_similar_kline`：传 `symbol`，返回相似历史走势及后续涨跌统计；历史相似性不保证未来走势。
- `quote_unusual_technical`：必填 `symbol`；可选回看自然日 `time_range`（默认 7）、`language_id` 和单个 `indicator_filters`。省略筛选器查询全部指标；多个指定指标应分别查询，不假设 MCP 参数接受数组。需要相应实时行情权限；`data.code=1` 且内容为空表示窗口内无异动。

## 持有某股票的 ETF

`quote_equity_related_etf` 必填股票 `symbol`，可选 `page_size`（最多 100）及 `page_flag`，返回持有该股票的 ETF 和权重。首次省略游标，后续按响应的 `page_flag` 分页，直到 `pagination.completed=true`；展示数据时说明持仓日期或更新时间（如有）。
