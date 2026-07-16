# 企业知识库安全需求规格

> 版本：1.0
> 日期：2026-07-16
> 适用范围：企业知识库访问授权、检索、内容维护与发布
> 设计来源：`docs/designs/2026-07-16-knowledge-base-access-design.md`

## 1. 产品目标、范围与非目标

本产品使普通用户和 Code Agent 只能发现、申请和检索被授权的企业知识库，并使知识库负责人负责访问治理、数据管理员独占内容维护与发布。授权范围固定为“一级业务体系 → 部门 → 组 → 个人”，组织授权只沿当前权威组织路径向下继承，个人显式拒绝优先。

本期包含 M1 知识访问与授权模块、M2 知识库服务，以及四个低保真页面。依赖企业 IAM/HR 提供人员身份和四层组织关系，依赖统一审计接收结构化事件。

本期不使用项目或仓库作为授权目标；不得为 Agent 创建独立授权；不建设内容业务质量审批、训练数据治理、跨系统用户行为分析或最终视觉品牌。

优先级定义：`P0` 为上线安全门槛；`P1` 为一期运营必需；`P2` 为后续增强，不阻断一期上线。

## 2. 模块边界

```mermaid
flowchart LR
    U["普通用户 / Code Agent"] --> P["知识库门户"]
    O["负责人 / 数据管理员"] --> A["管理门户"]
    P --> M1["M1 知识访问与授权模块"]
    P --> M2["M2 知识库服务"]
    A --> M1
    A --> M2
    IAM["IAM / HR 四层组织关系"] --> M1
    M1 -->|"在线访问决定"| M2
    M2 --> S["草稿 / 稳定版本 / 检索索引"]
    M1 -.结构化事件.-> AUD["统一审计"]
    M2 -.结构化事件.-> AUD
```

| 模块 | 负责 | 不负责 |
| --- | --- | --- |
| M1 知识访问与授权模块 | 负责人和数据管理员角色、分级可见、四层授权、个人显式拒绝、申请审批、在线访问决定 | 知识原文、草稿、索引、检索和发布执行 |
| M2 知识库服务 | 目录和最小申请视图、检索、内容版本、解析/索引构建、原子发布 | 批准或扩大授权、维护组织关系、为 Agent 建立权限 |

边界不变量：M2 每次目录和检索均在线调用 M1；客户端声明的“已授权”不可信；组织继承只在 M1 实现；负责人角色不自动包含数据管理员权限。

## 3. 角色与职责分离

| 角色 | 允许操作 | 明确限制 |
| --- | --- | --- |
| 普通用户 | 查看本人可见目录、申请个人 `SEARCH`、检索已授权库 | 不得配置授权、审批或维护内容 |
| 知识库负责人 | 管理本人负责库的可见策略、授权、显式拒绝、申请和数据管理员 | 负责人不默认拥有内容发布权；不得审批非本人负责库 |
| 数据管理员 | 维护本人被分配库的草稿、校验、发布和查看版本状态 | 不因该角色获得访问审批权 |
| 组织管理员 | 维护/纠正 IAM/HR 四层组织关系和组织版本 | 不直接授予知识库访问，不读取知识原文 |
| 审计员 | 查询结构化审计记录和经授权的证据引用 | 不修改授权、内容或业务状态 |
| Code Agent | 代表可信绑定的发起人在其最终有效权限内检索 | 不得申请或持有独立授权，不得用项目/仓库推断权限 |
| 平台管理员 | 创建资源、恢复失效负责人、处理技术故障 | 不替代负责人日常审批，不默认读取原文 |

负责人和数据管理员可以由同一人兼任，但审批动作与维护/发布动作必须分别鉴权、分别审计。

## 4. 核心数据对象

| 对象 | 关键字段与约束 |
| --- | --- |
| `KnowledgeBase` | `kbId/name/ownerPersonId/visibilityPolicy/status/resourceVersion`；必须有有效负责人 |
| `OrgPath` | `systemId/departmentId/groupId/personId/organizationVersion/status/expiresAt`；来自 IAM/HR |
| `KnowledgeGrant` | `grantId/kbId/targetType/targetId/actions/validFrom/expiresAt/grantVersion`；`targetType` 仅四层 |
| `ExplicitDeny` | `denyId/kbId/personId/reason/validFrom/expiresAt/denyVersion`；优先于全部允许 |
| `AccessRequest` | `requestId/kbId/requester/path/action/reason/status/approver/decidedAt` |
| `DataAdminAssignment` | `assignmentId/kbId/personId/status/assignedBy/version` |
| `ContentVersion` | `versionId/kbId/baseVersion/status/changeDigest/createdBy` |
| `Publication` | `publicationId/kbId/contentVersion/indexVersion/status/stableAlias/idempotencyKey` |
| `RetrievalDecision` | `decisionId/outcome/person/session/orgDigest/orgVersion/kbId/matchedGrant/deny/reason/expiresAt/signature` |

任何产生副作用的接口必须接收 `requestId`、`idempotencyKey`、`expectedVersion` 和 `deadline`。超时只能返回可查询的状态引用，不能被解释为操作未发生。

## 5. 用户故事

| 编号 | 优先级 | 用户故事 | 完成条件摘要 |
| --- | --- | --- | --- |
| `KB-US-001` | P0 | 作为普通用户，我只看到本人组织路径可见或本人已授权的知识库目录。 | 分级可见准确；隐藏库不进入目录、建议、统计或最近访问 |
| `KB-US-002` | P0 | 作为普通用户，我能为可见但未授权的库提交个人访问申请。 | 只申请个人 `SEARCH`；负责人审批前不得检索 |
| `KB-US-003` | P0 | 作为持有有效邀请的用户，我能以最小信息申请隐藏库。 | 无效邀请与不存在资源外部结果一致，且限速审计 |
| `KB-US-004` | P0 | 作为负责人，我能批准、收紧期限、拒绝或撤销个人访问。 | 只能管理本人负责库；批准产生个人授权 |
| `KB-US-005` | P0 | 作为负责人，我能向体系、部门或组授予检索权限。 | 展示完整路径与覆盖人数；只向下继承且不跨兄弟节点 |
| `KB-US-006` | P0 | 作为负责人，我能用个人显式拒绝排除上级继承人员。 | 原因和期限必填；拒绝优先于全部允许 |
| `KB-US-007` | P0 | 作为普通用户，我只检索每次在线授权检查通过的知识库。 | 多库逐库判断；未授权库不参与任何检索阶段 |
| `KB-US-008` | P0 | 作为开发人员，我的 Code Agent 仅代表我检索。 | Agent 与人工有效集合一致；组织/授权变化同步生效 |
| `KB-US-009` | P0 | 作为数据管理员，我能维护隔离草稿而不影响在线版本。 | 非数据管理员被拒；使用期望版本防并发覆盖 |
| `KB-US-010` | P0 | 作为数据管理员，我能原子发布内容与索引。 | 成功原子切换；失败继续使用上一稳定版本 |

## 6. 功能需求

下表每条需求均给出前置条件、输入、规则、结果、失败行为和审计要求。

| 编号 | 优先级 | 前置条件与输入 | 规则与结果 | 失败行为 | 审计 |
| --- | --- | --- | --- | --- | --- |
| `KB-FR-001` | P0 | 有效人员身份；目录分页条件 | M2 调用 M1，按当前身份、四层路径和可见策略返回“可访问”或“可见但需申请”的库 | 身份/组织无效则拒绝；隐藏库不得出现在结果、计数或建议 | `KnowledgeCatalogViewed` 记录主体、组织版本、结果数、策略版本 |
| `KB-FR-002` | P0 | 有效身份；库引用或邀请 | 支持 `SYSTEM/DEPARTMENT/GROUP/INDIVIDUAL/HIDDEN` 五级可见；有效邀请仅返回最小申请信息 | 无效邀请、不可见库和不存在库统一返回 `RESOURCE_NOT_DISCOVERABLE` | `KnowledgeVisibilityEvaluated`，不记录邀请明文 |
| `KB-FR-003` | P0 | 可见但无 `SEARCH`；理由、期限 | 创建个人访问申请并路由至当前负责人；同人同库同动作仅一个待办 | 隐藏且无邀请、重复待办或无负责人时安全拒绝 | `AccessRequestSubmitted` 记录提交时四层路径 |
| `KB-FR-004` | P1 | 申请人为本人；申请为 `PENDING` | 申请人可取消；到达期限自动转 `EXPIRED` | 终态申请不可再次决定，返回 `REQUEST_STATE_CONFLICT` | `AccessRequestCancelled/Expired` |
| `KB-FR-005` | P0 | 当前负责人；待审批申请；决定和期限 | 负责人可批准、缩短期限或拒绝；批准只生成个人 `KnowledgeGrant` | 非负责人、自批或状态冲突拒绝，不产生部分授权 | `AccessRequestDecided` 与授权版本 |
| `KB-FR-006` | P0 | 当前负责人；体系/部门/组目标、期限 | 验证目标在权威四层树中，展示覆盖人数并创建向下继承授权 | 目标不存在、跨层或版本冲突则拒绝 | `OrganizationGrantChanged` 记录路径、覆盖人数、版本 |
| `KB-FR-007` | P0 | 当前负责人；个人目标、期限 | 创建或撤销仅本人有效的个人 `SEARCH` 授权 | 非负责人或人员无效则拒绝；撤销后立即失效 | `IndividualGrantChanged` |
| `KB-FR-008` | P0 | 当前负责人；个人、原因、期限 | 创建/撤销个人显式拒绝；有效拒绝优先于个人及组织允许 | 原因缺失、目标非个人或并发冲突则拒绝 | `IndividualDenyChanged` 记录原因摘要和版本 |
| `KB-FR-009` | P1 | 当前负责人；可见级别和目标 | 配置五级可见策略与邀请开关；可见性不等于检索授权 | 非法层级、越权目标或版本冲突不发布策略 | `VisibilityPolicyChanged` |
| `KB-FR-010` | P0 | 有效主体；库集合、查询、请求号 | M2 对每个库在线调用 M1，仅对 `ALLOW` 库召回、重排、生成和引用 | 未授权库完全排除；全部拒绝时返回安全错误 | `KnowledgeSearched` 记录库集合摘要、决定版本、结果数、延迟 |
| `KB-FR-011` | P0 | 可信 Code Agent 会话；发起人绑定、调用号 | 服务端身份交换生成 `onBehalfOfUserId`，按发起人当前权限检索 | 客户端自声明、绑定失效或身份不匹配返回 `AGENT_ACTOR_BINDING_INVALID` | 事件同时记录发起人、渠道和 Agent 调用号 |
| `KB-FR-012` | P0 | 当前负责人；人员、库、期望版本 | 分配/撤销 `DATA_ADMIN`；角色变化提交后立即用于维护鉴权 | 非负责人、无效人员或版本冲突则拒绝 | `DataAdminAssigned/Revoked` |
| `KB-FR-013` | P0 | 有效数据管理员；变更集、基础版本 | 新增、修改、删除仅生成隔离草稿，不影响稳定索引 | 非数据管理员返回 `KNOWLEDGE_UPDATE_FORBIDDEN`；旧版本返回 `VERSION_CONFLICT` | `KnowledgeContentChanged` 记录变更摘要，不记全文 |
| `KB-FR-014` | P1 | 数据管理员；草稿版本 | 执行格式、解析、权限元数据和索引构建校验，状态进入 `VALIDATING` | 校验失败置 `FAILED`，保留诊断且不进入在线索引 | `KnowledgeVersionValidated` |
| `KB-FR-015` | P0 | 校验通过；数据管理员；幂等键 | 发布内容和新索引后原子切换稳定版本及别名 | 任一步失败不切换，用户继续使用上一稳定版本；重复请求返回同一任务 | `KnowledgePublished` 记录新旧版本和结果 |
| `KB-FR-016` | P1 | 负责人或数据管理员；库/任务引用 | 查看草稿、校验、索引、发布状态和版本历史 | 无相应角色只返回无权，不泄露草稿内容 | `KnowledgePublicationViewed` |
| `KB-FR-017` | P1 | 当前负责人；库和人员 | 展示个人最终有效结果、最具体授权来源、拒绝和期限 | 不得查询非本人负责库；不展示无关成员 | `EffectiveAccessViewed` |
| `KB-FR-018` | P1 | 组织版本或角色/策略/授权发生变化 | 主动失效相关缓存和未过期访问决定，下一请求按最新事实计算 | 失效传播异常时关闭受影响访问，不沿用旧允许 | `AccessCacheInvalidated` |
| `KB-FR-019` | P1 | 负责人失效事件 | 库进入治理冻结；平台管理员可指定新负责人后恢复治理 | 冻结时禁止新增/变更授权和可见策略；检索按配置的安全策略处理 | `KnowledgeGovernanceFrozen/Restored` |
| `KB-FR-020` | P1 | 审计员；时间、主体、库、事件类型过滤 | 查询结构化事件与受控证据引用，支持分页导出 | 无审计权限或超范围查询拒绝；普通审计不返回敏感原文 | `AuditQueried/EvidenceAccessed` |

## 7. 安全需求

| 编号 | 优先级 | 前置条件与输入 | 规则与结果 | 失败行为 | 审计 |
| --- | --- | --- | --- | --- | --- |
| `KB-SR-001` | P0 | 任意目录、申请、检索或管理请求 | 只信任企业 IAM 签发且未过期的人员身份；管理动作校验当前角色 | 身份缺失/失效一律拒绝，不使用客户端缓存 | 记录认证结果和会话摘要，不记令牌 |
| `KB-SR-002` | P0 | 有效身份；IAM/HR 组织上下文 | 每次关键判断校验唯一四层 `OrgPath` 和 `organizationVersion` | 路径缺失、层级异常或版本过期返回组织错误 | 记录路径摘要和组织版本 |
| `KB-SR-003` | P0 | 组织/个人授权集合 | 只允许体系、部门、组、个人四类目标；组织授权仅沿当前路径向下继承 | 跨兄弟节点、第五层或未知目标拒绝 | 记录匹配层级和授权版本 |
| `KB-SR-004` | P0 | 同库同时存在允许与个人拒绝 | 判定个人显式拒绝优先于个人、组、部门、体系允许 | 拒绝检查不可用时关闭访问 | 记录拒绝编号/版本和原因码 |
| `KB-SR-005` | P0 | 隐藏或不可见资源查询 | 统一响应、固定最小字段、限速，禁止出现在建议/数量/最近访问 | 不得通过状态码、时延或消息区分“不存在”和“无权” | 记录不可枚举摘要与限速结果 |
| `KB-SR-006` | P0 | 搜索请求 | M2 必须在线取得绑定主体、库、动作、组织/授权/资源版本和短有效期的签名决定 | 决定缺失、篡改、过期或复用到其他主体/库时拒绝 | 记录 `decisionId` 和校验结果 |
| `KB-SR-007` | P0 | 多知识库检索 | 每库独立鉴权；未授权库不进入召回、重排、答案生成和来源引用 | 任一库无权不得扩大其他库范围；权限中途失效停止未提交结果 | 记录逐库结果摘要 |
| `KB-SR-008` | P0 | Code Agent 调用 | `onBehalfOfUserId` 仅由可信身份交换产生并绑定会话/调用；不得为 Agent 创建独立授权 | 绑定无效或客户端伪造立即拒绝 | 记录发起人、Agent 身份、调用号和决定 |
| `KB-SR-009` | P0 | 内容维护或发布 | 仅当前有效数据管理员可执行；负责人不默认拥有内容发布权 | 普通用户、负责人或 Agent 操作返回 `KNOWLEDGE_UPDATE_FORBIDDEN` | 记录实际人员、角色版本和拒绝原因 |
| `KB-SR-010` | P0 | 草稿、构建索引、稳定索引 | 三者存储与服务隔离；发布只允许原子切换已校验版本 | 失败/超时不污染稳定版本，不暴露半完成内容 | 记录新旧版本、别名和事务结果 |
| `KB-SR-011` | P0 | 所有副作用请求 | 强制幂等键、期望版本、截止时间和状态查询；同键同载荷返回同结果 | 同键异载荷或版本冲突拒绝，超时返回未知状态引用 | 记录幂等摘要、聚合版本和请求号 |
| `KB-SR-012` | P0 | 授权/角色/组织/资源变化 | 缓存和签名决定按主体/库/版本失效，允许决定采用短有效期 | 无法确认新状态时默认拒绝，不保留旧路径继承 | 记录失效范围与完成延迟 |
| `KB-SR-013` | P0 | 结构化事件产生 | 授权、检索、维护、发布均记录不可抵赖事件；事件只报告已提交结果 | 审计管道异常不得静默丢弃，关键管理动作失败关闭 | 记录投递状态、模式版本、因果链 |
| `KB-SR-014` | P1 | 普通审计与证据存储 | 普通审计仅含元数据、脱敏摘要和 HMAC；敏感原文进入受控证据库 | 未获证据权限不得读取原文，访问均二次审计 | 记录证据引用、访问者、目的和时间 |
| `KB-SR-015` | P1 | 目录、邀请、申请和搜索接口 | 按人员、会话和资源摘要限速，异常枚举触发风险事件 | 超限返回统一安全提示，不泄露资源存在性 | `KnowledgeRateLimited` |
| `KB-SR-016` | P0 | M1、IAM/HR、签名校验或发布关键依赖 | 授权链关键依赖失败时关闭访问/变更；发布依赖失败保留旧稳定版本 | 禁止以降级缓存、客户端声明或部分发布绕过 | `KnowledgeDependencyFailed` 记录依赖、影响和恢复 |

## 8. 授权判定顺序与状态机

固定判定顺序：

1. 身份有效且能解析当前四层组织路径，否则 `DENY`。
2. 判断资源是否可发现；不可发现返回 `NOT_DISCOVERABLE`，但已授权用户仍可发现本人已授权库。
3. 当前有效个人显式拒绝命中则 `DENY`。
4. 当前有效个人授权命中则 `ALLOW`。
5. 从最具体到最宽泛依次检查组、部门、一级业务体系授权，首个命中则 `ALLOW`。
6. 无允许授权且资源可见则 `APPLY_REQUIRED`，否则默认 `DENY/NOT_DISCOVERABLE`。

```mermaid
flowchart TD
    I["身份与当前四层路径有效"] --> V{"资源可发现或已授权"}
    V -- 否 --> N["NOT_DISCOVERABLE"]
    V -- 是 --> D{"个人显式拒绝有效"}
    D -- 是 --> X["DENY"]
    D -- 否 --> P{"个人授权有效"}
    P -- 是 --> A["ALLOW"]
    P -- 否 --> O{"组 → 部门 → 体系授权命中"}
    O -- 是 --> A
    O -- 否 --> R["APPLY_REQUIRED 或默认拒绝"]
```

访问申请状态固定为：`PENDING → APPROVED | REJECTED | CANCELLED | EXPIRED`，终态不可再次决定。内容版本状态固定为：`DRAFT → VALIDATING → PUBLISHED | FAILED → RETIRED`；`FAILED` 不得切换为在线版本。发布任务状态使用 `PENDING/RUNNING/SUCCEEDED/FAILED/CANCELLED/UNKNOWN`。

## 9. 逻辑接口

通用鉴权：用户接口要求有效人员会话；负责人接口要求当前 `OWNER(kbId)`；数据接口要求当前 `DATA_ADMIN(kbId)`；审计接口要求 `AUDITOR`。副作用接口同时要求执行控制字段。

| 接口 | 调用方与鉴权 | 关键请求字段 | 关键返回字段 | 规则 | 错误码 | 审计事件 |
| --- | --- | --- | --- | --- | --- | --- |
| `GET /knowledge/v1/catalog` | 用户/Agent；有效身份 | `pageToken/pageSize`；Agent 上下文由服务端注入 | 可见库、访问状态、授权来源、下一页 | 隐藏库不返回；M2 在线调用 M1 | `IDENTITY_INVALID/ORGANIZATION_CONTEXT_INVALID` | `KnowledgeCatalogViewed` |
| `POST /knowledge/v1/search` | 用户/可信 Agent；有效身份 | `kbIds/query/requestId`；服务端生成 `onBehalfOfUserId` | 结果、来源、逐库决定摘要 | 每库在线鉴权；客户端不能自行声明任意被代表用户 | `KNOWLEDGE_ACCESS_REQUIRED/KNOWLEDGE_ACCESS_DENIED/AGENT_ACTOR_BINDING_INVALID` | `KnowledgeAccessEvaluated/KnowledgeSearched` |
| `POST /knowledge/v1/access-requests` | 普通用户 | `kbRefOrInvite/reason/duration/idempotencyKey` | `requestId/status/ownerDisplayName` | 只建个人 `SEARCH` 申请；隐藏库仅最小信息 | `RESOURCE_NOT_DISCOVERABLE/REQUEST_ALREADY_PENDING` | `AccessRequestSubmitted` |
| `GET /knowledge/owner/v1/access-requests` | 负责人 | `kbId/status/pageToken` | 申请、当前四层路径、路径变化标识 | 只返回本人负责库 | `OWNER_PERMISSION_REQUIRED` | `OwnerQueueViewed` |
| `POST /knowledge/owner/v1/access-requests/{requestId}/decision` | 负责人 | `decision/approvedDuration/reason/executionControl` | 申请终态、个人授权版本 | 不得自批；事务提交后发事件 | `REQUEST_STATE_CONFLICT/SELF_APPROVAL_FORBIDDEN` | `AccessRequestDecided` |
| `PUT /knowledge/owner/v1/knowledge-bases/{kbId}/grants` | 负责人 | `targetType/targetId/validity/executionControl` | `grantId/grantVersion/coverageCount` | 目标仅四层；普通申请批准只产生个人授权 | `INVALID_ORG_TARGET/VERSION_CONFLICT` | `OrganizationGrantChanged/IndividualGrantChanged` |
| `PUT /knowledge/owner/v1/knowledge-bases/{kbId}/explicit-denies` | 负责人 | `personId/reason/validity/executionControl` | `denyId/denyVersion/effectiveAt` | 仅个人；拒绝优先 | `DENY_REASON_REQUIRED/VERSION_CONFLICT` | `IndividualDenyChanged` |
| `PUT /knowledge/owner/v1/knowledge-bases/{kbId}/data-admins` | 负责人 | `personId/action/executionControl` | 角色配置版本 | 不授予访问审批或默认检索权 | `PERSON_INVALID/VERSION_CONFLICT` | `DataAdminAssigned/Revoked` |
| `POST /knowledge/admin/v1/knowledge-bases/{kbId}/versions` | 数据管理员 | `baseVersion/changes/executionControl` | `contentVersion/statusRef` | 草稿与稳定版本隔离 | `KNOWLEDGE_UPDATE_FORBIDDEN/VERSION_CONFLICT` | `KnowledgeContentChanged` |
| `POST /knowledge/admin/v1/knowledge-bases/{kbId}/publications` | 数据管理员 | `contentVersion/executionControl` | `publicationId/status/stableVersion` | 校验、建索引后原子切换；失败保留旧版 | `VALIDATION_FAILED/PUBLISH_IN_PROGRESS/REQUEST_STATE_UNKNOWN` | `KnowledgePublished` |

## 10. 错误码

| 错误码 | HTTP 建议 | 安全消息与下一步 |
| --- | --- | --- |
| `IDENTITY_INVALID` | 401 | 身份已失效，请重新登录 |
| `ORGANIZATION_CONTEXT_INVALID` | 403 | 无法验证当前组织关系，请联系组织管理员 |
| `ORGANIZATION_VERSION_CHANGED` | 409 | 组织关系已变化，请刷新后重试 |
| `RESOURCE_NOT_DISCOVERABLE` | 404 | 资源或邀请不可用；不确认资源是否存在 |
| `KNOWLEDGE_ACCESS_REQUIRED` | 403 | 当前无检索权限，可提交个人申请 |
| `KNOWLEDGE_ACCESS_DENIED` | 403 | 当前访问被拒绝，请联系负责人 |
| `AGENT_ACTOR_BINDING_INVALID` | 403 | Agent 发起人绑定无效，请重新建立会话 |
| `OWNER_PERMISSION_REQUIRED` | 403 | 仅当前知识库负责人可执行 |
| `SELF_APPROVAL_FORBIDDEN` | 403 | 申请人不能完成本人的最终审批 |
| `REQUEST_ALREADY_PENDING` | 409 | 已存在待审批申请 |
| `REQUEST_STATE_CONFLICT` | 409 | 申请状态已变化，请刷新 |
| `INVALID_ORG_TARGET` | 422 | 授权目标必须是有效体系、部门、组或个人 |
| `DENY_REASON_REQUIRED` | 422 | 个人显式拒绝必须填写原因 |
| `KNOWLEDGE_UPDATE_FORBIDDEN` | 403 | 仅数据管理员可维护或发布内容 |
| `VERSION_CONFLICT` | 409 | 数据版本已变化，请刷新后重新提交 |
| `VALIDATION_FAILED` | 422 | 新版本校验失败，在线版本未变化 |
| `PUBLISH_IN_PROGRESS` | 409 | 已有发布任务，请查询现有状态 |
| `REQUEST_STATE_UNKNOWN` | 202 | 请求结果未确认，请按状态引用查询，禁止盲目重试 |
| `RATE_LIMITED` | 429 | 请求过于频繁，请稍后重试 |
| `SECURITY_DEPENDENCY_UNAVAILABLE` | 503 | 安全依赖暂不可用，本次操作已安全关闭 |

## 11. 审计事件

所有事件包含 `eventId/eventType/schemaVersion/occurredAt/actorPersonId/channel/agentInvocationId/kbId/requestId/causationId/aggregateVersion/outcome/reasonCode/evidenceRef`；事件至少一次投递，消费者按事件与聚合版本幂等。

| 事件 | 触发点 | 特有字段 |
| --- | --- | --- |
| `KnowledgeCatalogViewed` / `KnowledgeVisibilityEvaluated` | 目录或邀请判断 | 组织版本、可见级别、结果、策略版本 |
| `KnowledgeAccessEvaluated` / `KnowledgeSearched` | 检索前后 | 逐库决定、匹配授权层级/拒绝、结果数、延迟 |
| `AccessRequestSubmitted/Cancelled/Expired/Decided` | 申请状态变化 | 申请人提交时路径、负责人、决定和期限 |
| `OrganizationGrantChanged` / `IndividualGrantChanged` | 允许授权变化 | 目标层级/路径、覆盖人数、授权版本 |
| `IndividualDenyChanged` | 个人拒绝变化 | 人员、原因摘要、有效期、拒绝版本 |
| `VisibilityPolicyChanged` | 分级可见变化 | 新旧策略版本和目标摘要 |
| `DataAdminAssigned/Revoked` | 数据管理员变化 | 人员、负责人、角色版本 |
| `KnowledgeContentChanged/VersionValidated/Published` | 内容与发布 | 数据管理员、内容/索引版本、稳定别名、结果 |
| `AccessCacheInvalidated` / `KnowledgeDependencyFailed` | 变更传播或依赖故障 | 失效范围、延迟、依赖和影响 |
| `AuditQueried/EvidenceAccessed` | 审计和证据访问 | 查询范围、目的、证据引用；证据访问二次审计 |

## 12. 量化验收用例

| 编号 | 场景与输入 | 操作 | 预期结果/用户提示 | 必核审计字段 |
| --- | --- | --- | --- | --- |
| `KB-AT-001` | 体系 A 有效授权；体系 A/B 各 1 人 | 两人检索同库 | A `ALLOW`；B `DENY`，100% 不跨体系 | 人员、体系路径摘要、组织版本、匹配层级 |
| `KB-AT-002` | 部门 A 授权；同体系部门 A/B 用户 | 两人检索 | A `ALLOW`；B `DENY`，100% 不跨兄弟部门 | 目标部门、结果、授权版本 |
| `KB-AT-003` | 组 A 授权；同部门组 A/B 用户 | 两人检索 | A `ALLOW`；B `DENY`，100% 不跨兄弟组 | 目标组、结果、授权版本 |
| `KB-AT-004` | 无组织授权；个人 P 有效授权 | P 和另一人检索 | 仅 P `ALLOW`；提示显示“个人授权” | 人员、匹配层级 `PERSON` |
| `KB-AT-005` | 体系授权与 P 个人显式拒绝同时有效 | P 检索 | 100% `DENY`；提示“当前访问被拒绝” | `denyId/denyVersion/reasonCode` |
| `KB-AT-006` | 用户由组 A 转组 B；仅组 A 授权 | 变更后立即检索并重放旧决定 | 新请求和旧决定均拒绝；不保留旧继承 | 新旧组织版本、缓存失效时间 |
| `KB-AT-007` | 隐藏库存在；100 个随机无效编号和 1 个无权真实编号 | 调用目录、建议和邀请入口 | 目录/建议/计数均无记录；101 次外部响应结构一致；超限触发限速 | 引用 HMAC、结果、限速和时延档位 |
| `KB-AT-008` | 可见库、无权限、当前负责人有效 | 提交申请并由负责人批准 30 天 | 批准前拒绝；批准后生成 1 条个人授权并允许；申请状态 `APPROVED` | 申请路径、负责人、期限、授权版本 |
| `KB-AT-009` | 负责人 A 管理库 A；尝试审批库 B 或本人申请 | 提交决定 | 两类操作均拒绝且不产生授权 | 实际人员、目标库、拒绝原因 |
| `KB-AT-010` | 已过期个人授权；无其他允许 | 到期前后各检索 1 次 | 到期前允许，到期后首次请求即拒绝；提示可重新申请 | 授权到期、决定签发/失效时间 |
| `KB-AT-011` | 普通用户、仅负责人、Code Agent、数据管理员各 1 个 | 四方修改并发布草稿 | 前三者 100% `KNOWLEDGE_UPDATE_FORBIDDEN`；仅数据管理员成功 | 人员、角色版本、动作、结果 |
| `KB-AT-012` | 稳定 v3.2；草稿 v3.3 索引构建失败 | 发起发布 | v3.3 `FAILED`；100% 检索仍命中 v3.2，在线别名不变 | 新旧版本、索引状态、失败阶段 |
| `KB-AT-013` | 稳定 v3.2；草稿 v3.3 校验通过 | 发布并在切换点并发 100 次检索 | 每次只看到完整 v3.2 或完整 v3.3，0 次混合结果 | 发布事务、别名切换、每次命中版本 |
| `KB-AT-014` | 同一人、同组织版本、同查询；人工与 Agent 各 20 次 | 比较可见库和检索库集合 | 两渠道集合 100% 一致；Agent 无独立授权记录 | 发起人、渠道、Agent 调用号、决定版本 |
| `KB-AT-015` | Agent 无绑定、伪造 `onBehalfOfUserId`、绑定中途失效 | 三类请求检索 | 均拒绝为 `AGENT_ACTOR_BINDING_INVALID`，0 条内容返回 | Agent/发起人摘要、绑定版本、原因 |
| `KB-AT-016` | IAM/M1/签名校验不可用；稳定版存在 | 发起检索、授权变更和发布 | 检索/授权安全关闭；发布失败且稳定版不变；无客户端声明绕过 | 故障依赖、影响动作、决定、稳定版本 |

## 13. 需求—原型—验收追踪矩阵

原型页面：P1 知识库门户；P2 个人访问申请；P3 负责人授权中心；P4 数据管理员控制台。纯后端约束用页面中的结果状态呈现，矩阵为权威映射。

| 需求编号 | 优先级 | 原型页面/状态 | 验收用例 |
| --- | --- | --- | --- |
| `KB-FR-001` | P0 | P1 可访问/可申请列表 | `KB-AT-001`～`KB-AT-004` |
| `KB-FR-002` | P0 | P1 隐藏库邀请统一结果 | `KB-AT-007` |
| `KB-FR-003` | P0 | P2 提交申请 | `KB-AT-008` |
| `KB-FR-004` | P1 | P2 申请状态 | `KB-AT-010` |
| `KB-FR-005` | P0 | P3 批准/拒绝 | `KB-AT-008`、`KB-AT-009` |
| `KB-FR-006` | P0 | P3 四层组织授权 | `KB-AT-001`～`KB-AT-003` |
| `KB-FR-007` | P0 | P3 个人授权 | `KB-AT-004` |
| `KB-FR-008` | P0 | P3 个人显式拒绝 | `KB-AT-005` |
| `KB-FR-009` | P1 | P3 分级可见说明 | `KB-AT-007` |
| `KB-FR-010` | P0 | P1 检索允许/拒绝 | `KB-AT-001`～`KB-AT-006` |
| `KB-FR-011` | P0 | P1 Code Agent 代表检索 | `KB-AT-014`、`KB-AT-015` |
| `KB-FR-012` | P0 | P3 分配数据管理员；P4 角色门禁 | `KB-AT-011` |
| `KB-FR-013` | P0 | P4 保存隔离草稿 | `KB-AT-011` |
| `KB-FR-014` | P1 | P4 校验中/失败 | `KB-AT-012` |
| `KB-FR-015` | P0 | P4 原子发布成功/失败 | `KB-AT-012`、`KB-AT-013` |
| `KB-FR-016` | P1 | P4 版本与索引状态 | `KB-AT-012`、`KB-AT-013` |
| `KB-FR-017` | P1 | P3 最终有效权限说明 | `KB-AT-005` |
| `KB-FR-018` | P1 | P1 组织变化后拒绝 | `KB-AT-006` |
| `KB-FR-019` | P1 | P3 治理冻结提示 | `KB-AT-009` |
| `KB-FR-020` | P1 | P3/P4 操作结果审计引用 | `KB-AT-011`～`KB-AT-013` |
| `KB-SR-001` | P0 | P1～P4 身份/角色上下文 | `KB-AT-009`、`KB-AT-011` |
| `KB-SR-002` | P0 | P1/P2/P3 四层路径 | `KB-AT-006` |
| `KB-SR-003` | P0 | P3 四层树与继承边界 | `KB-AT-001`～`KB-AT-004` |
| `KB-SR-004` | P0 | P3 拒绝优先；P1 拒绝结果 | `KB-AT-005` |
| `KB-SR-005` | P0 | P1 隐藏防枚举 | `KB-AT-007` |
| `KB-SR-006` | P0 | P1 在线授权结果 | `KB-AT-006`、`KB-AT-010` |
| `KB-SR-007` | P0 | P1 检索集合 | `KB-AT-001`～`KB-AT-005` |
| `KB-SR-008` | P0 | P1 Agent 发起人绑定 | `KB-AT-014`、`KB-AT-015` |
| `KB-SR-009` | P0 | P4 负责人无发布权限 | `KB-AT-011` |
| `KB-SR-010` | P0 | P4 原子切换/保留旧版 | `KB-AT-012`、`KB-AT-013` |
| `KB-SR-011` | P0 | P2/P3/P4 幂等结果状态 | `KB-AT-008`、`KB-AT-013` |
| `KB-SR-012` | P0 | P1 组织/授权变化失效 | `KB-AT-006`、`KB-AT-010` |
| `KB-SR-013` | P0 | P1～P4 审计引用 | `KB-AT-001`～`KB-AT-016` |
| `KB-SR-014` | P1 | P3/P4 脱敏审计提示 | `KB-AT-011`、`KB-AT-012` |
| `KB-SR-015` | P1 | P1 隐藏查找限速 | `KB-AT-007` |
| `KB-SR-016` | P0 | P1 安全关闭；P4 保留稳定版 | `KB-AT-016` |

## 14. 上线门槛与明确禁止

上线前必须通过全部 P0 需求和 `KB-AT-001`～`KB-AT-016`，P1 需求若延期必须有负责人、期限和不降低 P0 控制的补偿措施。目录、检索和 Agent 链路必须使用同一 M1 授权事实；发布失败不得影响在线稳定版本。

不使用项目或仓库作为授权目标。不得为 Agent 创建独立授权。负责人不默认拥有内容发布权。任何实现不得扩展第五层授权目标、复制客户端授权判断或以异步审计替代在线授权。
