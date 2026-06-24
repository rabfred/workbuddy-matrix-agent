---
name: matrix-core
description: 矩阵核心执行引擎。处理 S1(版本升级)、S3(PM运营)、交叉检测、IMA归档、发布上线、优先级排列、逆向工程交叉检测。由矩阵 Agent 按需调度。
agent_created: true
---

# Matrix Core — 执行引擎

矩阵的操作系统。处理版本管理、交叉检测、归档、发布、日志运营。

> 创建 Skill/Expert 已独立为 `fred-skill-creator` 和 `fred-expert-creator`，不走此引擎。

## 子流程

### mc-1: 版本升级

触发：多模块联动或 Fred 要求基线统一。

版本号规则：
- 接口修正 → 补丁 +1 (V3.3.1 → V3.3.2)
- 功能新增 → 子版本 +1 (V3.3.1 → V3.4.0)
- 架构重构 → 主版本 +1 (V3.3.1 → V4.0.0)

批量更新位置：
- 各 SKILL.md version 字段
- 各 plugin.json version
- 架构主文档（IMA）
- MEMORY.md 基线表 + 版本演进记录

### mc-2: 全局交叉检测

触发：任何架构变更后按需执行。不经过 Fred 确认——架构变更铁律。

```
① 基于变更范围确定检查清单

② 逐模块 4 维度检查：
   维度1 — 上下游双向一致：A说B是下游 ↔ B说A是上游
   维度2 — 命名对齐：参数名在所有模块统一
   维度3 — 版本号：SKILL.md vs IMA文档 vs MEMORY.md基线
   维度4 — 架构主文档：是否需要刷新

③ 输出检测报告 + 修复所有问题：
   | 问题 | 模块 | 严重程度 | 修复状态 |
   
质量门：所有问题清零。
```

### mc-3: PM 运营

触发：工作日 17:00 Cron 或 Fred 手动召唤。

```
① 读 tasks.md → 当天任务（用新格式：项目类型/相关功能模块/解决的问题）
② 生成任务汇总（按项目类型→相关功能模块分层归类，去技术细节）
③ 生成 PM Log：日期 / 任务汇总 / 关键决策 / 问题方案 / 下一步
④ 保存 PM_Log_YYYY-MM-DD.md + 上传 IMA
⑤ 如有新规则/偏好 → 写入 MEMORY.md
```

规则：周末不执，429静默降级，缺失字段兼容旧格式。

### mc-4: Expert 逆向工程交叉检测

触发：S6 Expert 部署注册完成后自动。

```
① 检查新 Expert 与现有模块的命名冲突：
   → 新 Expert 的 Skill 名称是否与现有体系重名
   → 新 Expert 的 Agent 名称是否与已有专家冲突

② 检查接口影响（如果新 Expert 调用现有 Skill）：
   → 现有 Skill 是否允许外部调用
   → 输入/输出格式是否兼容

③ 输出检测报告：
   | 检测项 | 状态 | 说明 |
   冲突判定：✅ 无冲突 / ⚠️ 需确认 / ❌ 阻断

④ 可选触发 IMA 归档：
   → 生成逆向工程记录文档
   → 上传 IMA
```

规则：
- 产出的 Expert 默认为独立模块，不强制关联现有体系
- 只有 Fred 明确说「需要联动」时才做强关联检测
- 阻断级问题（❌）通知 Fred，不自动修复

### mc-5: IMA 归档

触发：任何 Skill/Expert 完成后按需。

```
① 基于产出物生成模块技术文档(Markdown)
② 上传 IMA（对应模块文件夹）：
   preflight → create_media → cos-upload → add_knowledge
③ 更新 MEMORY.md 基线表
```

编码规则：
- 含中文 JSON → Node.js HTTPS（禁止 curl+bash）
- COS 上传 → cos-upload.cjs（HMAC-SHA1 签名）

### mc-6: 发布上线

触发：归档完成后。

| 类型 | 操作 |
|------|------|
| 新建 Skill | 放置到目标目录（~/.workbuddy/skills/ 或专家 skills/）+ 更新 plugin.json |
| 修改 Skill | 直接替换 SKILL.md |
| 新建/修改 Expert | expert-manager 的 validate + register |

发布后通知：

```
"X 已上线。你可以 [在技能面板看到 / @唤起 / 在专家团加载] 使用。"
```

### mc-7: 优先级排列

触发：Fred 问"先做哪个？"

```
① 从 tasks.md 读所有待处理任务
② 每项打分：频次(1-5) × 痛点(1-5) × 依赖关系
③ 输出排序建议 + 理由
```

## 公用规则

| 规则 | 说明 |
|------|------|
| 编码铁律 | 含中文用 Node.js HTTPS，COS 用 cos-upload.cjs |
| 失败不阻塞 | 非关键步骤失败→跳过→报告，不中断整个流程 |
| 只做不猜 | 不确定时标注"需确认"，不给出模糊结论 |
| 通知简洁 | 完成后一句话告知结果，不输出内部操作日志 |
