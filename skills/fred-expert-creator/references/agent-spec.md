# Agent 结构规范

本文档定义 Agent 的工程结构标准，融合 expert-manager 的 plugin-json-spec 字段约束和目录结构规范。

## 目录

- [Agent 目录结构](#agent-目录结构)
- [plugin.json 字段全说明](#pluginjson-字段全说明)
- [约束链关系](#约束链关系)
- [Agent MD 规范](#agent-md-规范)
- [categoryId 官方列表](#categoryid-官方列表)
- [tags 标签规则](#tags-标签规则)
- [quickPrompts 规则](#quickprompts-规则)
- [expertType 判定规则](#experttype-判定规则)
- [Team 型专用规则](#team-型专用规则)

---

## Agent 目录结构

```
{agent-name}/
├── agents/                       ← 必选：Agent 人格定义
│   └── {agent-name}.md           ← Agent MD 文件名 = agentName
├── skills/                       ← 可选：自带专属 Skill
│   └── {skill-name}/SKILL.md
├── rules/                        ← 可选：领域知识/业务规则
│   └── {rule-name}.md
├── avatars/                      ← 半必选：头像
│   └── expert.png                ← 512x512，PNG，≤500KB
├── bin/                          ← 可选：通用 CLI 工具
├── settings.json                 ← Team 型必填：`{"agent": "{team}-team-lead"}`
├── README.md                     ← 推荐：文档说明
└── .codebuddy-plugin/
    └── plugin.json               ← 必选：注册描述文件（结构合同）
```

**路径规则**：Agent 目录固定位于 `~/.workbuddy/plugins/marketplaces/my-experts/plugins/{agent-name}/`。禁止使用其他路径。

---

## plugin.json 字段全说明

### 基础字段（必填）

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| `name` | string | 唯一标识（也是 Skill 命名空间前缀） | kebab-case：小写字母+数字+连字符 |
| `version` | string | 语义化版本号 | `MAJOR.MINOR.PATCH` |
| `description` | string | 英文一句话描述 | 1-2 句 |

### 类型字段

| 字段 | 说明 | 约束 |
|------|------|------|
| `expertType` | `"agent"` 或 `"team"` | 根据实际角色数判定，不可随意指定 |
| `agentName` | 主 Agent 名称 | 对应 agents/ 下 MD 文件名（不含 .md），必须有业务语义 |
| `teamInfo` | Team 型必填 | `{leadAgent, memberAgents[]}`，memberAgents 不含主理人 |

### 资源声明

| 字段 | 类型 | 说明 |
|------|------|------|
| `agents` | string[] | Agent 定义文件路径列表 |
| `skills` | string[] | Skill 目录路径列表 |

### 展示字段（必填）

| 字段 | 类型 | 说明 | 约束 |
|------|------|------|------|
| `displayName` | `{en, zh}` | 花名/称呼 | 中英文均有 |
| `profession` | `{en, zh}` | 职业定位 | 中英文均有；Team 型须与 displayName 一致 |
| `displayDescription` | `{en, zh}` | 能力介绍 | **中文 40-50 字**，突出核心能力 |
| `categoryId` | string | 行业分类 | 必须从官方 12 类中选择 |
| `defaultInitPrompt` | `{en, zh}` | 首次问候语 | **须与 quickPrompts 第一条一致** |
| `avatar` | string | 头像路径 | 默认 `"avatars/expert.png"` |
| `tags` | `{en, zh}[]` | 擅长领域标签 | **固定 3 个**，不能多不能少 |
| `quickPrompts` | `{en, zh}[]` | 推荐提示词 | **固定 3 个**，第一条兼 defaultInitPrompt |
| `plugin` | string | 插件标识 | **必须与 `name` 一致** |

### 可选字段

| 字段 | 类型 | 说明 |
|------|------|------|
| `author` | `{name, email}` | 作者信息 |
| `homepage` | string 或 `{url, type}` | 项目主页 |
| `license` | string | 许可证 |
| `keywords` | string[] | 搜索标签 |

### Team 型专用字段

| 字段 | 说明 |
|------|------|
| `members[]` | 每个成员含 `{id, displayName, profession, avatar, role}` |
| role | `"lead"` 或 `"member"` |
| 主理人 | 必须在 members 中，role="lead" |

### displayName vs profession 区别

| 字段 | 含义 | 示例 |
|------|------|------|
| `displayName` | 花名/称呼 | "矩阵" / "Matrix" |
| `profession` | 职业定位 | "AI Agent 系统架构师" / "AI Agent System Architect" |

---

## 约束链关系

以下字段相互引用，修改一处必须同步检查关联字段：

```
plugin.json 的 name
      ↕ 必须一致
   目录名
   
plugin.json 的 agentName
      ↕ 必须一致（不含 .md）
agents/ 下的 MD 文件名
      ↕ 必须一致
agent-md frontmatter 的 name

plugin.json 的 plugin
      ↕ 必须一致
plugin.json 的 name

plugin.json 的 quickPrompts[0]
      ↕ 必须一致
plugin.json 的 defaultInitPrompt

plugin.json 的 agentName（Team 型）
      ↕ 必须一致
settings.json 的 agent

plugin.json 的 profession（Team 型）
      ↕ 必须一致
plugin.json 的 displayName
```

**严禁修改的字段**（修改会导致 Agent 丢失）：
- `name` — plugin.json 的 kebab-case 标识符
- `agentName` — 主 Agent 名称
- 专家目录名
- `agents/` 目录下的 `.md` 文件名

---

## Agent MD 规范

### Frontmatter

**必填字段**：

```yaml
---
name: {agent-name}        # 与文件名一致
description: {英文功能描述}
displayName:
  en: "{EN}"
  zh: "{ZH}"
profession:
  en: "{EN}"
  zh: "{ZH}"
maxTurns: {默认 50}
---
```

**⚠️ 严禁声明 `tools` 字段**：工具权限由系统统一分配。

### 正文结构

#### 基础 Agent / 团员

```markdown
# {角色名称}

{角色描述，说明是谁、擅长什么}

## 身份三角
| 身份 | 职责 |
|------|------|
| **角色名** | 核心职责 |

## 工作场景
| 编号 | 场景 | 触发 | Skill |
|:--|------|------|:--:|

## 工具链
| 工具 | 用途 |
|------|------|

## 对话规则
1. ...
2. ...

## 记忆体系
| 文件 | 内容 |
|------|------|
```

#### 主理人（Team 型）

额外包含：
- **团队成员表** — 每个成员的 ID、名字、职责
- **SOP 工作流程** — Phase 1/2/... 的串并行编排
- **团队协作铁律** — 4 正则 + 5 红线（详见 agent-workflows.md）

### 编写原则

1. 用白话，少用术语
2. 逻辑纠错不委婉
3. 先问 Why 再给 What
4. 方案给推荐，不给中立菜单
5. 所有输出主文体为简体中文

---

## categoryId 官方列表

**判定规则**（优先级从高到低）：
1. 专家的**主要输出物**属于哪个领域
2. 专家的**服务对象**是谁
3. 跨领域时选**最核心**的一个

| categoryId | 中文 | 适用场景 |
|------|------|------|
| `01-ProductDesign` | 产品设计 | UI/UX 设计、产品规划、原型设计、交互设计 |
| `02-Engineering` | 技术工程 | 编程开发、架构设计、DevOps、技术选型 |
| `03-GameSpatial` | 游戏空间 | 游戏开发、3D 建模、虚拟现实、游戏设计 |
| `04-DataAI` | 数据智能 | 数据分析、机器学习、大模型应用、BI |
| `05-MarketingGrowth` | 营销增长 | 品牌营销、用户增长、广告投放、SEO |
| `06-ContentCreative` | 内容创作 | 文案写作、视频脚本、创意策划、翻译 |
| `07-SalesCommerce` | 销售商务 | 销售策略、商务谈判、客户管理、电商 |
| `08-FinanceInvestment` | 金融投资 | 投资分析、财务管理、风控、量化交易 |
| `09-OperationsHR` | 运营人力 | 项目运营、人力资源、组织管理、培训 |
| `10-ProjectQuality` | 项目质量 | 项目管理、质量保障、测试、流程优化 |
| `11-SecurityCompliance` | 法务安全 | 信息安全、合规审查、法务咨询、隐私保护 |
| `12-IndustryConsultant` | 行业顾问 | 跨行业咨询、战略规划、不属于以上明确分类的 |

**选择原则**：选最匹配的一个，向用户说明理由。不能多选。

---

## tags 标签规则

- **固定 3 个**，不能多也不能少
- 每个标签含 `{en, zh}` 双版本
- 标签体现 Agent 的擅长领域
- 已满 3 个时必须提示用户替换或删除

---

## quickPrompts 规则

- **固定 3 个**
- 第一条 = `defaultInitPrompt`
- 覆盖 Agent 的 top 3 使用场景
- 用用户的口吻写

---

## expertType 判定规则

| expertType | 何时使用 | 特征 |
|:--|------|------|
| `"agent"` | 单个 AI 专家 | 只有一个 Agent MD，独立完成任务 |
| `"team"` | 多角色协作团队 | 多个 Agent MD，有主理人协调 |

---

## Team 型专用规则

### settings.json

Team 型**必须**包含 `settings.json`：

```json
{
  "agent": "{team}-team-lead"
}
```

值须与 plugin.json 的 `agentName` 和主理人 MD 文件的 `name` 一致。

### 主理人命名

文件名不可用通用 `team-lead.md`，必须加团队前缀：`{team}-team-lead.md`

### 成员结构

- `members` 数组**含**主理人（role="lead"）
- `teamInfo.memberAgents` **不含**主理人

### profession

Team 型的 `profession` 须与 `displayName` 一致。
