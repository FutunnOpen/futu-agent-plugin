# 产业链与成分股工具参考

以下参考 `futu-mcp` 工具定义；具体工具、覆盖市场和权限以当前 MCP server 为准。

## 从产业链或个股定位

| 工具 | 关键参数 | 用途 |
|------|----------|------|
| `quote_industrial_chain_list` | 必填 `market`；可选 `keyword`、`page_flag`、`page_size`（最多 50） | 查产业链和 `chain_id`；`SH`/`SZ` 共用 A 股产业链范围。 |
| `quote_industrial_chain_by_stock` | 必填 `code`，如 `US.NVDA` | 查个股相关产业链及节点路径。 |
| `quote_industrial_chain_detail` | 必填 `chain_id` | 查链结构、节点、龙头和分析；节点 ID 可供进一步查询。 |
| `quote_industrial_chain_node_detail` | 必填 `node_id`，可选 `chain_id` | 查叶节点评分和预览个股；一级中间节点没有详情页。 |
| `quote_industrial_chain_stock_analysis` | 必填 `code`、`chain_id`；可选 `node_id` | 查个股在指定产业链/节点上下文中的分析；省略节点时由服务选择。 |

`quote_industrial_chain_list` 首次省略 `page_flag`，继续传回响应游标，直到 `pagination.completed=true`。

## 板块与成分股

- `quote_industrial_plate_info`：传 `plate_code` 或 `plate_id`；同时提供时以 `plate_code` 为准。
- `quote_industrial_plate_stock`：传 `chain_id` 或 `plate_id`；同时提供时以 `plate_id` 为准。可选 `market` 数组、`sort_field`、`sort_dir`、`page_flag`、`page_size`（最多 200）；继续分页直到 `pagination.completed=true`。显式指定的每个市场都需要实时权限。

评分范围为 0–100；未评级或缺失值是 `null`，不是 0。节点和个股排名以指定产业链为上下文，不应解释为全市场统一排名，也不保证未来表现。
