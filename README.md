# Futu MCP Plugin

富途行情、选股、新闻、交易一站式 MCP 插件。提供 **Grok Build**、**Claude Code**、**Cursor**、**Codex**、**Antigravity**、**Agent Plugins** 的插件配置。

## 目录结构

```
futu-agent-plugin/
├── plugin.json                    # Agent Plugins 开放标准 manifest
├── mcp.json                       # Cursor 格式 MCP 配置
├── .mcp.json                      # Codex / Claude Code 格式 MCP 配置
├── mcp_config.json                # Antigravity MCP 配置
├── .antigravity-plugin/
│   └── plugin.json                # Antigravity 插件 manifest
├── .claude-plugin/
│   ├── plugin.json                # Claude Code 插件 manifest
│   └── marketplace.json           # Claude Code marketplace 注册
├── .cursor-plugin/
│   ├── plugin.json                # Cursor 插件 manifest
│   └── marketplace.json           # Cursor Team Marketplace 注册
├── .codex-plugin/
│   └── plugin.json                # Codex 插件 manifest
├── .agents/plugins/
│   └── marketplace.json           # Codex marketplace 注册
└── skills/
    ├── futu-mcp-quote/
    │   ├── SKILL.md               # 行情：报价/K线/盘口/分时/逐笔/板块/自选
    │   └── reference/
    │       ├── quote-realtime.md   # 实时行情参考
    │       ├── quote-tick.md       # 逐笔/分时参考
    │       └── quote-watchlist.md  # 自选股/板块参考
    ├── futu-mcp-screen/
    │   ├── SKILL.md               # 筛选：股票/窝轮/期权/IPO
    │   └── reference/
    │       ├── quote-screening.md  # 股票筛选参考
    │       ├── quote-options.md    # 期权筛选参考
    │       └── quote-futures-warrants.md  # 期货/窝轮参考
    ├── futu-mcp-news/
    │   ├── SKILL.md               # 研究：新闻/财报/估值/股东/资金流/期权
    │   └── reference/
    │       ├── quote-news.md       # 新闻/社区/动态参考
    │       ├── quote-financials.md # 财务报表参考
    │       ├── quote-research.md   # 研报/评级参考
    │       ├── quote-shareholders.md  # 股东持仓参考
    │       ├── quote-capital.md    # 资金流向参考
    │       ├── quote-corporate-actions.md  # 公司行动参考
    │       └── quote-short-broker.md  # 做空/经纪商参考
    └── futu-mcp-account/
        ├── SKILL.md               # 交易：真实/模拟 下单/改单/撤单/持仓/资金
        └── reference/
            ├── trading-real.md     # 真实交易参考
            ├── trading-real-order.md  # 真实下单参考
            └── trading-sim.md     # 模拟交易参考
```

## 兼容说明

| 平台 | 识别方式 | MCP 配置 | Marketplace |
|------|----------|----------|-------------|
| **Grok Build** | 根目录 `plugin.json` | `.mcp.json` | xAI Plugin Marketplace（审核通过后） |
| **Claude Code** | `.claude-plugin/plugin.json` | `.mcp.json` | `.claude-plugin/marketplace.json` |
| **Cursor** | `.cursor-plugin/plugin.json` | `mcp.json` | `.cursor-plugin/marketplace.json` |
| **Codex** | `.codex-plugin/plugin.json` | `.mcp.json` | `.agents/plugins/marketplace.json` |
| **Antigravity** | `.antigravity-plugin/plugin.json` | `mcp_config.json` | 待提交审核 |
| **Agent Plugins** | 根目录 `plugin.json` | `mcp.json` | — |

各平台各自读取自己的 manifest 和 MCP 配置，互不冲突。Skills 目录 (`skills/`) 是共享的，格式完全一致。

## MCP Server

所有平台连接同一远程 MCP 服务：

```
https://mcp.futunn.com/partner/mcp
```

协议：Streamable HTTP（部分客户端显示为 HTTP）

## 认证、权限与网络访问

托管 MCP 服务使用带 PKCE 的 OAuth 授权码流程。用户在富途页面完成登录，并为自己有资格的账户授权。密码和 MFA 验证码只在富途页面输入；本仓库不包含用户凭证、API Key、OAuth token、可执行文件、安装脚本或生命周期钩子。MCP 客户端按该客户端自己的凭证存储策略保存 OAuth token。

运行时网络端点：

- `https://mcp.futunn.com/partner/mcp` — MCP 请求，以及 OAuth protected-resource 发现
- `https://webapi.futunn.com/oauth2/*` — OAuth 客户端注册、授权、换 token、撤销
- `https://passport.futunn.com` — 富途登录与 MFA
- `https://open.futunn.com` — 产品文档与账户授权页面

服务声明的权限包括行情读写、交易读写，以及账户范围权限。授权页展示的权限才是某次客户端会话实际申请的访问范围。如果申请的权限超出打算使用的范围，不要继续授权。

根据所用工具，请求中可能包含证券代码和查询参数，或账户标识、资金、持仓、订单和成交记录。这些数据会发送到富途托管的 MCP 服务以完成用户请求，不会写入本仓库。

## 交易安全与可用性

本插件包含模拟交易；对符合条件的用户，也包含真实资金的下单、改单、撤单和确认。交易可能导致资金损失，不构成投资建议。产品、行情和交易是否可用，取决于地区、账户资格、订阅，以及用户授予的 OAuth 权限。

每次交易操作前，agent 指令都要求先确认所选账户是真实还是模拟，展示完整订单详情，并取得用户新的明确确认。不能复用笼统、历史或推断出来的确认。当服务端返回 `need_order_confirm=true` 时，该操作在生效前还需要一次额外的风控确认。账户权限和风控仍由服务端负责强制执行。

## 安装方式

### Grok Build

市场审核通过后，在 Grok Build 中打开 `/marketplace` 并安装 `futu-mcp`。如需用本地检出目录测试，以 `--plugin-dir /path/to/futu-agent-plugin` 启动 Grok Build。

### Claude Code

```bash
/plugin marketplace add FutunnOpen/futu-agent-plugin
```

或提交至 [plugin directory submission](https://clau.de/plugin-directory-submission)。

### Cursor

在 Dashboard → Plugins → Add Marketplace 中填入仓库 URL：
```
https://github.com/FutunnOpen/futu-agent-plugin.git
```
Cursor 自动读取 `.cursor-plugin/marketplace.json`。

### Codex

```bash
codex plugin marketplace add FutunnOpen/futu-agent-plugin
```

### Antigravity

在仓库根目录校验并安装本地插件：

```bash
agy plugin validate .
agy plugin install .
agy plugin list --json
```

也可通过 `agy plugin install https://github.com/FutunnOpen/futu-agent-plugin` 从已发布的仓库安装。多平台仓库中，校验时对其他平台配置和根目录 `plugin.json` 的忽略或遮蔽警告属于预期。安装后需在 Antigravity 中完成富途 OAuth 授权；授权和 MCP 连接仍需实际联调验证。

如果富途 OAuth 服务限制动态客户端注册的回调地址，需要确认已允许本地客户端的 `https://antigravity.google/oauth-callback`；使用 Remote Agents 时还需要允许 `https://antigravity.google.com/oauth/callback`。若动态客户端注册不可用，则需配置预注册客户端，切勿将客户端密钥提交到仓库。

### Agent Plugins

任何支持 [Agent Plugins](https://agent-plugins.org) 标准的工具均可通过根目录 `plugin.json` 识别。

## 功能概览

### 行情数据 (futu-mcp-quote)
- 实时报价、市场快照
- 日/周/月/分钟 K 线
- 买卖盘深度（LV1/LV2）
- 分时走势、逐笔成交
- 市场状态、交易日历
- 自选股管理、板块成分

### 选股筛选 (futu-mcp-screen)
- 股票多因子筛选（估值/涨跌/财务/技术形态/持仓等 120+ 维度）
- 窝轮/牛熊证筛选
- 期权筛选器
- 港/美/A/新/马 IPO 列表

### 资讯研究 (futu-mcp-news)
- 新闻/公告/研报搜索
- 经济日历（热点 + 搜索）
- 财务报表、营收构成
- PE/PB/PS 估值分析
- 分析师评级、晨星报告
- 股东/机构/内部人持仓
- 资金流向、做空数据
- 期权链/波动率/行权概率

### 账户交易 (futu-mcp-account)
- 真实交易：下单/改单/撤单/风控确认
- 模拟交易：完整模拟交易链路
- 账户资金、持仓查询
- 多市场支持（港/美/A/新/日/加/期货/期权）

## 支持市场

| 代码 | 市场 |
|------|------|
| HK | 香港 |
| US | 美国 |
| SH / SZ | 沪深 A 股 |
| SG | 新加坡 |
| JP | 日本 |
| CA | 加拿大 |
| AU | 澳大利亚 |
| MY | 马来西亚 |
| KR | 韩国 |

## 工作流程

1. IDE/CLI 启动时扫描对应的 marketplace 或 plugin manifest
2. 发现 futu-mcp 插件，通过 git 拉取 `https://github.com/FutunnOpen/futu-agent-plugin.git`
3. 用户在插件目录里看到它，可以安装/启用
4. 安装后加载 MCP 配置，连接 `https://mcp.futunn.com/partner/mcp`，加载 skills

## Marketplace 配置说明

### Claude Code (.claude-plugin/marketplace.json)

- `plugins[].source` — 通过 git URL 拉取：`https://github.com/FutunnOpen/futu-agent-plugin.git`
- 插件通过 `/plugin install` 或 settings.json 启用

### Codex (.agents/plugins/marketplace.json)

- `source: "git-subdir"` — 通过 git 拉取仓库，`path: "./"` 指向仓库根，`ref: "main"` 指定分支
- `installation: "AVAILABLE"` — 用户可选安装
- `authentication: "ON_INSTALL"` — 安装时触发 OAuth 鉴权

### Cursor (.cursor-plugin/marketplace.json)

- `plugins[].source` — 通过 git URL 拉取：`https://github.com/FutunnOpen/futu-agent-plugin.git`
- `metadata.pluginRoot: "."` — 插件根目录就是仓库根
