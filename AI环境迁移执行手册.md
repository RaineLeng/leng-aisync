# AI 环境迁移执行手册

版本：2026-07-01  
用途：把本文档交给新机器上的 AI agent，让它按目标状态自动安装、配置和验证 Codex / Cursor / WorkBuddy / Trae / lark-cli / skills / MCP / 自动化任务。

> 给新机器 agent 的第一句话：  
> 请把这份文档当作执行规格，不要只总结。按“目标状态 -> 安装 -> 配置 -> 验证”的顺序执行。遇到 secret、token、OAuth、公司内网权限时不要编造，要求用户重新授权或填入占位符。

## 0. 迁移原则

1. 路径必须以变量表达，不能硬编码旧机器绝对路径。
2. 可复制的是 skills、配置模板、工作流规则；不可明文复制的是 token、password、app secret、OAuth 凭据。
3. 先恢复最小可用环境，再恢复缓存、历史会话和自动化。
4. 所有安装和配置完成后必须运行验证命令。

## 1. 路径变量

新机器 agent 先设置这些变量，并根据实际机器替换：

```bash
export USER_HOME="$HOME"
export CODEX_HOME="$HOME/.codex"
export SHARED_AGENT_HOME="$HOME/.agents"
export SHARED_SKILLS_DIR="$HOME/.agents/skills"
export CURSOR_HOME="$HOME/.cursor"
export WORKBUDDY_HOME="$HOME/.workbuddy"
export TRAE_HOME="$HOME/.trae"
export TRAE_CN_HOME="$HOME/.trae-cn"
export LARK_CLI_HOME="$HOME/.lark-cli"
export LARK_CLI_SUPPORT_DIR="$HOME/Library/Application Support/lark-cli"
export AI_WORKSPACE_ROOT="$HOME/Documents/Codex"
export SQL_SYNC_DIR="$HOME/sql-sync"
export PRD_ARCHIVE_DIR="$HOME/prd存档"
export EXPLORATION_DIR="$HOME/Documents/探索相关"
export BANDIT_COURSE_DIR="$HOME/Documents/算法学习/多壁老虎机/多臂老虎机"
```

如果新机器目录结构不同，保持变量名不变，只改变量值。

## 2. 目标状态

### 2.1 必备命令

新机器最终应存在：

| 命令 | 用途 | 验证 |
|---|---|---|
| `codex` | Codex CLI / Desktop 后端 | `codex --version` |
| `lark-cli` | 飞书/Lark CLI | `lark-cli --version` |
| `soul` | Soul 内部认证/工具链 | `soul --help` |
| `uv` | Python 工具和 MCP runner | `uv --version` |
| `gh` | GitHub CLI | `gh --version` |
| `node` / `npm` | Node 工具链、MCP、前端项目 | `node --version && npm --version` |
| `python3` | Python 脚本运行 | `python3 --version` |
| `jq` | JSON 处理 | `jq --version` |
| `rg` | 快速搜索 | `rg --version` |

推荐安装：

```bash
brew install node jq ripgrep gh
curl -LsSf https://astral.sh/uv/install.sh | sh
```

`codex`、`lark-cli`、`soul` 多数情况下来自公司/应用安装包或内部安装流程。若命令不存在，新机器 agent 应提示用户提供安装来源或登录公司网络。

### 2.2 目录目标

```bash
mkdir -p "$CODEX_HOME" \
  "$SHARED_SKILLS_DIR" \
  "$CURSOR_HOME" \
  "$WORKBUDDY_HOME" \
  "$TRAE_HOME" \
  "$TRAE_CN_HOME" \
  "$LARK_CLI_HOME" \
  "$AI_WORKSPACE_ROOT" \
  "$SQL_SYNC_DIR"
```

## 3. Codex 配置

### 3.1 Codex config 目标

目标文件：

```bash
$CODEX_HOME/config.toml
```

需要具备这些配置块。若已有配置，合并而不是覆盖。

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

[features]
responses_websockets_v2 = false
js_repl = false
memories = true

[memories]
generate_memories = true
use_memories = true

[mcp_servers.feishu-project]
url = "https://project.feishu.cn/mcp_server/v1"
```

如果 Codex Desktop 已安装，`node_repl` MCP 通常由 Codex 自动写入。不要在不知道新机器 Codex app 路径时硬编码旧机器路径。

### 3.2 Codex 插件目标

应启用：

```toml
[plugins."documents@openai-primary-runtime"]
enabled = true

[plugins."pdf@openai-primary-runtime"]
enabled = true

[plugins."spreadsheets@openai-primary-runtime"]
enabled = true

[plugins."presentations@openai-primary-runtime"]
enabled = true

[plugins."template-creator@openai-primary-runtime"]
enabled = true

[plugins."browser@openai-bundled"]
enabled = true

[plugins."computer-use@openai-bundled"]
enabled = true

[plugins."ai-pm-workflow@pm-workflow"]
enabled = true
```

PM workflow marketplace：

```toml
[marketplaces.pm-workflow]
source_type = "git"
source = "http://code.soulapp-inc.cn/huangjiangheng/pm-workflow.git"
```

新机器 agent 执行策略：

1. 先检查 `codex plugin list`。
2. 缺什么再用 Codex 插件安装命令安装。
3. 如果公司 git 源不可达，提示用户连接公司网络/VPN。

## 4. Skills 目标清单

### 4.1 共享 skills 安装位置

所有跨 agent 复用 skills 应放在：

```bash
$SHARED_SKILLS_DIR
```

原则：

- 飞书、SQL、AB、埋点、Soda Coca 等公司工作流 skills 优先安装到 shared 目录。
- Codex 专属系统 skills 可以留在 `$CODEX_HOME/skills`。
- 新机器 agent 不应只装到某个工具私有目录，否则 Cursor/Trae/WorkBuddy/Codex 之间难复用。

### 4.2 必装共享 skills

新机器应确保 `$SHARED_SKILLS_DIR/<skill-name>/SKILL.md` 存在：

```text
ab-experiment-analysis
bury-query-assistant
company-event-sql
data-agent-sql-executor
find-skills
soda-coca
sql-code-review
sigma
lark-approval
lark-apps
lark-attendance
lark-base
lark-calendar
lark-contact
lark-doc
lark-drive
lark-event
lark-im
lark-mail
lark-markdown
lark-minutes
lark-note
lark-okr
lark-openapi-explorer
lark-shared
lark-sheets
lark-skill-maker
lark-slides
lark-task
lark-vc
lark-vc-agent
lark-whiteboard
lark-wiki
lark-workflow-meeting-summary
lark-workflow-standup-report
```

验证：

```bash
find "$SHARED_SKILLS_DIR" -maxdepth 2 -name SKILL.md | sort
```

如果缺少飞书官方 skills：

1. 先安装/更新 `lark-cli`。
2. 使用 lark-cli 官方 skills 更新流程。
3. 确保生成/同步到 `$SHARED_SKILLS_DIR`。

如果缺少公司自定义 skills：

- `ab-experiment-analysis`
- `bury-query-assistant`
- `company-event-sql`
- `data-agent-sql-executor`
- `soda-coca`
- `sql-code-review`

新机器 agent 应提示用户提供内部 skill 包 URL，或从旧机器备份复制对应目录。

### 4.3 Codex 产品/市场分析 skills

目标位置：

```bash
$CODEX_HOME/skills
```

应包含：

```text
pmf-analysis
discover-competitive-analysis
product-analysis
discover-market-sizing
positioning-statement
product-review-analysis
pestel-analysis
```

验证：

```bash
find "$CODEX_HOME/skills" -maxdepth 2 -name SKILL.md | sort
```

## 5. MCP 配置目标

### 5.1 Codex MCP

Codex 至少需要：

```toml
[mcp_servers.feishu-project]
url = "https://project.feishu.cn/mcp_server/v1"
```

如果 Codex Desktop 自动生成 `node_repl`，保留它。

### 5.2 Cursor MCP

目标文件：

```bash
$CURSOR_HOME/mcp.json
```

目标内容：

```json
{
  "mcpServers": {
    "feishu-project": {
      "url": "https://project.feishu.cn/mcp_server/v1"
    }
  }
}
```

如果已有其他 MCP，合并该 server，不覆盖全文件。

### 5.3 WorkBuddy MCP

目标文件：

```bash
$WORKBUDDY_HOME/mcp.json
```

目标内容：

```json
{
  "mcpServers": {
    "feishu-project": {
      "url": "https://project.feishu.cn/mcp_server/v1",
      "transport": "sse",
      "disabled": false
    }
  }
}
```

可选本地 connector proxy：

```json
{
  "mcpServers": {
    "connector-proxy": {
      "type": "http",
      "url": "http://127.0.0.1:58621/mcp",
      "description": "Aggregated proxy containing MCP servers"
    }
  }
}
```

不要迁移 WorkBuddy connector 的明文凭据。需要的 connector 在新机器重新授权。

### 5.4 Claude Desktop

当前无必须 MCP。若新机器需要 Claude 也接入飞书项目，可在 Claude Desktop MCP 配置中加入同样的 `feishu-project` remote server，具体格式按 Claude 当前版本要求执行。

## 6. lark-cli / 飞书配置

### 6.1 目标 profile

新机器最终至少应配置这些 profile/app：

| profile | 用途 |
|---|---|
| 默认用户 app | 日常飞书文档/云盘/表格操作 |
| `leng-bot` | 用 bot 身份创建/更新飞书文档 |
| `lengjeans` | 用 bot 身份发送 AB 实验日报到群 |

不要从本文档寻找 app secret。新机器 agent 应让用户在安全输入通道提供，或让用户执行登录授权。

### 6.2 登录与授权

```bash
lark-cli auth login
lark-cli auth status --json --verify
lark-cli auth status --json --verify --profile leng-bot
lark-cli auth status --json --verify --profile lengjeans
```

如果 sandbox 中报：

```text
keychain Get failed: keychain not initialized
```

请用户在普通 macOS 终端执行：

```bash
lark-cli config keychain-downgrade
```

然后重新验证。

### 6.3 飞书权限要求

常用权限域：

- docs/docx 读取、创建、更新
- drive 文件读写/导入
- wiki 节点读取/创建
- sheets/base 读写
- im bot 发消息
- calendar/task/vc/minutes 按需授权

如果 lark-cli 返回 `_notice` 或 missing scopes，新机器 agent 应调用 `lark-shared` skill 分析缺失权限，然后让用户补授权。

## 7. 自动化任务目标

### 7.1 Codex automations

目标目录：

```bash
$CODEX_HOME/automations
```

需要恢复两个本地任务。

#### 每日 AB 实验监控

目标：

- 每天 10:00，Asia/Shanghai
- 查询实验 `10509`、`10720`
- 生产环境：`PLATFORM_ENV=prod`
- 发送 bot：`lengjeans`
- 发送群：由用户确认后填入目标 chat id
- 10720 多实验组必须分别输出，不能只输出第一个实验组

执行要求：

1. 使用 `ab-experiment-analysis` skill。
2. 先查实验 detail。
3. 识别对照组和所有实验组。
4. 每个实验组单独与对照组 compare。
5. 输出所有指标原始值。
6. 显著指标前置。
7. 发送前验证 `lengjeans` 是 bot 身份。

#### 产品经理研发知识每日文档

目标：

- 每天 09:00，Asia/Shanghai
- 使用 `sigma` / 飞书文档 skills 产出每日学习文档
- 使用 `leng-bot --as bot`
- 文档放在用户指定的飞书母文档/wiki 下
- 子文档标题只写主题，不带 Day 编号
- Day 编号只写入母文档索引

新机器迁移时必须让用户重新确认：

- 母文档/wiki URL
- `wiki_node_token`
- `doc_token`
- bot 是否有该节点写权限

### 7.2 macOS LaunchAgents：飞书日历同步

若用户仍需要“飞书日历同步到苹果日历”，新机器 agent 应恢复一个本地同步服务：

目标目录：

```bash
$EXPLORATION_DIR/work/feishu_calendar_sync
```

目标脚本：

```bash
$EXPLORATION_DIR/work/feishu_calendar_sync/serve_ics.sh
$EXPLORATION_DIR/work/feishu_calendar_sync/refresh_feishu_ics.sh
```

LaunchAgents 模板：

```bash
$HOME/Library/LaunchAgents/com.codex.feishu-calendar-server.plist
$HOME/Library/LaunchAgents/com.codex.feishu-calendar-refresh.plist
```

执行：

```bash
launchctl load "$HOME/Library/LaunchAgents/com.codex.feishu-calendar-server.plist"
launchctl load "$HOME/Library/LaunchAgents/com.codex.feishu-calendar-refresh.plist"
```

如果脚本不存在，不要空建 plist。先让用户提供旧脚本或让 agent 重新实现同步逻辑。

## 8. 工作区目标

新机器 agent 应创建或接入这些工作区变量：

| 变量 | 用途 |
|---|---|
| `$PRD_ARCHIVE_DIR` | PRD/需求归档、飞书文档解析 |
| `$EXPLORATION_DIR` | 学习路线、飞书日历同步、产品研发知识自动化 |
| `$BANDIT_COURSE_DIR` | 多臂老虎机课程与模拟器 |
| `$SQL_SYNC_DIR` | SQL 产物目录 |
| `$AI_WORKSPACE_ROOT` | Codex 项目型输出目录 |

工作区规则：

- 读取飞书文档时，默认导出 Markdown 到本地。
- PRD/需求类任务先检查是否已有树图/结构文档，不要重复创建。
- 写课程内容前先读相邻文件风格，并同步 `syllabus.md`。
- SQL 产物默认写入 `$SQL_SYNC_DIR`。

## 9. 日常工作流规则

新机器 agent 应把下面内容写入自己的长期规则/记忆：

```markdown
- 用户主要做 PRD/飞书文档、Soul 埋点漏斗、AB 实验日报、SQL 查询、AI skills/MCP 配置、产品/市场分析、学习路线文档。
- 读取飞书文档时优先导出 Markdown 到本地，而不是只总结。
- Soul 埋点/漏斗/公司事件分析默认使用 `company-event-sql` skill。
- SQL 产物默认保存到 `$SQL_SYNC_DIR`。
- 埋点分析如果 schema 支持参数值，要主动拆参数。
- AB 实验报告要输出所有指标原始值，显著指标前置。
- 多实验组实验必须逐个实验组输出，不要只看第一个实验组。
- 生产数据发送到飞书前先提示风险并等待用户确认。
- 当用户问“是否已经存在”时，先查本地/飞书，再决定是否创建。
- 跨 agent 复用 skills 优先安装到 `$SHARED_SKILLS_DIR`。
- lark-cli sandbox auth 报 keychain 时，优先处理 `keychain-downgrade`。
```

## 10. 新机器 agent 执行流程

### 10.1 第一阶段：探测

```bash
whoami
pwd
command -v codex || true
command -v lark-cli || true
command -v soul || true
command -v uv || true
command -v gh || true
command -v node || true
command -v npm || true
command -v python3 || true
command -v jq || true
command -v rg || true
```

### 10.2 第二阶段：安装缺失命令

用系统包管理器安装：

```bash
brew install node jq ripgrep gh
```

安装 `uv`：

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

`codex`、`lark-cli`、`soul` 若缺失，向用户确认公司内部安装方式。

### 10.3 第三阶段：创建目录

```bash
mkdir -p "$CODEX_HOME" "$SHARED_SKILLS_DIR" "$CURSOR_HOME" "$WORKBUDDY_HOME" "$TRAE_HOME" "$TRAE_CN_HOME" "$SQL_SYNC_DIR"
```

### 10.4 第四阶段：恢复配置

1. 合并 `$CODEX_HOME/config.toml`。
2. 合并 `$CURSOR_HOME/mcp.json`。
3. 合并 `$WORKBUDDY_HOME/mcp.json`。
4. 安装/复制 shared skills。
5. 安装/复制 Codex skills。
6. 登录 lark-cli。
7. 配置 automations。

### 10.5 第五阶段：验证

```bash
codex --version
lark-cli --version
lark-cli auth status --json --verify
find "$SHARED_SKILLS_DIR" -maxdepth 2 -name SKILL.md | wc -l
find "$CODEX_HOME/skills" -maxdepth 2 -name SKILL.md | wc -l
test -f "$CURSOR_HOME/mcp.json" && cat "$CURSOR_HOME/mcp.json"
test -f "$WORKBUDDY_HOME/mcp.json" && cat "$WORKBUDDY_HOME/mcp.json"
test -d "$SQL_SYNC_DIR" && echo "SQL sync dir OK"
```

成功标准：

- `lark-cli auth status --json --verify` 成功。
- shared skills 至少包含飞书全家桶、`company-event-sql`、`ab-experiment-analysis`、`soda-coca`。
- Codex 可以看到 `feishu-project` MCP。
- Cursor/WorkBuddy 至少有 `feishu-project` MCP。
- `$SQL_SYNC_DIR` 存在。

## 11. 不迁移/不自动写入的内容

新机器 agent 不应把下面内容写进文档或配置，除非用户在安全通道提供：

- app secret
- password
- OAuth token
- API key
- `Authorization` header
- WorkBuddy connector credentials
- lark-cli 加密凭据和 master key
- 生产群 chat id 的发送动作

可以写入的是：

- profile 名称
- skill 名称
- MCP URL
- 配置模板
- 工作区变量
- 验证命令

## 12. 迁移完成后给用户的汇报格式

新机器 agent 完成后，应按这个格式汇报：

```markdown
## 迁移结果

### 已完成
- [x] 基础命令安装/验证
- [x] Codex config 合并
- [x] Cursor MCP 配置
- [x] WorkBuddy MCP 配置
- [x] shared skills 恢复
- [x] lark-cli 登录验证
- [x] SQL 输出目录创建

### 需要用户补授权
- profile / 权限 / 原因

### 未完成
- 项目 / 原因 / 下一步

### 验证输出
粘贴关键命令结果，不要粘贴 secret。
```

