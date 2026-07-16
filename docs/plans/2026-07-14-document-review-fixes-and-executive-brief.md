# Document Review Fixes and Executive Brief Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 修复主方案全部 11 项审查发现，并生成一份 2–3 页的领导书面汇报稿。

**Architecture:** 主方案继续作为唯一实施与验收依据，修订只纠正约束落实、术语和追踪关系。汇报简版独立成文，只提炼管理层决策信息，并引用主方案承载技术细节。

**Tech Stack:** Markdown、Mermaid、本地领域术语表、26 项 ADR。

## Global Constraints

- 不改变 L3 禁止外发、混合模型、统一控制面和分布式执行等既有决策。
- 主方案段落不超过 240 个字符。
- 简版控制在 2–3 页、约 2,000 个中文字符。
- 简版关键数字必须为：90 天、200 人、40 人在线、80 人压测、8–10 人团队。
- 当前目录不是 Git 仓库，不执行 commit 步骤。

---

### Task 1: 修复高风险规格冲突

**Files:**
- Modify: `芯片设计公司AI Coding与知识库平台安全建设方案.md`

**Interfaces:**
- Consumes: `docs/adr/0015-risk-based-failure-closure.md`、`docs/adr/0020-no-automatic-production-data-training.md`
- Produces: 无身份绕过且无生产反馈自动回流的规范正文

- [ ] **Step 1: 分离身份失败与上下文缺失**

将有效等级章节改为：身份或权限无法验证时直接拒绝请求；身份有效但项目、标签或分类上下文缺失时，按较高等级处理并禁止外部调用。

- [ ] **Step 2: 修正生产反馈验收用例**

将“生产反馈尝试进入训练集”预期结果改为阻断或待授权；只有审批通过后，系统才复制最小必要样本到候选数据区。

- [ ] **Step 3: 验证冲突消失**

Run: `rg -n '身份|权限无法验证|候选数据区|生产反馈' 芯片设计公司AICoding与知识库平台安全建设方案.md`

Expected: 身份失败只有拒绝语义；生产反馈没有自动进入候选区的语义。

### Task 2: 补齐规范并建立唯一追踪关系

**Files:**
- Modify: `芯片设计公司AI Coding与知识库平台安全建设方案.md`

**Interfaces:**
- Consumes: `CONTEXT.md`、`docs/adr/0012-ai-may-assist-chip-design-not-sign-off.md`、`docs/adr/0019-two-stage-knowledge-deletion.md`、`docs/adr/0025-limit-phase-one-system-integrations.md`
- Produces: 完整场景策略对象、分支保护、物理清理验收和控制追踪矩阵

- [ ] **Step 1: 补齐 L2 场景准入对象**

字段必须包含：场景 ID、责任人、用户、项目、用途、数据类型、转换规则、模型服务实例、处理区域、留存、输出限制、额度、有效期、审计要求、复核周期和撤销条件。

- [ ] **Step 2: 补齐 AI 辅助变更写入边界**

明确产物只能写入隔离工作区或功能分支，禁止直写受保护分支；增加直接写受保护分支的阻断测试。

- [ ] **Step 3: 闭环生命周期验收**

将 L2/L3 24 小时、L0/L1 72 小时物理清理加入上线门槛和测试场景。删除证明一期采用可审计记录，90 天后增强自动关联与报表，不再把证明能力整体延后。

- [ ] **Step 4: 恢复两层集成范围**

一期“深度接入”只包含 IAM、项目成员源、Git、主知识平台、审批和 SIEM；终端、网络、KMS/PAM 和制品镜像定义为“安全联动”。

- [ ] **Step 5: 统一术语与依赖顺序**

执行摘要首次出现时简述 L2/L3 和 E1/E2。全文统一使用“AI 辅助变更准入”和“受控模型出口”。L3 红线只在强制红线章节规范定义，其他位置引用该条。

- [ ] **Step 6: 新增两个统一字段表**

新增“请求决策上下文/审计事件字段表”和“控制—指标—用例—责任人追踪矩阵”，覆盖身份、外发、知识权限、Agent、生命周期、审计和并发容量。

- [ ] **Step 7: 验证术语和关键数字**

Run: `rg -n '统一模型出口|AI 代码准入|24 小时|72 小时|受保护分支|控制—指标' 芯片设计公司AICoding与知识库平台安全建设方案.md`

Expected: 旧术语无匹配；物理清理、分支保护和追踪矩阵均有明确正文。

### Task 3: 创建领导书面汇报简版

**Files:**
- Create: `docs/final/芯片设计公司AI安全建设方案-汇报简版.md`

**Interfaces:**
- Consumes: 修订后的主方案
- Produces: 可独立阅读的 2–3 页决策型汇报稿

- [ ] **Step 1: 编写建设背景与目标**

说明 AI Coding 是高权限研发入口、外部模型是数据处理边界、知识库是权限聚合系统；一期目标为 90 天覆盖 200 人。

- [ ] **Step 2: 编写总体方案与红线**

用一张简化架构图表达混合模型、统一控制面、分布式执行和受控模型出口；列出 L3 不外发、Agent 不签核、源权限不扩大三条核心红线。

- [ ] **Step 3: 编写实施、投入与验收**

列出 D0–15、D16–45、D46–75、D76–90 四阶段，8–10 人团队，以及 100% L3 阻断、100% 越权阻断、99.9% 审计完整等关键指标。

- [ ] **Step 4: 编写管理层支持事项**

要求确认跨部门项目机制、核心团队投入、现有平台复用、红线执行和按验收门槛扩围。

- [ ] **Step 5: 检查篇幅和数字**

Run: `wc -m docs/final/芯片设计公司AI安全建设方案-汇报简版.md && rg -n '90 天|200|40|80|8–10' docs/final/芯片设计公司AI安全建设方案-汇报简版.md`

Expected: 正文约 2,000 个中文字符，五项关键数字全部出现且与主方案一致。

### Task 4: 全量验证与复审

**Files:**
- Verify: `芯片设计公司AI Coding与知识库平台安全建设方案.md`
- Verify: `docs/final/芯片设计公司AI安全建设方案-汇报简版.md`

**Interfaces:**
- Consumes: Task 1–3 交付物
- Produces: 无待定项、无规格冲突的最终文档

- [ ] **Step 1: 执行结构检查**

Run: `awk '/^```/{n++} END{print n, n%2}' 芯片设计公司AICoding与知识库平台安全建设方案.md`

Expected: 代码围栏数量为偶数，余数为 0。

- [ ] **Step 2: 执行占位符与段落检查**

Run: `rg -n 'TODO|TBD|待定' *.md || true`

Expected: 主方案和简版没有未解决占位符。

Run: `awk 'length($0)>240 {print NR ":" length($0)}' 芯片设计公司AICoding与知识库平台安全建设方案.md`

Expected: 无输出。

- [ ] **Step 3: 对照审查清单逐项复核**

逐项确认 11 项问题均有对应修订，并核对 26 项 ADR 的数字和边界未发生变化。

- [ ] **Step 4: 再次执行双轴文档审查**

标准轴检查术语、结构和重复；规格轴检查 ADR、SLA、路由、生命周期和一期范围。高风险与中风险发现必须为零。
