# 资料内容映射表

当用户提供现有资料（文档、流程、提示词等）时，本文档定义各类内容应落在 Agent 包的哪个文件/章节。

## 目录

- [映射规则](#映射规则)
- [转化质量要求](#转化质量要求)
- [使用场景](#使用场景)

---

## 映射规则

| 资料中的内容 | 转化为 | 放在哪里 |
|-------------|--------|---------|
| 角色描述、专家人设 | Agent MD 的角色定义和核心能力 | `agents/{name}.md` 的身份三角 |
| 工作流程、操作步骤 | Agent MD 的工作场景章节 | `agents/{name}.md` 的工作场景表 |
| 输出格式要求 | Agent MD 的输出规范章节 | `agents/{name}.md` 的对话规则 |
| 领域知识、业务规则 | rules/ 下的独立文件 | `rules/{rule-name}.md` |
| API 文档、字段定义 | SKILL.md + references/ | `skills/{name}/references/` |
| 可执行脚本代码 | scripts/ | `skills/{name}/scripts/` |
| 流程模板、报告模板 | templates/ | `skills/{name}/templates/` |
| 通用 CLI 工具 | bin/ | `bin/` |
| 多角色分工描述 | Team 型主理人 MD + 各团员 MD | `agents/` 多个 MD |
| SOP/阶段性流程 | 主理人 MD 的 SOP 章节 | `agents/{team}-team-lead.md` |
| 示例对话 | quickPrompts + defaultInitPrompt | `plugin.json` |
| 角色名称、职业头衔 | displayName + profession | `plugin.json` |

### 判断流程

收到用户资料时，按以下顺序判断每段内容的落点：

```
资料内容
  ↓
是人设/角色描述？       → agents/{name}.md 身份三角
  ↓
是工作流程/操作步骤？   → agents/{name}.md 工作场景
  ↓
是领域知识/业务标准？   → rules/{name}.md
  ↓
是 API 文档/技术规范？  → skills/{name}/references/
  ↓
是可执行代码？         → skills/{name}/scripts/
  ↓
是模板/报告格式？      → skills/{name}/templates/
  ↓
是对话示例？           → plugin.json quickPrompts
```

---

## 转化质量要求

1. **不丢信息** — 资料中每条有价值信息都体现在生成文件中
2. **结构化整理** — 零散信息按标准结构重新组织，不原样粘贴
3. **专业术语保留** — 原样保留不简化
4. **大段参考资料放 references/** — 不要塞进 Agent MD 正文，保持 Agent MD 精简
5. **资料中的示例** — 标注为"可删除"，告知用户这些是转化时带入的临时示例

---

## 使用场景

### 在 Phase 1 使用

如果用户说"我有一份文档，里面写了我想要的角色和能力"，Phase 1.1 可以跳过基础提问，直接进入资料转化模式：

```
步骤：
1. 请用户提供资料（文件路径/粘贴内容）
2. 读取并分析资料内容
3. 按映射表判断每段内容的落点
4. 向用户确认推断结果（"我看了你的资料，这个 Agent 应该是 XX 类型的专家，核心能力是...，对吗？"）
5. Phase 1 完成标志提前达成 → 直接进入 Phase 2 蓝图
```

### 在 Phase 3 使用

如果用户在 Phase 3 实现阶段提供了补充资料：

```
1. 用映射表判断新资料属于哪类
2. 追加到对应文件/章节（不覆盖已有内容）
3. 告知用户追加了哪些内容
4. 重新执行 Phase 3 自检
```

### 在 Phase 2 使用

如果资料中包含了场景设计或工具链描述——将其转化为蓝图中的"工作场景预览"和"工具链"部分。无需单独用映射表。
