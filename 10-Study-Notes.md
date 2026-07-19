# Claude Blog 学习笔记 — 从个人开发者到 AI 系统架构师

> 基于 claude.com/blog 2026 年 118 篇文章的系统学习  
> 学习时间：2026-07-19  
> 学习路径：6 个 Phase，覆盖 Claude Code → Agent 架构 → 企业落地 → 前沿案例

---

## 一、Claude Code 导航系统：四种方向盘

Claude Code 有四种引导 AI 的方式，每种解决不同问题：

### 1. CLAUDE.md — 项目入职手册

放在项目根目录的 Markdown 文件，每次会话自动加载。

**写什么：** 只有"你的项目才知道"的事
- 技术栈和工具链（"用 bun 而不是 npm"）
- 代码规范（"组件用 Composition API + `<script setup>`"）
- 项目结构（"src/components/ 放组件，sessions/ 放笔记"）

**不写什么：** 通用知识
- ~~"这是一个 Vue 项目"~~（AI 知道什么是 Vue）
- ~~"写测试要覆盖边界情况"~~（这是通用最佳实践）

**黄金法则：** 越重要的信息放越前面，用短句和列表，不要长段落。

### 2. Skills — 专业培训证书

让 Claude Code 掌握特定领域技能，跨项目复用。

**该用的场景：**
- 重复出现的任务类型（每周做 code review）
- 有明确流程步骤的任务（生成路由 → 创建组件 → 写样式 → 写测试）
- 希望跨项目复用的专业能力

**不该用的场景：**
- 只出现一次的临时任务
- 太简单的直接告诉 AI 就行
- 需要实时数据的用 MCP 更合适

### 3. Hooks — 自动化触发器

事件驱动的命令执行，类似 Git pre-commit hook。

| Hook 事件 | 典型用途 |
|-----------|---------|
| pre-commit | lint / test / 格式检查 |
| session-start | 拉最新代码、检查环境 |
| post-skill | 清理临时文件、更新文档 |

### 4. Subagents — 并行分工

派独立的 AI 子代理并行工作，每个有独立上下文窗口。

| 隔离模式 | 适用场景 |
|----------|---------|
| 默认（共享） | 快速查询、小任务 |
| worktree | 需要修改文件的并行任务 |
| remote | 超长时间云端任务 |

### 决策树

```
想让 AI 每次启动都了解项目？ → CLAUDE.md
想在某操作后自动跑命令？ → Hooks
想让 AI 按固定流程做复杂事？ → Skills
任务太大需要并行分工？ → Subagents
```

---

## 二、Workflows：给 AI 一个可执行的剧本

### 核心原语

| 原语 | 作用 | 类比 |
|------|------|------|
| `agent()` | 派一个子任务 | 派一个人去查 |
| `pipeline()` | 串行处理一组项目 | 流水线：A做完给B |
| `parallel()` | 同时处理一组项目 | 分头行动 |
| `phase()` | 标记阶段切换 | 换阶段了 |

### pipeline vs parallel — 最关键的区别

**pipeline（默认推荐）：** 每个项目独立走完所有阶段，快的不等慢的。

```
维度A: [agent]────[summarize]
维度B:       [agent]────[summarize]
维度C:             [agent]────[summarize]
```

**parallel（有屏障）：** 等所有人都完成当前阶段，才能进入下一阶段。

```
维度A: [agent] ──┐
维度B: [agent] ──┼→ 屏障等待 → 全部完成后继续
维度C: [agent] ──┘
```

**选择规则：** 如果你不需要"所有人的结果拼在一起才能做下一步"，就用 pipeline。只有以下情况才用 parallel：
- 去重（需要看到全部结果才知道哪些重复）
- 提前退出（"0个bug找到 → 跳过验证"）
- 跨项目比较（"这个和那个冲突吗？"）

### 关键设计模式

**Loop-until-dry（循环直到空）** — 适用于不知道有多少结果：
```javascript
const findings = []
let dry = 0
while (dry < 2) {
  const result = await agent("Find more issues", { schema: FINDINGS })
  if (!result.items.length) { dry++; continue }
  dry = 0
  findings.push(...result.items)
}
```

**Adversarial Verify（对抗性验证）** — 找到问题后派多个 agent 尝试反驳：
```javascript
const votes = await parallel([
  () => agent(`Try to refute: ${finding}`),
  () => agent(`Try to refute: ${finding}`),
  () => agent(`Try to refute: ${finding}`),
])
const survives = votes.filter(v => !v.refuted).length >= 2
```

**Hybrid 混合模式** — 先 parallel 收集，再 pipeline 逐个验证：
```javascript
// Phase 1: 并行收集所有维度的发现
const all = await parallel(dimensions.map(d => () => agent(d.prompt)))
// Phase 2: 去重（需要全部结果）
const deduped = removeDuplicates(all.flatMap(r => r.findings))
// Phase 3: 逐个验证（不需要等彼此）
const verified = await pipeline(deduped, f => agent(`Verify: ${f}`))
```

### Routines vs Workflows

| | Routines | Workflows |
|--|----------|-----------|
| 复杂度 | 简单 | 复杂 |
| 触发方式 | 用户输入关键词 | 显式调用 JS 脚本 |
| 适用场景 | 常用固定流程 | 复杂多阶段编排 |

---

## 三、性能优化：Context、Caching 与大代码库策略

### Prompt Caching

避免重复读同样的内容，节省 60-80% token 消耗。

**提升命中率的技巧：**
1. 把不变的信息放前面（CLAUDE.md → 当前任务）
2. 保持前缀稳定（变化内容放后面）
3. 利用 session 复用（同一个 session 里之前读过的文件命中缓存）

**缓存命中对比：**
```
无缓存: 100K tokens × $15/M = $1.50
有缓存: 30K tokens × $15/M + 70K cached × $1.50/M = $0.465
节省: ~69%
```

### 大代码库策略：从外到内，逐步深入

```
第 1 层：项目结构（package.json, README, CLAUDE.md）
  ↓ 了解技术栈和入口
第 2 层：关键文件（路由、入口、配置文件）
  ↓ 了解架构
第 3 层：目标模块（你要改的那部分）
  ↓ 深入细节
第 4 层：依赖关系（import/export 链）
  ↓ 确认影响范围
```

**低效做法：** "帮我理解这个项目的所有代码"
**高效做法：** "先看 package.json 和 README，告诉我技术栈。然后看入口和路由配置，最后聚焦目标模块。"

### 模型选择与 Effort Level

```
快速查询/小改动 → Haiku / Low
日常编码 → Sonnet / Medium
复杂重构/架构设计 → Opus / High+
探索未知领域 → Fable / Max
```

---

## 四、Agent 架构设计

### Harness 三种模式

| 模式 | 适用场景 |
|------|---------|
| Single-agent | 简单任务、单文件修改 |
| Multi-agent parallel | 多维度审查、并行搜索 |
| Human-in-the-loop | 高风险操作、架构评审 |

### Multi-agent Coordination 五种模式

| 模式 | 特点 | 适用场景 |
|------|------|---------|
| Pipeline | 顺序执行，每步依赖上一步 | 代码审查流水线 |
| Fan-out/Fan-in | 并行处理，最后汇总去重 | 全面代码审计 |
| Supervisor | 动态路由到专家 | 问题分类器 |
| Debate | 多角度辩论，仲裁者决策 | 架构方案评审 |
| Swarm | 高度灵活，agent 间自由通信 | 大规模代码迁移 |

### Managed Agents vs Subagents

| | Subagent | Managed Agent |
|--|----------|---------------|
| 生命周期 | 一次性 | 长期存在 |
| 记忆 | 无（每次从零开始） | 有内置记忆 |
| 调度 | 手动触发 | 定时/事件触发 |
| 沙箱 | 可选 | 内置沙箱 |
| 类比 | 临时工 | 正式员工 |

**Managed Agents 四大能力：**
1. Built-in Memory — 跨会话保持上下文
2. Scheduled Runs — cron 表达式定期执行
3. Self-hosted Sandboxes — 运行在自有基础设施
4. MCP Tunnels — 通过 MCP 协议访问内部系统

### Human-Agent 分工矩阵

| 能力 | 人类擅长 | AI 擅长 |
|------|---------|---------|
| 创造性思维 | ✅ | ❌ |
| 大量阅读 | ❌ | ✅ |
| 价值判断 | ✅ | ❌ |
| 重复劳动 | ❌ | ✅ |
| 上下文切换 | ❌ | ✅ |
| 精确执行 | ⚠️ | ✅ |

### Zero Trust for AI

安全原则：没有东西默认可信，包括 AI 自己。
- **Least Privilege** — 最小权限，每个 agent 有明确边界
- **Audit Trail** — 每个操作可追溯、可回滚
- **Human Approval Gate** — 高风险操作必须人工批准

---

## 五、企业部署路径

### 云平台选择

| 平台 | 产品 | 特点 |
|------|------|------|
| AWS | Claude on Bedrock | 与 AWS 生态深度集成 |
| GCP | Claude on Vertex AI | GCP 原生集成 |
| Azure | Claude in Foundry | 微软栈企业首选 |

**选择逻辑：** 你的基础设施在哪，就选哪个平台。

### Cowork 企业部署三阶段

```
Pilot（试点）→ Scale（扩展）→ Transform（转型）
3-5人试用    部门级部署    全公司范围
验证价值     建立规范     AI融入日常工作流
收集反馈     培训员工     重新设计业务流程
```

### 安全合规体系

- **Claude Security** — Prompt 注入防护、数据防泄露、内容过滤
- **WIF** — 临时 Token 替代长期密钥，降低泄露风险
- **Compliance API** — 完整审计追踪，满足 SOC2/ISO27001
- **安全新思维** — Zero risk 不现实，管理到可接受水平

---

## 六、前沿案例：五个公司的架构决策

| 公司 | 领域 | 核心挑战 | 架构决策 |
|------|------|---------|---------|
| Cursor | AI IDE | 怎么判断新模型真的更强？ | 用最难 1% 的问题做压力测试 |
| Base44 | AI 开发平台 | 敢不敢把核心工程交给 AI？ | 分层信任 + 快速回滚 |
| Hebbia | AI for Finance | 金融尽调不能漏细节 | 多轮交叉验证 |
| Cognition | AI Agent | 让 AI 整夜自主工作不出错 | 看门人模式 + 自动恢复 |
| Thomson Reuters | 专业出版 | 高 stakes 内容不能出错 | 人类专家在环 + 事实核查 |

### 共同模式

五个案例用了相同的架构模式：
```
输入层：理解用户意图
  ↓
执行层：AI 做具体工作
  ↓
验证层：自动检查 + 人工审核
  ↓
输出层：交付结果 + 反馈闭环
```

### 核心教训

> 最高效的 AI 系统不是"AI 做一切"，而是"AI 做它能做的，人在关键环节把关"。

---

## 七、Loop Engineering & Browser Use

### Loop — 让 AI 自主决定循环次数

传统模式：你告诉 AI "做 N 次"
Loop 模式：AI 自己判断"还要不要继续"

| | Loop | Workflow |
|--|------|----------|
| 控制方式 | AI 自主决定何时停 | 你预设好阶段 |
| 灵活性 | 高 | 低 |
| 可控性 | 低 | 高 |
| 适用 | 探索性任务 | 确定性任务 |

### Computer & Browser Use

Claude 可以操作电脑和浏览器——点击、输入、截图、导航。

**最佳实践：**
1. 给清晰的视觉目标（"打开浏览器搜索'北京天气'"，不是"去查一下天气"）
2. 分步执行（不要一步到位）
3. 用截图做验证（关键步骤后截图确认）
4. 只在本地开发环境使用，不要在敏感网站使用

---

## 八、大规模代码迁移经验

Anthropic 自己的实战教训：

1. **CLAUDE.md 很重要** — 告诉 AI 迁移规则，比每次重新说高效得多
2. **渐进式迁移** — 先改不影响核心功能的模块，验证通过后逐步推进
3. **Subagent 隔离** — 每个模块用 worktree 隔离，避免冲突
4. **测试先行** — 迁移前先确保有覆盖，否则改了不知道哪里坏了
5. **Git 工作流** — 每个子任务独立分支，改完提交测试通过后再合并

---

## 九、模型选择的最终建议

> 没有完美的模型，只有适合不同场景的模型。
> 选模型不是选"最强的"，而是选"最合适的"。

| 任务类型 | 推荐模型 | 推荐 Effort |
|----------|---------|-------------|
| 修 typo / 简单查询 | Haiku | Low |
| 日常编码 / 代码审查 | Sonnet | Medium |
| 写新组件 / 中等重构 | Sonnet | High |
| 复杂架构设计 / 安全审计 | Opus | XHigh |
| 探索未知领域 / 最高质量 | Fable | Max |

---

*笔记整理自 claude.com/blog 2026 年发布的 118 篇文章，按 LEARNING-ROADMAP.md 的 6 阶段路线系统学习。*
