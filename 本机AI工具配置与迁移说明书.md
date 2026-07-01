# 本机 AI 工具配置与迁移说明书

生成时间：2026-07-01  
机器用户：`a1021500619`  
用途：记录本机 Codex、Cursor、WorkBuddy、Trae、Claude、lark-cli、skills、MCP、自动化任务与日常 AI 工作流习惯，方便迁移到新机器或恢复环境。

> 安全说明：本说明书只记录配置位置、用途和迁移方法，不包含明文 token、密码、app secret、API key。迁移时请优先重新登录或使用工具自带导出能力，避免直接复制敏感密钥。

## 1. 总览

### 1.1 AI 工具主目录

| 工具/系统 | 主要路径 | 当前大小 | 迁移优先级 | 说明 |
|---|---:|---:|---|---|
| Codex | `/Users/a1021500619/.codex` | 878M | 高 | Codex 主配置、插件、skills、memories、automations、会话索引 |
| 共享 Agent Skills | `/Users/a1021500619/.agents` | 8.3M | 高 | 跨 agent 共用技能，尤其飞书、SQL、AB、埋点相关 |
| Cursor | `/Users/a1021500619/.cursor` | 28M | 中 | Cursor MCP、项目级 MCP 快照、Cursor skills |
| WorkBuddy | `/Users/a1021500619/.workbuddy` | 2.1G | 中 | WorkBuddy MCP、connectors、skills marketplace、日志和本地 DB |
| Trae | `/Users/a1021500619/.trae` | 966M | 中 | Trae 国际版配置、skills、扩展、MCP 占位目录 |
| Trae CN | `/Users/a1021500619/.trae-cn` | 395M | 中 | Trae 国内版扩展和配置 |
| lark-cli | `/Users/a1021500619/.lark-cli` 和 `/Users/a1021500619/Library/Application Support/lark-cli` | 68K + 加密凭据 | 高 | 飞书 CLI 配置、加密凭据、sandbox 可读 master key |
| Claude Desktop | `/Users/a1021500619/Library/Application Support/Claude` | 未统计 | 低 | Claude Desktop 偏好与 MCP 配置 |

### 1.2 当前关键命令路径

| 命令 | 路径/版本 |
|---|---|
| `codex` | `/Applications/Codex.app/Contents/Resources/codex`，`codex-cli 0.142.4` |
| `lark-cli` | `/opt/homebrew/bin/lark-cli`，`1.0.60` |
| `soul` | `/Users/a1021500619/.local/bin/soul` |
| `uv` | `/Users/a1021500619/.local/bin/uv` |
| `gh` | `/opt/homebrew/bin/gh`，`2.95.0` |
| `node` / `npm` | `/opt/homebrew/bin/node` / `/opt/homebrew/bin/npm` |
| `python3` | `/usr/bin/python3` |
| `jq` | `/usr/bin/jq` |
| `rg` | `/Applications/Codex.app/Contents/Resources/rg` |

## 2. Codex 配置

### 2.1 主配置文件

主文件：`/Users/a1021500619/.codex/config.toml`

当前模型配置：

```toml
model_provider = "soul-newapi"

[model_providers.soul-newapi]
name = "soul-newapi"
base_url = "https://model-bridge-newapi-gray.soulapp-inc.cn/v1"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = false

model = "gpt-5.5"
model_reasoning_effort = "low"
```

启用特性：

```toml
[features]
responses_websockets_v2 = false
js_repl = false
memories = true

[memories]
generate_memories = true
use_memories = true
```

已信任工作区：

- `/Users/a1021500619/prd存档`
- `/Users/a1021500619/Documents/探索相关`
- `/Users/a1021500619/Documents/算法学习/多壁老虎机/多臂老虎机`
- `/Users/a1021500619/Documents/Codex/2026-06-30/an-zh`
- `/Users/a1021500619/Documents/Codex/2026-06-30/ban`
- `/Users/a1021500619/Documents/Codex/2026-07-01/new-chat`
- 以及若干 Codex 临时/项目目录

### 2.2 Codex 已启用插件

配置位置：`/Users/a1021500619/.codex/config.toml`

| 插件 | 来源 | 用途 |
|---|---|---|
| `documents@openai-primary-runtime` | OpenAI primary runtime | Word/docx 创建、编辑、渲染验证 |
| `pdf@openai-primary-runtime` | OpenAI primary runtime | PDF 读取、生成、渲染验证 |
| `spreadsheets@openai-primary-runtime` | OpenAI primary runtime | xlsx/csv/tsv 表格处理 |
| `presentations@openai-primary-runtime` | OpenAI primary runtime | PPT/Slides 处理 |
| `template-creator@openai-primary-runtime` | OpenAI primary runtime | 从文档/表格/幻灯片创建可复用模板 skill |
| `browser@openai-bundled` | OpenAI bundled | 控制 Codex 内置浏览器 |
| `computer-use@openai-bundled` | OpenAI bundled | 控制本机 Mac UI |
| `ai-pm-workflow@pm-workflow` | Soul 内部 git 源 | PRD 工作流、飞书同步、知识库、技术资产查询 |

插件源：

```toml
[marketplaces.openai-bundled]
source_type = "local"
source = "/Users/a1021500619/.codex/.tmp/bundled-marketplaces/openai-bundled"

[marketplaces.openai-primary-runtime]
source_type = "local"
source = "/Users/a1021500619/.cache/codex-runtimes/codex-primary-runtime/plugins/openai-primary-runtime"

[marketplaces.pm-workflow]
source_type = "git"
source = "http://code.soulapp-inc.cn/huangjiangheng/pm-workflow.git"
last_revision = "2516402c1d40dd5a180877cd525ee27d7e3a6a72"
```

### 2.3 Codex MCP

配置位置：`/Users/a1021500619/.codex/config.toml`

| MCP | 类型 | 配置 |
|---|---|---|
| `node_repl` | stdio | `/Applications/Codex.app/Contents/Resources/cua_node/bin/node_repl` |
| `feishu-project` | remote URL | `https://project.feishu.cn/mcp_server/v1` |

插件自带 MCP：

| MCP | 文件 | 用途 |
|---|---|---|
| `computer-use` | `/Users/a1021500619/.codex/plugins/cache/openai-bundled/computer-use/1.0.857/.mcp.json` | 本机 GUI 操作 |
| `knowledge-base` | `/Users/a1021500619/.codex/plugins/cache/pm-workflow/ai-pm-workflow/1.0.47/.mcp.json` | Soul 知识库 MCP，`https://llm-wiki.soulapp-inc.cn/mcp` |

### 2.4 Codex memories

目录：`/Users/a1021500619/.codex/memories`

用途：

- 记录用户习惯、跨会话工作流、上次踩坑和修复方式。
- 当前高价值记忆集中在 2026-06-30 的几类任务：飞书文档导出、埋点 SQL、AB 实验自动化、lark-cli sandbox auth、共享 skills 安装、Bandit 课程扩展。

迁移建议：

- 如果要保持 Codex 对你工作习惯的连续理解，迁移整个 `/Users/a1021500619/.codex/memories`。
- 如果只想干净安装，可以至少迁移 `memory_summary.md`、`MEMORY.md` 和 `rollout_summaries/`。

## 3. Skills 清单

### 3.1 共享 skills：`~/.agents/skills`

路径：`/Users/a1021500619/.agents/skills`  
数量：35 个  
迁移优先级：最高。这里是跨 agent 最值得保留的一组能力。

核心分类：

| 分类 | Skills | 说明 |
|---|---|---|
| 飞书/Lark 全家桶 | `lark-doc`、`lark-drive`、`lark-sheets`、`lark-base`、`lark-im`、`lark-calendar`、`lark-task`、`lark-wiki`、`lark-contact`、`lark-approval`、`lark-mail`、`lark-minutes`、`lark-vc`、`lark-vc-agent`、`lark-note`、`lark-okr`、`lark-event`、`lark-openapi-explorer`、`lark-shared`、`lark-skill-maker`、`lark-workflow-meeting-summary`、`lark-workflow-standup-report`、`lark-whiteboard`、`lark-markdown`、`lark-slides`、`lark-attendance`、`lark-apps` | 飞书文档、云盘、表格、多维表、IM、日历、任务、会议、审批、OpenAPI、妙搭 |
| 数据与 SQL | `company-event-sql`、`data-agent-sql-executor`、`soda-coca`、`sql-code-review` | Soul 埋点、漏斗、SQL 生成/执行/审查、Soda Coca |
| AB 实验 | `ab-experiment-analysis` | AB 实验指标、全量决策、报告生成 |
| 埋点平台 | `bury-query-assistant` | 埋点搜索、参数、需求和变更历史查询 |
| 学习/教学 | `sigma` | 2-Sigma 风格 AI tutor |
| skill 管理 | `find-skills` | 查找/安装可用 skills |

重要使用习惯：

- 埋点/漏斗/公司事件分析：优先使用 `company-event-sql`。
- SQL 产物：默认保存到 `/Users/a1021500619/sql-sync`。
- 如果 schema 支持参数值，不只做 event 级指标，要主动“拆参数”。
- 明确 SQL 已写好且要执行时，再用 `data-agent-sql-executor` 或 `soda-coca`。

### 3.2 Codex 用户 skills：`~/.codex/skills`

路径：`/Users/a1021500619/.codex/skills`  
用户安装数量：7 个，不含系统 skills。

| Skill | 用途 |
|---|---|
| `pmf-analysis` | 产品市场契合度审计 |
| `discover-competitive-analysis` | 竞品分析 |
| `product-analysis` | 多路径产品分析/UX/信息架构审计 |
| `discover-market-sizing` | 市场规模测算 |
| `positioning-statement` | 定位语句 |
| `product-review-analysis` | 用户评价/反馈分析 |
| `pestel-analysis` | PESTEL 外部环境分析 |

系统 skills：

| Skill | 用途 |
|---|---|
| `imagegen` | 生成/编辑图片 |
| `openai-docs` | OpenAI/Codex 官方文档查询 |
| `plugin-creator` | 创建 Codex 插件 |
| `skill-creator` | 创建/更新 Codex skill |
| `skill-installer` | 安装 Codex skill |

### 3.3 Codex 插件内 skills

路径：`/Users/a1021500619/.codex/plugins/cache`  
数量：19 个左右。

OpenAI bundled/primary runtime：

- `control-in-app-browser`
- `computer-use`
- `documents`
- `pdf`
- `presentations`
- `spreadsheets`
- `template-creator`

PM workflow：

- `writing-prd`
- `augmenting-prd`
- `linting-prd`
- `feishu-spec-loader`
- `feishu-sync`
- `preflight-check`
- `image-gen`
- `knowledge-base-search`
- `luban-know-search`
- `page-image-query`
- `codewiki-search`（deprecated shim）
- `tech-feasibility-review`（deprecated shim）

PM workflow 使用要点：

- 写 PRD 前先加载规范。
- 飞书同步走 `feishu-sync`。
- 搜业务知识走 `knowledge-base-search`。
- 查技术资产/可行性走 `luban-know-search`，不要再用旧 `codewiki-search` shim。

## 4. Cursor 配置

### 4.1 全局 MCP

文件：`/Users/a1021500619/.cursor/mcp.json`

当前全局 MCP：

```json
{
  "mcpServers": {
    "feishu-project": {
      "url": "https://project.feishu.cn/mcp_server/v1"
    }
  }
}
```

### 4.2 项目级 MCP 快照

目录：`/Users/a1021500619/.cursor/projects/*/mcps`

常见项目级 MCP：

- `cursor-ide-browser`
- `cursor-app-control`
- `cursor-backend-control`
- `plugin-figma-figma`
- `plugin-datadog-datadog`
- `user-feishu-project`

出现过的项目：

- `Users-a1021500619-xiaohongshu-ai-writer`
- `Users-a1021500619-sql-sync`
- `Users-a1021500619-prd`
- `Users-a1021500619-toy-project`
- `Users-a1021500619-toy-project-safariTrip`
- `Users-a1021500619-advertisement`
- `empty-window`
- 多个 `/var/folders/.../T/...` 临时项目

### 4.3 Cursor skills

目录：`/Users/a1021500619/.cursor/skills-cursor`  
数量：19 个。

主要包括：

- `create-subagent`
- `migrate-to-skills`
- `shell`
- `statusline`
- `onboard`
- `canvas`
- `create-skill`
- `create-rule`
- `automate`
- `sdk`
- `review`
- `review-bugbot`
- `review-security`
- `update-cursor-settings`
- `update-cli-config`
- `split-to-prs`
- `loop`
- `create-hook`
- `babysit`

### 4.4 工作区内 Cursor 配置

发现：

- `/Users/a1021500619/prd存档/.cursor/skills/write-prd/SKILL.md`

说明：

- `prd存档` 里有独立的 Cursor skill，用于 PRD 写作。
- 迁移该工作区时，应该保留 `.cursor/skills`。

## 5. WorkBuddy 配置

### 5.1 MCP 配置

文件：

- `/Users/a1021500619/.workbuddy/mcp.json`
- `/Users/a1021500619/.workbuddy/.mcp.json`
- `/Users/a1021500619/.workbuddy/connectors/5f680442-3889-4e4d-822f-1ca9c2cc8de5/mcp.json`

当前直接启用：

| MCP | 状态 | 说明 |
|---|---|---|
| `feishu-project` | enabled | `https://project.feishu.cn/mcp_server/v1`，SSE |
| `linkedin_profile_scraper` | disabled | 本地 uv + Python，依赖 `RAPIDAPI_KEY` |
| `connector-proxy` | enabled | `http://127.0.0.1:58621/mcp`，聚合 `feishu`、`feishu-project`、`linkedin_profile_scraper` |

connector 市场里有大量禁用 connector，例如：

- 腾讯文档、腾讯乐享、TAPD、iwiki、工蜂、Bugly、腾讯问卷、微云
- 天眼查、企查查、Notion、GitHub、百度网盘、WPS/KDocs
- EdgeOne Pages、CloudBase、Weiyun、Qingflow、法大大、北大法宝等

多数 connector 当前为 disabled，迁移时不必全部启用，优先保留配置，再按需重新授权。

### 5.2 WorkBuddy skills marketplace

目录：`/Users/a1021500619/.workbuddy/skills-marketplace/skills`  
数量：约 268 个。

这更像本地 marketplace 缓存，不一定都已启用。迁移时建议：

- 如果空间够，可以整目录复制，省去重新下载。
- 如果追求干净，只迁移你实际使用过的 skill 或让 WorkBuddy 重新拉取 marketplace。

值得关注的类别：

- 文档/PDF：`nano-pdf`、`minimax-pdf`、`minimax-docx`、`md-to-pdf-cjk`
- 搜索/研究：`deep-research`、`market-researcher`、`multi-search-engine`、`paper-quick-reader`
- 浏览器/爬虫：`web-scraper`、`playwright-scraper-skill`、`smooth-browser`、`agent-browser-core`
- 开发/部署：`fullstack-dev`、`cloudbase`、`edgeone-pages-deploy`、`netlify-deploy`、`html-deploy`、`web-deploy`
- 飞书/协作：`lark-unified`、`dingtalk-unified`、`wecom-unified`
- 金融/股票：`stock-analysis`、`us-stock-analysis`、`westock-data`、`neodata-financial-search`
- 旅行/生活：`travel-planning`、`travel-cn`、`flights-search`、`12306`

### 5.3 WorkBuddy 工作区

目录：`/Users/a1021500619/.workbuddy/projects`

发现大量历史项目，例如：

- `Users-a1021500619-WorkBuddy-飞书相关`
- `Users-a1021500619-WorkBuddy-2026-06-24-11-18-52`
- `Users-a1021500619-WorkBuddy-2026-06-30-15-10-50`
- 多个 2026-06 和 2026-07 工作区

工作区内发现：

- `/Users/a1021500619/prd存档/产品需求/.workbuddy/memory/2026-06-23.md`
- `/Users/a1021500619/prd存档/产品需求/.workbuddy/memory/2026-06-25.md`

迁移 `prd存档` 时要保留 `.workbuddy/memory`，里面可能有 PRD 写作上下文。

## 6. Trae 配置

### 6.1 Trae 国际版

目录：

- `/Users/a1021500619/.trae`
- `/Users/a1021500619/.trae/skills`
- `/Users/a1021500619/.trae/builtin_skills`
- `/Users/a1021500619/.trae/mcps`

skills：

- `/Users/a1021500619/.trae/skills/find-skills/SKILL.md`
- `/Users/a1021500619/.trae/skills/PRD助手/SKILL.md`
- `/Users/a1021500619/.trae/builtin_skills/TRAE-debugger/SKILL.md`

MCP 目录：

- `/Users/a1021500619/.trae/mcps/s_sql-sync-b9c6f4f4`
- `/Users/a1021500619/.trae/mcps/s_dataProcessing-623b0fb3`
- `/Users/a1021500619/.trae/mcps/s_advertisement-b0dd5661`

这些 MCP 目录当前看起来主要是项目/agent 目录结构，没有发现顶层 JSON MCP 配置内容。

### 6.2 Trae CN

目录：`/Users/a1021500619/.trae-cn`

主要是扩展缓存和 VS Code 风格配置：

- Python
- debugpy
- Jupyter
- basedpyright
- Rainbow CSV
- PDF viewer

迁移建议：可以不优先复制大体积扩展缓存，新机器上让 Trae CN 自动安装；如果网络不稳定，再复制。

## 7. Claude Desktop 配置

配置文件：`/Users/a1021500619/Library/Application Support/Claude/claude_desktop_config.json`

当前信息：

- `coworkWebSearchEnabled = true`
- `coworkUserFilesPath = "/Users/a1021500619/Claude"`
- 未发现标准 `mcpServers` 配置块。

迁移建议：

- 复制 Claude Desktop 配置前先退出应用。
- 如果只关心 MCP，目前无强依赖。
- 如要保持 Claude 本地文件区，迁移 `/Users/a1021500619/Claude`。

## 8. lark-cli 与飞书身份

### 8.1 配置位置

| 路径 | 用途 |
|---|---|
| `/Users/a1021500619/.lark-cli/config.json` | app/profile 配置 |
| `/Users/a1021500619/.lark-cli/skills-state.json` | 官方 lark skills 安装状态 |
| `/Users/a1021500619/Library/Application Support/lark-cli/*.enc` | 加密凭据 |
| `/Users/a1021500619/Library/Application Support/lark-cli/master.key.file` | sandbox 可读主密钥 |

当前 lark-cli：

- 版本：`1.0.60`
- 当前 app：`leng-bot`
- 已配置 app/profile：
  - 默认 app：`cli_aab3af54a2f81bfc`，用户 `冷冷`
  - `leng-bot`，用户 `冷冷`
  - `lengjeans`，bot 用于 AB 报告发送

### 8.2 sandbox auth 注意事项

Codex sandbox 读取 lark-cli 凭据时，曾出现：

```text
keychain Get failed: keychain not initialized
```

修复方式是在普通 macOS 终端执行：

```bash
lark-cli config keychain-downgrade
```

效果：

- 将 master key 从 macOS Keychain 复制到：
  `/Users/a1021500619/Library/Application Support/lark-cli/master.key.file`
- 之后 Codex/其他 sandbox agent 可以读取加密凭据。

迁移注意：

- 新机器优先重新执行 `lark-cli auth login` 和 bot 授权。
- 如果 sandbox 仍报 keychain 不可读，再执行 `lark-cli config keychain-downgrade`。
- 不建议随意把 `.enc` 和 `master.key.file` 发给别人或放入云盘明文同步。

## 9. 自动化与后台任务

### 9.1 Codex automations

目录：`/Users/a1021500619/.codex/automations`

当前 ACTIVE 任务：

| ID | 名称 | 频率 | cwd | 说明 |
|---|---|---|---|---|
| `automation` | 产品需要了解的研发知识 - 每日飞书文档 | 每天 09:00，Asia/Shanghai，从 2026-07-02 开始 | `/Users/a1021500619/Documents/探索相关` | 使用 `leng-bot --as bot` 在飞书母文档下创建每日研发知识文档 |
| `ab-10509-10720` | 每日 AB 实验 10509/10720 指标监控 | 每天 10:00，Asia/Shanghai，从 2026-07-01 开始 | `/Users/a1021500619/Documents/Codex/2026-06-30/ban` | 查询实验 10509/10720，要求 10720 多实验组都输出，并用 `lengjeans` bot 发群 |

关键迁移点：

- 迁移 `/Users/a1021500619/.codex/automations`。
- 新机器要确保 `lark-cli` 的 `leng-bot`、`lengjeans` 都已重新授权。
- AB 自动化依赖生产环境 AB 接口、`ab-experiment-analysis` skill、`lark-cli im` 权限。

### 9.2 飞书日历同步到苹果日历

LaunchAgents：

- `/Users/a1021500619/Library/LaunchAgents/com.codex.feishu-calendar-server.plist`
- `/Users/a1021500619/Library/LaunchAgents/com.codex.feishu-calendar-refresh.plist`

脚本：

- `/Users/a1021500619/Documents/探索相关/work/feishu_calendar_sync/serve_ics.sh`
- `/Users/a1021500619/Documents/探索相关/work/feishu_calendar_sync/refresh_feishu_ics.sh`

行为：

- `server`：`RunAtLoad = true`，`KeepAlive = true`
- `refresh`：`RunAtLoad = true`，`StartInterval = 600` 秒
- 日志目录：`/Users/a1021500619/Documents/探索相关/work/feishu_calendar_sync/logs`

迁移后需要：

```bash
launchctl load ~/Library/LaunchAgents/com.codex.feishu-calendar-server.plist
launchctl load ~/Library/LaunchAgents/com.codex.feishu-calendar-refresh.plist
```

如路径变化，需要先修改 plist 中的脚本路径和日志路径。

## 10. 你的高频工作区与习惯

### 10.1 高频工作区

| 工作区 | 用途 | 迁移备注 |
|---|---|---|
| `/Users/a1021500619/prd存档` | PRD/需求归档、飞书文档解析、需求结构树 | 保留 `.cursor`、`.workbuddy`、项目内 Markdown |
| `/Users/a1021500619/Documents/探索相关` | 学习路线、飞书日历同步、产品研发知识自动化 | 保留 `sigma/`、`work/feishu_calendar_sync/` |
| `/Users/a1021500619/Documents/算法学习/多壁老虎机/多臂老虎机` | 多臂老虎机课程与模拟器 | 保留课程 Markdown、脚本、syllabus |
| `/Users/a1021500619/sql-sync` | SQL 产物目录 | 埋点/漏斗 SQL 默认写这里 |
| `/Users/a1021500619/Documents/Codex/2026-06-30/ban` | AB 实验日报自动化上下文 | 保留自动化相关产物 |
| `/Users/a1021500619/xiaohongshu-ai-writer` | Cursor 项目之一 | Cursor 有对应项目 MCP 快照 |
| `/Users/a1021500619/Desktop/dify/dify` | Dify 项目 | 有项目级 `.agents`、`.codex`、`AGENTS.md`、`CLAUDE.md` |

### 10.2 日常 AI 使用习惯

这些习惯来自本机 Codex memories 和历史配置，迁移后建议继续写进新环境的个人规则：

- 读取飞书文档时，默认导出为本地 Markdown，而不是只做口头摘要。
- Soul 埋点/漏斗分析默认使用 `~/.agents/skills/company-event-sql/`。
- SQL 文件默认放到 `/Users/a1021500619/sql-sync`。
- 如果埋点 schema 支持参数，主动拆参数，不停留在 event 级。
- AB 实验报告需要输出完整指标原始值，显著指标前置。
- 多实验组实验必须逐个实验组输出，例如 10720 不能只报第一个实验组。
- 生产数据发飞书前要确认风险和发送对象；用户确认后再发送。
- 问“是否已经存在”时先查，再决定是否新建。
- 写课程/文档时要先看相邻文件风格，并同步 `syllabus.md` 等索引。
- 跨 agent 复用优先装到 `/Users/a1021500619/.agents/skills`。
- lark-cli sandbox auth 报 keychain 问题时，优先检查 `keychain-downgrade` 和 `master.key.file`。

## 11. 推荐迁移步骤

### 11.1 最小可用迁移

适合新机器快速恢复工作。

1. 安装基础命令：

```bash
brew install gh node jq
curl -LsSf https://astral.sh/uv/install.sh | sh
```

2. 安装/登录 Codex、Cursor、WorkBuddy、Trae、Claude。

3. 复制关键目录：

```bash
rsync -a ~/.agents/skills/ <new-machine>:~/.agents/skills/
rsync -a ~/.codex/skills/ <new-machine>:~/.codex/skills/
rsync -a ~/.codex/memories/ <new-machine>:~/.codex/memories/
rsync -a ~/.codex/automations/ <new-machine>:~/.codex/automations/
rsync -a ~/.cursor/mcp.json <new-machine>:~/.cursor/mcp.json
```

4. 手工迁移或重建 `~/.codex/config.toml` 中的：

- `model_provider = "soul-newapi"`
- `model = "gpt-5.5"`
- `mcp_servers.node_repl`
- `mcp_servers.feishu-project`
- enabled plugins
- trusted projects

5. 重新登录飞书：

```bash
lark-cli auth login
lark-cli auth status --json --verify
```

6. 如果 sandbox agent 读不到飞书凭据：

```bash
lark-cli config keychain-downgrade
```

7. 验证 skills：

```bash
find ~/.agents/skills -maxdepth 2 -name SKILL.md | wc -l
find ~/.codex/skills -maxdepth 2 -name SKILL.md | wc -l
```

### 11.2 完整迁移

适合几乎完整复刻本机状态。

建议复制：

```bash
~/.codex
~/.agents
~/.cursor
~/.workbuddy
~/.trae
~/.trae-cn
~/.lark-cli
~/Library/Application Support/lark-cli
~/Library/Application Support/Claude
~/Library/LaunchAgents/com.codex.feishu-calendar-*.plist
/Users/a1021500619/prd存档
/Users/a1021500619/Documents/探索相关
/Users/a1021500619/Documents/算法学习/多壁老虎机/多臂老虎机
/Users/a1021500619/sql-sync
```

不建议直接同步到公共云盘的敏感内容：

- `~/Library/Application Support/lark-cli/*.enc`
- `~/Library/Application Support/lark-cli/master.key.file`
- `~/.codex/auth.json`
- `~/.workbuddy/connectors/*/.credentials.json`
- 各类 `mcp.json` 中含 header/token 的字段

## 12. 迁移后验证清单

### 12.1 命令验证

```bash
codex --version
lark-cli --version
gh --version
uv --version
node --version
npm --version
jq --version
rg --version
```

### 12.2 飞书验证

```bash
lark-cli auth status --json --verify
lark-cli auth status --json --verify --profile leng-bot
lark-cli auth status --json --verify --profile lengjeans
```

检查点：

- `leng-bot` 能用 `--as bot` 创建/更新飞书文档。
- `lengjeans` bot 能给目标群 `oc_69f600fc5b412335e17401c22ddc4234` 发消息。
- docs/drive/base/im 相关 scopes 已补齐。

### 12.3 Codex 验证

```bash
grep -n "model_provider" ~/.codex/config.toml
grep -n "feishu-project" ~/.codex/config.toml
find ~/.agents/skills -maxdepth 2 -name SKILL.md | wc -l
find ~/.codex/skills -maxdepth 2 -name SKILL.md | wc -l
```

在 Codex 里测试：

- 问“我当前用的是什么模型”
- 让它读取一个飞书文档并导出 Markdown
- 让它识别 `company-event-sql` skill
- 让它列出 automations

### 12.4 Cursor / WorkBuddy / Trae 验证

Cursor：

```bash
cat ~/.cursor/mcp.json
find ~/.cursor/projects -maxdepth 2 -type d -name mcps | head
```

WorkBuddy：

```bash
cat ~/.workbuddy/mcp.json
cat ~/.workbuddy/.mcp.json
find ~/.workbuddy/skills-marketplace/skills -maxdepth 2 -name SKILL.md | wc -l
```

Trae：

```bash
find ~/.trae/skills -maxdepth 2 -name SKILL.md
find ~/.trae/mcps -maxdepth 2 -type d
```

## 13. 不要忘记的“个人默认规则”

迁移后建议写入 Codex/Cursor/WorkBuddy 的个人规则或 memory：

```markdown
- 用户主要工作区包括 `/Users/a1021500619/prd存档`、`/Users/a1021500619/Documents/探索相关`、`/Users/a1021500619/Documents/算法学习/多壁老虎机/多臂老虎机`、`/Users/a1021500619/sql-sync`。
- 读取飞书文档时优先导出 Markdown 到本地。
- 埋点、漏斗、Soul 事件 SQL 使用 `~/.agents/skills/company-event-sql/`，SQL 产物默认保存到 `/Users/a1021500619/sql-sync`。
- 埋点分析要主动拆参数。
- AB 实验报告输出全量原始指标，显著指标前置，多实验组逐组输出。
- 飞书生产数据发送前先确认目标和风险；确认后可使用对应 bot 发送。
- 飞书 CLI sandbox auth 如报 keychain 问题，执行 `lark-cli config keychain-downgrade`。
- 跨 agent 复用的 skills 优先安装到 `~/.agents/skills`。
```

## 14. 快速结论

最应该迁移的不是全部缓存，而是这几样：

1. `~/.agents/skills`：你的跨 agent 能力核心。
2. `~/.codex/config.toml`、`~/.codex/skills`、`~/.codex/memories`、`~/.codex/automations`：Codex 的模型、插件、习惯和定时任务。
3. `~/.cursor/mcp.json`、`~/.workbuddy/mcp.json`、`~/.workbuddy/.mcp.json`：其他 AI 工具的 MCP 入口。
4. `lark-cli` profiles 和重新授权流程：飞书相关工作的生命线。
5. 高频工作区：`prd存档`、`探索相关`、`多臂老虎机`、`sql-sync`。

大体积缓存如 WorkBuddy marketplace、Trae 扩展、Codex 插件 cache 可以复制，但不是第一优先级；新机器能联网时，让工具重新安装通常更干净。
