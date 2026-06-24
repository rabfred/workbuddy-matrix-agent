# 合规检查清单

本文档整合 expert-manager 的 12 条铁律，按严重程度分级，用于 Phase 4.1 合规检查。

## 目录

- [阻断级问题](#阻断级问题)
- [警告级问题](#警告级问题)
- [检查流程](#检查流程)
- [常见错误与修复](#常见错误与修复)

---

## 阻断级问题

不修复则 Agent 不可用的致命错误。

### B1 — 主键一致性

| 检查项 | 规则 | 示例 |
|------|------|------|
| `name` 格式 | kebab-case（小写字母+连字符） | ✅ `matrix-agent` ❌ `矩阵Agent` |
| `name` = 目录名 | plugin.json 的 name 必须等于专家目录名 | 目录 `matrix-agent/` → name: `matrix-agent` |
| `agentName` = MD 文件名 | agentName 必须等于 `agents/` 下 MD 文件名（不含 .md） | `agents/my-expert.md` → agentName: `my-expert` |
| `agents` 路径正确 | agents 数组中的路径必须与物理文件一致 | `["./agents/my-expert.md"]` |
| `plugin` = `name` | plugin 字段值必须与 name 一致 | name: `my-agent` → plugin: `my-agent` |

**严禁修改的字段**（修改会导致 Agent 丢失）：
- plugin.json 的 `name`
- plugin.json 的 `agentName`
- 专家目录名
- `agents/` 目录下的 `.md` 文件名

> 如果用户要求改这些，告知：改名需要重新创建 Agent，不支持原地改名。

### B2 — 安全约束

| 检查项 | 规则 |
|------|------|
| Agent MD frontmatter | **禁止**声明 `tools` 字段 |
| 原因 | 工具权限由系统统一分配，开发者不能自行宣告 |

### B3 — 占位符清理

| 检查项 | 规则 |
|------|------|
| 所有文件 | 不含 `[TODO]` 占位符 |
| 原因 | validate_expert.py 和 register_expert.py 都会检查，含 TODO 直接拒绝 |

### B4 — Team 型专有检查

| 检查项 | 规则 |
|------|------|
| `settings.json` | Team 型**必须**存在，内容为 `{"agent": "{team}-team-lead"}` |
| 主理人文件名 | 必须加团队前缀，如 `trading-team-lead.md`，不可用 `team-lead.md` |
| `members` 含主理人 | members 数组中主理人 role="lead" |
| `teamInfo.memberAgents` 不含主理人 | teamInfo 的 memberAgents 仅列团员 |
| `profession` = `displayName` | Team 型的 profession 必须与 displayName 一致 |

---

## 警告级问题

影响展示但不阻断系统运行。

### W1 — 数量约束

| 检查项 | 规则 | 超标处理 |
|------|------|------|
| `tags` | 恰好 3 个，中英文齐全 | 超过 3 个必须提示用户替换或删除 |
| `quickPrompts` | 恰好 3 个，中英文齐全 | 超过 3 个必须提示用户替换或删除 |
| `displayDescription` | 中文 40-50 字 | 超出范围需调整精简 |

### W2 — 展示字段完整性

| 检查项 | 规则 |
|------|------|
| `displayName` | 中英文都有 |
| `profession` | 中英文都有 |
| `defaultInitPrompt` | = quickPrompts[0] |
| `avatar` | 路径指向存在的文件 |

### W3 — categoryId 合理性

| 检查项 | 规则 |
|------|------|
| 是否在官方列表中 | 必须是 01-ProductDesign 至 12-IndustryConsultant 之一 |
| 选择理由 | 必须向用户说明为什么选这个分类（基于输出物或服务对象） |

---

## 检查流程

Phase 4.1 按以下顺序执行：

```
1. 先查 B1（主键一致性）
   → 任何不一致 → 立即修复，不继续
   
2. 再查 B2（安全约束）+ B3（占位符）
   → 发现问题 → 修复

3. 查 B4（Team 型专有）
   → 仅 Team 型 Agent 执行

4. 所有阻断清零后 → 查 W1-W3（警告级）
   → 警告项 → 告知用户确认后修复

5. 全部通过 → 进入 Phase 4.2 系统校验
```

---

## 常见错误与修复

| 错误现象 | 根因 | 修复 |
|------|------|------|
| validate_expert.py 报 "name mismatch" | plugin.json 的 name 与目录名不一致 | 统一为 kebab-case |
| validate_expert.py 报 "TODO found" | 文件中残留 `[TODO]` | 逐文件搜索并删除 |
| register_expert.py 报 "validation failed" | 未通过 validate 就注册 | 先跑 validate，通过后再 register |
| Agent 面板不显示 | 未注册或注册失败 | 检查 marketplace.json 是否有该 Agent 条目 |
| 头像不显示 | avatar 路径指向不存在的文件 | 检查 avatars/ 目录和 plugin.json 的 avatar 字段 |
| Team 型启动失败 | 缺少 settings.json 或 agentName 不匹配 | 创建 settings.json，确认 agent 字段指向主理人 ID |
