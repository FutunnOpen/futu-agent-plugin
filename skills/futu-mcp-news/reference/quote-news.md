# 资讯与日历参数参考

以下来自 `futu-mcp` 工具定义；插件实际可用工具和参数以当前连接的 MCP server schema 为准。

## news_search — 新闻、公告和研报

- `keyword`：必填搜索词。
- `news_type`：`ALL`、`POST`、`NOTICE`、`REPORT`，默认 `ALL`。
- `sort_type`：`TIME`（默认）或 `PV`。
- `page_size`：1–50，默认 10；`lang` 可选 `zh-CN`、`zh-HK`、`en`、`ja`。
- 可选 `source_ids` 和 `sources` 过滤来源；返回完整资讯内容、摘要、来源和附件，具体字段以实际响应为准。

## quote_community_search — 社区搜索

- `keyword`：必填搜索词。
- `community_type`：`ALL`、`FEED`、`TOPIC`、`LIVE`，默认 `ALL`。
- `sort_type`：`TIME`（默认）或 `HEAT`；`page_size` 为 1–50；`lang` 同上。
- 结果包含标题、内容类型、链接等；`publish_time` 为毫秒时间戳。

## 经济日历

- `quote_economic_calendar_hot`：按 `date`（`yyyyMMdd`）查询热点；显式指定 `timezone` 避免时区歧义，分页使用 `next_key`。
- `quote_economic_calendar_search`：必填 `keyword` 和 `search_type`（1=经济数据、2=休市、3=经济事件、4=权益）；分页使用 `next_key`。
- 对尚未公布的数据，不要将预测值误当实际值；展示时标注时间、时区、单位和数据来源。

## IPO 信息

使用 `quote_ipo_list_cn`、`quote_ipo_list_hk`、`quote_ipo_list_us`、`quote_ipo_list_sg`、`quote_ipo_list_my` 或 `quote_ipo_list_jp`。列表范围与筛选参数因市场不同，具体以工具 schema 和实际响应为准；港股上市申请资料另用 `quote_ipo_hk_filings`。无数据不等于没有新股。

- `quote_ipo_list_jp` 不需要参数，返回即将上市的日本新股，发行价区间以日元计；不包含历史已上市新股。
- `quote_ipo_hk_filings` 可传 `page_size`（最多 50）和 `page_flag`；首次省略游标，后续使用响应的游标，直至 `pagination.completed=true`。资料包含申请状态、招股书链接和保荐人。
- 发行价缺失或返回 0 时，不要解释为真实发行价为零。IPO 信息查询不代表本插件支持认购。
