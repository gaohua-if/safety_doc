# AI 平台最终安全文档包实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 基于三份已确认的安全设计，生成一份最终总体方案、两份可实施需求规格和两个可交互低保真原型，并建立需求、页面状态和验收用例之间的追踪关系。

**Architecture:** 文档包采用“总体治理与架构—子系统需求—交互原型”三层结构。AI 模型网关与企业知识库是本期实施域，用户行为安全只进入总体治理设计；统一身份与审计是共享依赖，但不另建第四个产品模块。

**Tech Stack:** Markdown、Mermaid、单文件 HTML/CSS/JavaScript、`rg`、POSIX shell、Python 标准库 HTML 解析器（仅用于只读校验）。

## Global Constraints

- 不修改三份已确认的来源设计；新文件只能汇总、细化和建立追踪关系。
- 网关一期可信输入仅包括人员身份和 Prompt，不把项目、仓库、文件或工具来源当作可信授权属性。
- 知识库授权范围固定为一级业务体系、部门、组、个人四层，组织授权只向下继承，个人显式拒绝优先。
- Code Agent 必须代表发起人访问知识库，不拥有独立知识库权限。
- 用户行为安全不生成本期实现需求、接口或原型，不作为网关和知识库上线依赖。
- 网关只作 `ALLOW/BLOCK` 决策，不自动改写、脱敏或回退到私有模型。
- 普通审计不保存完整敏感原文；原文只进入受控证据库并以引用关联。
- P0/P1 需求必须映射验收用例；用户可感知的行为必须映射原型页面或结果状态。
- 当前工作目录不是 Git 仓库，不执行提交命令；每个任务以文件存在、结构检查和追踪检查作为完成门槛。

---

## 文件结构

| 文件 | 操作 | 单一职责 |
| --- | --- | --- |
| `docs/final/芯片设计公司AI平台最终安全设计方案.md` | 新建 | 面向管理和跨部门评审，说明统一架构、治理红线、实施边界与总体验收门槛 |
| `docs/requirements/2026-07-16-ai-gateway-security-requirements.md` | 新建 | 定义网关一期角色、用户故事、功能/安全需求、接口、状态、事件和验收用例 |
| `docs/requirements/2026-07-16-knowledge-base-security-requirements.md` | 新建 | 定义知识库两模块、四层授权、内容维护、接口、状态、事件和验收用例 |
| `docs/prototypes/ai-gateway-security-prototype.html` | 新建 | 验证网关五个页面的信息架构、关键交互、权限边界和异常结果 |
| `docs/prototypes/knowledge-base-access-prototype.html` | 修改 | 保留现有四页交互，补齐需求编号、四层路径、显式拒绝和 Agent 代表检索状态 |

## 追踪接口

- 总体设计输出治理编号 `UB-GR-001` 起，以及到两份需求规格的章节级引用。
- 网关需求输出 `GW-FR-*`、`GW-SR-*`、`GW-AT-*`，网关原型消费 `GW-FR-*` 和 `GW-SR-*`。
- 知识库需求输出 `KB-FR-*`、`KB-SR-*`、`KB-AT-*`，知识库原型消费 `KB-FR-*` 和 `KB-SR-*`。
- 每份需求末尾提供“需求 → 原型页面/状态 → 验收用例”矩阵；跨文档检查只以该矩阵为权威映射。

---

### Task 1: 建立来源约束与编号清单

**Files:**
- Read: `docs/designs/2026-07-16-ai-gateway-security-design.md`
- Read: `docs/designs/2026-07-16-knowledge-base-access-design.md`
- Read: `docs/governance/芯片研发数据异常访问监测与响应建设方案.md`
- Read: `docs/plans/2026-07-16-revise-data-access-monitoring-plan.md`
- Read: `docs/designs/2026-07-16-final-ai-security-document-package-design.md`

**Interfaces:**
- Consumes: 已确认的架构、角色、状态、失败策略和非目标。
- Produces: 后续四个编写任务共同使用的约束清单和编号分配，不产生额外交付文件。

- [ ] **Step 1: 提取来源文档标题与强制措辞**

  Run:

  ```bash
  rg -n '^#{1,4} |必须|不得|仅|不作为|失败|阻断|拒绝|审计' \
    docs/designs/2026-07-16-ai-gateway-security-design.md \
    docs/designs/2026-07-16-knowledge-base-access-design.md \
    docs/governance/芯片研发数据异常访问监测与响应建设方案.md
  ```

  Expected: 输出覆盖网关强制控制、知识库四层授权、用户行为治理与非实施边界。

- [ ] **Step 2: 锁定编号段**

  使用以下编号段，避免编写过程中重排：

  - 网关用户故事 `GW-US-001`～`GW-US-010`。
  - 网关功能需求 `GW-FR-001`～`GW-FR-020`。
  - 网关安全需求 `GW-SR-001`～`GW-SR-016`。
  - 网关验收用例 `GW-AT-001`～`GW-AT-016`。
  - 知识库用户故事 `KB-US-001`～`KB-US-010`。
  - 知识库功能需求 `KB-FR-001`～`KB-FR-020`。
  - 知识库安全需求 `KB-SR-001`～`KB-SR-016`。
  - 知识库验收用例 `KB-AT-001`～`KB-AT-016`。
  - 用户行为治理要求 `UB-GR-001`～`UB-GR-010`。

- [ ] **Step 3: 检查来源文件完整性**

  Run:

  ```bash
  test -s docs/designs/2026-07-16-ai-gateway-security-design.md && \
  test -s docs/designs/2026-07-16-knowledge-base-access-design.md && \
  test -s docs/governance/芯片研发数据异常访问监测与响应建设方案.md && \
  test -s docs/plans/2026-07-16-revise-data-access-monitoring-plan.md
  ```

  Expected: exit code `0`。

---

### Task 2: 编写最终总体安全设计方案

**Files:**
- Create: `docs/final/芯片设计公司AI平台最终安全设计方案.md`

**Interfaces:**
- Consumes: Task 1 的统一约束，以及两份子系统设计的边界。
- Produces: 管理层决策视图、统一架构、`UB-GR-*` 治理要求、两份需求规格的入口引用。

- [ ] **Step 1: 创建十三章总体方案骨架**

  按设计说明固定顺序写入：执行摘要、范围/非目标、安全原则/信任边界、总体架构/数据流、网关、知识库、用户行为治理、身份/审计/证据、职责分离、实施边界/路线、验收门槛、残余风险、来源/配套文件。

- [ ] **Step 2: 写入统一架构与三条关键流程**

  必须包含 Mermaid 图：

  1. 员工/Code Agent/内部应用到网关和知识库的总体架构。
  2. 外部模型请求的身份、资格、模型、能力、内容、出口、审计顺序。
  3. 知识库发现、申请、负责人审批、授权生效、检索的顺序。

  图中用户行为风险分析使用虚线“后续能力”，不得放入同步请求链路。

- [ ] **Step 3: 写入用户行为治理要求**

  `UB-GR-001`～`UB-GR-010` 分别覆盖数据中心化、终端/访问边界、统一事件、硬策略优先、异常分析、人工复核、受控证据、隐私透明、最小化与留存、分阶段试点。每条明确标注“治理/后续建设”，不得出现本期接口或页面要求。

- [ ] **Step 4: 写入三个月实施路线和总体验收门槛**

  路线以自建数据中心/私有云为核心，面向约 200 名员工、约 40 人同时在线；本期只交付网关与知识库，用户行为平台保留事件兼容性和治理制度。

- [ ] **Step 5: 验证总体方案边界**

  Run:

  ```bash
  test -s docs/final/芯片设计公司AI平台最终安全设计方案.md && \
  rg -n 'UB-GR-001|三个月|200|40|本期不实施|后续能力' docs/final/芯片设计公司AI平台最终安全设计方案.md && \
  ! rg -n '用户行为.*API|UEBA.*本期实现|项目级知识库授权' docs/final/芯片设计公司AI平台最终安全设计方案.md
  ```

  Expected: 文件非空，关键边界均命中，禁止项无输出。

---

### Task 3: 编写 AI 模型网关安全需求规格

**Files:**
- Create: `docs/requirements/2026-07-16-ai-gateway-security-requirements.md`

**Interfaces:**
- Consumes: 网关设计和总体方案统一规则。
- Produces: `GW-US-*`、`GW-FR-*`、`GW-SR-*`、逻辑接口、错误码、审计事件、`GW-AT-*` 与追踪矩阵。

- [ ] **Step 1: 定义角色、对象和范围**

  角色至少包括普通用户、外部模型授权管理员、模型/服务管理员、安全运营员、审计员、平台管理员。对象至少包括 `ModelCatalogEntry`、`ModelServiceInstance`、`ExternalModelUserGroup`、`ModelAccessGrant`、`GatewayPolicyVersion`、`GatewayDecision`、`EvidenceRef`、`RiskSignal`。

- [ ] **Step 2: 写入十个用户故事和三十六条需求**

  使用 Task 1 固定编号。每条需求包含：优先级、前置条件、输入、规则、结果、失败行为、审计要求；P0 必须覆盖统一入口、身份验证、模型授权、外部资格、服务准入、禁用联网能力、确定性阻断、关键依赖失败关闭、策略版本和结构化审计。

- [ ] **Step 3: 定义逻辑接口**

  至少定义：

  ```text
  POST /gateway/v1/chat/completions
  GET  /gateway/v1/models
  POST /gateway/admin/v1/model-catalog
  POST /gateway/admin/v1/service-instances
  PUT  /gateway/admin/v1/external-user-groups/{groupId}/members
  POST /gateway/admin/v1/policies/publish
  GET  /gateway/ops/v1/decisions
  GET  /gateway/ops/v1/health
  ```

  为每个接口给出调用方、鉴权、请求字段、返回字段、规则、错误码和审计事件；请求不得接收可信项目/仓库/文件分类字段。

- [ ] **Step 4: 定义状态、错误码和事件**

  错误码至少覆盖身份缺失、模型未授权、外部用户不合格、服务未准入、能力禁止、确定性内容命中、关键安全依赖不可用、速率限制。事件至少覆盖请求决定、管理员变更、策略发布/回滚、服务健康变化和证据访问。

- [ ] **Step 5: 写入十六个量化验收用例和追踪矩阵**

  每个 `GW-AT-*` 包含场景、输入、操作、预期决策、用户提示、审计字段。追踪矩阵列固定为“需求编号、优先级、原型页面/状态、验收用例”。

- [ ] **Step 6: 验证编号与禁止项**

  Run:

  ```bash
  test -s docs/requirements/2026-07-16-ai-gateway-security-requirements.md && \
  rg -n 'GW-FR-001|GW-FR-020|GW-SR-001|GW-SR-016|GW-AT-001|GW-AT-016' docs/requirements/2026-07-16-ai-gateway-security-requirements.md && \
  rg -n '不得自动改写、自动脱敏后放行或自动回退|不得把项目、仓库、文件或工具来源作为可信授权属性|不得建立跨用户关系图' docs/requirements/2026-07-16-ai-gateway-security-requirements.md
  ```

  Expected: 编号首尾和三类明确禁止规则均存在。

---

### Task 4: 编写企业知识库安全需求规格

**Files:**
- Create: `docs/requirements/2026-07-16-knowledge-base-security-requirements.md`

**Interfaces:**
- Consumes: 知识库设计和总体方案统一规则。
- Produces: `KB-US-*`、`KB-FR-*`、`KB-SR-*`、逻辑接口、错误码、审计事件、`KB-AT-*` 与追踪矩阵。

- [ ] **Step 1: 定义两模块、角色和数据对象**

  模块固定为 M1 知识访问与授权模块、M2 知识库服务。角色至少包括普通用户、知识库负责人、数据管理员、组织管理员、审计员、Code Agent。对象至少包括 `KnowledgeBase`、`OrgPath`、`KnowledgeGrant`、`ExplicitDeny`、`AccessRequest`、`DataAdminAssignment`、`ContentVersion`、`Publication`、`RetrievalDecision`。

- [ ] **Step 2: 写入十个用户故事和三十六条需求**

  使用 Task 1 固定编号。P0 必须覆盖分级可见、隐藏库防枚举、四层组织继承、个人显式拒绝优先、负责人审批、只有数据管理员可更新、原子发布、Agent 绑定发起人、在线授权校验和结构化审计。

- [ ] **Step 3: 定义逻辑接口**

  至少定义：

  ```text
  GET  /knowledge/v1/catalog
  POST /knowledge/v1/search
  POST /knowledge/v1/access-requests
  GET  /knowledge/owner/v1/access-requests
  POST /knowledge/owner/v1/access-requests/{requestId}/decision
  PUT  /knowledge/owner/v1/knowledge-bases/{kbId}/grants
  PUT  /knowledge/owner/v1/knowledge-bases/{kbId}/explicit-denies
  PUT  /knowledge/owner/v1/knowledge-bases/{kbId}/data-admins
  POST /knowledge/admin/v1/knowledge-bases/{kbId}/versions
  POST /knowledge/admin/v1/knowledge-bases/{kbId}/publications
  ```

  为检索接口明确 `onBehalfOfUserId` 由可信 Agent 身份交换生成，客户端不能自行声明任意被代表用户。

- [ ] **Step 4: 定义授权判定顺序和状态机**

  顺序固定为：身份有效 → 资源是否可发现 → 个人显式拒绝 → 个人授权 → 最具体组织授权 → 默认拒绝。访问申请状态固定为 `PENDING/APPROVED/REJECTED/CANCELLED/EXPIRED`；内容版本固定为 `DRAFT/VALIDATING/PUBLISHED/FAILED/RETIRED`。

- [ ] **Step 5: 写入十六个量化验收用例和追踪矩阵**

  验收必须覆盖体系/部门/组继承、兄弟组织隔离、个人拒绝覆盖、隐藏库不可枚举、过期授权、负责人审批、非数据管理员发布被拒、失败发布不污染在线索引、Agent 与人工结果一致。

- [ ] **Step 6: 验证编号与禁止项**

  Run:

  ```bash
  test -s docs/requirements/2026-07-16-knowledge-base-security-requirements.md && \
  rg -n 'KB-FR-001|KB-FR-020|KB-SR-001|KB-SR-016|KB-AT-001|KB-AT-016' docs/requirements/2026-07-16-knowledge-base-security-requirements.md && \
  rg -n '不使用项目或仓库作为授权目标|不得为 Agent 创建独立授权|负责人不默认拥有内容发布权' docs/requirements/2026-07-16-knowledge-base-security-requirements.md
  ```

  Expected: 编号首尾和三类明确禁止规则均存在。

---

### Task 5: 制作 AI 模型网关低保真原型

**Files:**
- Create: `docs/prototypes/ai-gateway-security-prototype.html`

**Interfaces:**
- Consumes: Task 3 的页面映射、角色、需求编号、状态和错误码。
- Produces: 五页单文件交互原型，页面元素带 `data-requirement` 追踪属性。

- [ ] **Step 1: 建立统一壳层和角色切换**

  页面使用左侧五项导航、顶部当前角色/环境/策略版本、主内容区和右侧需求说明抽屉。角色切换至少提供普通用户、模型管理员、安全运营员、审计员；无权页面显示权限说明，不隐藏失败原因。

- [ ] **Step 2: 实现模型访问入口与阻断结果**

  提供私有/外部模型选择、Prompt 输入、发送按钮和三种模拟结果：允许、模型未授权、确定性内容阻断。外部模型被选择时显示“受控外部服务”提示；不得提供联网、URL 抓取或 Web 搜索开关。

- [ ] **Step 3: 实现三个管理/运营页面**

  模型目录页可查看模型、服务实例、区域、状态和准入版本；外部用户组页可添加/移除成员并展示生效时间；阻断记录页可按用户、模型、原因和时间筛选，风险工作队列只能聚合单用户事件。

- [ ] **Step 4: 实现策略与健康页面**

  展示当前/候选策略版本、发布与回滚确认、关键依赖健康状态。模拟关键检测依赖故障时，外部模型请求状态必须显示 `BLOCK`，同时保留健康事件。

- [ ] **Step 5: 增加需求编号和交互自检**

  每页标题、主要按钮、关键状态至少有一个 `data-requirement="GW-..."`。JavaScript 应支持页面切换、角色切换、三种请求结果、筛选、确认弹窗和健康状态模拟。

- [ ] **Step 6: 验证 HTML 结构和禁止能力**

  Run:

  ```bash
  python3 - <<'PY'
  from html.parser import HTMLParser
  from pathlib import Path
  p = Path('docs/prototypes/ai-gateway-security-prototype.html')
  class Parser(HTMLParser): pass
  Parser().feed(p.read_text(encoding='utf-8'))
  assert p.read_text(encoding='utf-8').count('data-page=') >= 5
  assert 'GW-FR-' in p.read_text(encoding='utf-8')
  print('gateway prototype: PASS')
  PY
  ! rg -n 'id="(web-search-toggle|url-fetch-input|proxy-settings|cross-user-graph)"' docs/prototypes/ai-gateway-security-prototype.html
  ```

  Expected: 输出 `gateway prototype: PASS`，禁止能力无输出。

---

### Task 6: 收敛企业知识库低保真原型

**Files:**
- Modify: `docs/prototypes/knowledge-base-access-prototype.html`

**Interfaces:**
- Consumes: Task 4 的页面映射、四层路径、需求编号、状态和错误码。
- Produces: 四页交互原型，保留现有功能并补齐追踪和边界状态。

- [ ] **Step 1: 盘点现有页面和事件绑定**

  Run:

  ```bash
  rg -n 'data-page|addEventListener|onclick|知识库|申请|授权|数据管理员|发布' docs/prototypes/knowledge-base-access-prototype.html
  ```

  Expected: 能识别门户、访问申请、负责人授权、数据管理员控制台四类页面和已有交互。

- [ ] **Step 2: 增加四层组织与分级可见状态**

  门户列表展示“可访问、可见但需申请、不可见”三种结果；不可见资源不得出现在普通用户列表或搜索提示。负责人授权页展示体系/部门/组/个人路径，并明确组织授权向下继承但不跨兄弟节点。

- [ ] **Step 3: 增加显式拒绝和 Agent 代表检索状态**

  负责人页增加个人显式拒绝操作和“拒绝优先”说明；门户增加 Code Agent 代表当前登录人检索的演示，结果权限与人工检索一致，不提供独立 Agent 授权入口。

- [ ] **Step 4: 增加内容维护边界和原子发布结果**

  数据管理员控制台展示草稿、校验、发布、失败/回滚状态；负责人角色进入控制台时应显示无发布权限。失败发布必须保留上一在线版本。

- [ ] **Step 5: 增加需求编号并验证 HTML**

  Run:

  ```bash
  python3 - <<'PY'
  from html.parser import HTMLParser
  from pathlib import Path
  p = Path('docs/prototypes/knowledge-base-access-prototype.html')
  text = p.read_text(encoding='utf-8')
  class Parser(HTMLParser): pass
  Parser().feed(text)
  assert text.count('data-page=') >= 4
  assert 'KB-FR-' in text
  assert all(x in text for x in ['体系', '部门', '组', '个人', '显式拒绝', 'Code Agent'])
  print('knowledge prototype: PASS')
  PY
  ! rg -n 'id="(project-grant|repository-grant|agent-independent-grant)"' docs/prototypes/knowledge-base-access-prototype.html
  ```

  Expected: 输出 `knowledge prototype: PASS`，禁止授权模型无输出。

---

### Task 7: 执行跨文档追踪和一致性验收

**Files:**
- Verify: `docs/final/芯片设计公司AI平台最终安全设计方案.md`
- Verify: `docs/requirements/2026-07-16-ai-gateway-security-requirements.md`
- Verify: `docs/requirements/2026-07-16-knowledge-base-security-requirements.md`
- Verify: `docs/prototypes/ai-gateway-security-prototype.html`
- Verify: `docs/prototypes/knowledge-base-access-prototype.html`

**Interfaces:**
- Consumes: Tasks 2～6 的全部交付物。
- Produces: 可交付的五文件文档包和检查结果。

- [ ] **Step 1: 检查占位符、Markdown 围栏和文件存在性**

  Run:

  ```bash
  test -s docs/final/芯片设计公司AI平台最终安全设计方案.md && \
  test -s docs/requirements/2026-07-16-ai-gateway-security-requirements.md && \
  test -s docs/requirements/2026-07-16-knowledge-base-security-requirements.md && \
  test -s docs/prototypes/ai-gateway-security-prototype.html && \
  test -s docs/prototypes/knowledge-base-access-prototype.html && \
  ! rg -n 'TODO|TBD|待定|占位文本|后续补充' \
    docs/final/芯片设计公司AI平台最终安全设计方案.md docs/requirements docs/prototypes
  ```

  Expected: exit code `0`，无占位符输出。

- [ ] **Step 2: 检查需求编号唯一性和原型引用有效性**

  Run:

  ```bash
  python3 - <<'PY'
  import re
  from pathlib import Path
  pairs = [
      ('GW', Path('docs/requirements/2026-07-16-ai-gateway-security-requirements.md'), Path('docs/prototypes/ai-gateway-security-prototype.html')),
      ('KB', Path('docs/requirements/2026-07-16-knowledge-base-security-requirements.md'), Path('docs/prototypes/knowledge-base-access-prototype.html')),
  ]
  for prefix, req_path, proto_path in pairs:
      req = req_path.read_text(encoding='utf-8')
      proto = proto_path.read_text(encoding='utf-8')
      defined = set(re.findall(rf'{prefix}-(?:FR|SR)-\d{{3}}', req))
      used = set(re.findall(rf'{prefix}-(?:FR|SR)-\d{{3}}', proto))
      missing = sorted(used - defined)
      assert not missing, (prefix, missing)
      assert used, f'{prefix}: prototype has no requirement references'
      print(prefix, 'prototype refs:', len(used), 'PASS')
  PY
  ```

  Expected: `GW` 和 `KB` 均输出 `PASS`。

- [ ] **Step 3: 检查 P0/P1 到验收用例的映射**

  逐行审阅两份需求的追踪矩阵：每个 P0/P1 行的“验收用例”不能为空；每个用户可感知需求的“原型页面/状态”不能为空。发现空项直接补齐需求或原型，不以解释替代映射。

- [ ] **Step 4: 检查跨文档红线一致性**

  核对以下断言在总体方案、需求和原型中一致：

  1. 外部模型必须受控访问且禁止联网能力。
  2. 网关关键安全依赖故障时阻断，不自动改写或回退。
  3. 知识库固定四层授权，个人显式拒绝优先。
  4. 只有数据管理员更新/发布，负责人不默认拥有发布权。
  5. Agent 继承发起人知识权限。
  6. 用户行为安全只作为治理与后续能力。

- [ ] **Step 5: 完成交付清单**

  记录五个文件的绝对路径、每份需求数量、原型页面数量、检查命令结果和任何明确保留的残余风险。当前目录无 Git，不生成提交哈希。
