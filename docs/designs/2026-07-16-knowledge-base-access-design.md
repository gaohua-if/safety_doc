# 企业知识库访问与维护设计

## 1. 文档定位

本文定义企业知识库的用户故事、模块边界、四层组织授权、逻辑接口、关键流程和产品页面，面向普通用户、知识库负责人、数据管理员和平台开发人员。

本文只负责知识库目录、访问授权、检索和内容维护。其他 AI 平台能力由公司其他模块承接，不在本文范围内。

逻辑接口不绑定 REST、gRPC、SDK、数据库或具体厂商产品。

## 2. 设计目标

- 知识内容只能由数据管理员新增、修改、删除和发布。
- 普通用户只能查看目录、申请访问和检索已授权知识库。
- 每个知识库必须有一个当前有效负责人。
- 未授权用户是否能发现知识库，由分级可见策略决定。
- 知识库访问由负责人批准，可授予一级业务体系、部门、组或个人。
- 组织层级固定为“一级业务体系 → 部门 → 组 → 个人”，不再扩展到项目、仓库或 Agent。
- Code Agent 只能继承发起人的最终有效权限，不能单独获得或扩大知识库权限。
- 人员组织关系变化、授权到期或负责人撤权后，访问及时失效。

## 3. 非目标

- 项目级、仓库级或任务级知识库授权。
- Code Agent 独立的知识库成员关系。
- 知识内容质量评审和业务发布审批；本文只定义维护者和技术发布状态。
- 训练数据、研发变更、工具执行和安全运营中心。
- 具体页面品牌设计和底层传输协议。

## 4. 角色与职责

| 角色 | 核心职责 | 允许操作 | 默认禁止 |
| --- | --- | --- | --- |
| 普通用户 | 使用知识库 | 查看本人可见目录、申请访问、检索已授权知识 | 修改或发布内容、配置授权、审批本人申请 |
| 知识库负责人 | 对单个知识库的治理负责 | 配置可见范围、授予组织或个人访问、审批、拒绝和撤权、指定数据管理员 | 默认修改或发布知识内容 |
| 数据管理员 | 对知识内容和版本负责 | 新增、修改、删除草稿，构建并发布新版本，查看索引状态 | 审批访问，除非同时明确拥有负责人角色 |
| 平台管理员 | 处理平台级资源配置 | 创建知识库、恢复失效负责人、处理技术异常 | 默认读取知识原文或替代负责人进行日常审批 |
| Code Agent | 代表人员执行知识检索 | 在发起人最终有效权限内检索 | 独立申请组织权限、推断项目权限、超过发起人访问范围 |

知识库负责人和数据管理员默认分离。小型知识库可由同一人兼任，但两类操作分别校验权限并记录独立审计事件。

## 5. 固定四层组织模型

```mermaid
flowchart TD
    S["一级业务体系"] --> D["部门"]
    D --> G["组"]
    G --> P["个人"]
```

### 5.1 权威来源

组织关系来自公司 IAM 或 HR 权威系统。平台不自行维护常规人员的体系、部门和组关系。

每个有效人员具有一条当前组织路径：

```text
OrganizationPath
├── systemId
├── departmentId
├── groupId
├── personId
├── organizationVersion
├── status
└── resolvedAt / expiresAt
```

`organizationVersion` 发生变化时，旧组织路径的访问决定和缓存立即失效。

### 5.2 继承规则

| 授权目标 | 自动覆盖范围 |
| --- | --- |
| 一级业务体系 | 该体系下所有部门、组和个人 |
| 部门 | 该部门下所有组和个人 |
| 组 | 该组下所有个人 |
| 个人 | 仅本人 |

继承只沿当前权威组织路径向下生效，不跨体系、部门或平级组扩散。

个人直接授权可以在上级没有授权时单独允许本人访问。个人显式拒绝优先于体系、部门、组和个人允许授权，用于撤销某个具体人员从上级继承的访问。

### 5.3 有效访问计算

```text
若存在当前有效个人显式拒绝：拒绝
否则若存在当前有效个人授权：允许
否则若存在当前有效组授权：允许
否则若存在当前有效部门授权：允许
否则若存在当前有效体系授权：允许
否则：需要申请或拒绝
```

身份无效、组织路径无法验证或知识库停用时直接拒绝，不使用客户端缓存继续访问。

## 6. 两模块架构

```mermaid
flowchart LR
    U["普通用户 / Code Agent"] --> PORTAL["用户门户"]
    O["知识库负责人"] --> ADMIN["管理与审批门户"]
    D["数据管理员"] --> ADMIN

    PORTAL --> KAS["M1 知识库授权模块"]
    ADMIN --> KAS
    PORTAL --> KBS["M2 知识库服务"]
    ADMIN --> KBS

    IAM["IAM / HR 四层组织关系"] --> KAS
    KAS -->|"可见性与访问决定"| KBS
    KBS --> STORE["内容存储 / 草稿 / 稳定版本"]
    KBS --> INDEX["检索索引"]

    KAS -.-> AUD["结构化审计"]
    KBS -.-> AUD
```

### 6.1 M1 知识库授权模块

负责：

- 知识库负责人和数据管理员角色。
- 分级可见范围。
- 体系、部门、组和个人授权。
- 个人显式拒绝。
- 访问申请、审批、授权、到期和撤销。
- 人员和 Code Agent 的有效访问决定。

不负责：

- 保存知识原文、草稿或索引。
- 执行知识检索。
- 修改和发布知识内容。

### 6.2 M2 知识库服务

负责：

- 知识库目录和最小申请视图。
- 草稿内容、版本和变更历史。
- 解析、索引构建和原子发布。
- 对已授权知识库执行检索并返回来源。

不负责：

- 自行批准或扩大访问。
- 自行维护人员组织关系。
- 为 Code Agent 建立独立权限。

### 6.3 边界规则

1. 目录可见与内容可检索是两个独立判断。
2. M2 每次目录查询和知识检索都调用 M1，不接受客户端传入的“已授权”标志。
3. M1 不读取或存储知识原文，只处理资源引用和授权事实。
4. 普通用户和 Code Agent 永远不能通过普通访问申请获得内容维护权限。
5. 负责人角色不自动包含数据管理员权限。
6. 组织授权的继承逻辑只在 M1 实现，M2 和客户端不得复制。

## 7. 核心领域对象

### 7.1 KnowledgeBaseResource

```text
KnowledgeBaseResource
├── knowledgeBaseId
├── displayName
├── description
├── ownerPersonId
├── visibilityPolicy
├── status: ACTIVE | SUSPENDED | RETIRED
├── resourceVersion
└── createdAt / updatedAt
```

知识库必须始终具有一个有效负责人。负责人离职或失效时，知识库进入治理冻结状态：已有检索授权按安全策略处理，但不能新增授权或变更可见范围，直到平台管理员指定新负责人。

### 7.2 VisibilityPolicy

```text
VisibilityPolicy
├── visibilityLevel:
│   SYSTEM | DEPARTMENT | GROUP | INDIVIDUAL | HIDDEN
├── visibleTargetIds
├── inviteEnabled
├── applicationMetadata
└── policyVersion
```

| 可见级别 | 可发现人员 | 未授权人员看到的信息 |
| --- | --- | --- |
| `SYSTEM` | 指定一级业务体系下的人员 | 名称、简介、负责人和申请入口 |
| `DEPARTMENT` | 指定部门下的人员 | 名称、简介、负责人和申请入口 |
| `GROUP` | 指定组下的人员 | 名称、简介、负责人和申请入口 |
| `INDIVIDUAL` | 指定个人 | 名称、简介、负责人和申请入口 |
| `HIDDEN` | 已授权人员，或持有有效邀请的人员 | 普通目录完全不可见；邀请页只展示最小申请信息 |

无效编号、无效邀请和不可见资源返回相同外部结果，避免枚举隐藏知识库。

### 7.3 KnowledgeGrant

```text
KnowledgeGrant
├── grantId
├── knowledgeBaseId
├── targetType: SYSTEM | DEPARTMENT | GROUP | PERSON
├── targetId
├── allowedActions: SEARCH
├── restrictions
├── grantedByOwner
├── validFrom
├── expiresAt
├── organizationVersionAtGrant
└── grantVersion
```

组织节点授权天然包含其当前下级节点，不再增加“包含下级组”等第五层配置。

### 7.4 IndividualDeny

```text
IndividualDeny
├── denyId
├── knowledgeBaseId
├── personId
├── reason
├── deniedByOwner
├── validFrom
├── expiresAt
└── denyVersion
```

个人显式拒绝优先于所有允许授权。撤销拒绝后，人员重新按当前组织路径和授权计算访问。

### 7.5 AccessRequest

```text
AccessRequest
├── requestId
├── knowledgeBaseId
├── requesterPersonId
├── requesterOrganizationPath
├── requestedAction: SEARCH
├── requestedDuration
├── businessReason
├── status: PENDING | APPROVED | REJECTED | CANCELLED | EXPIRED
├── approverOwnerId
├── decisionScope: PERSON | GROUP | DEPARTMENT | SYSTEM
├── decisionReason
└── submittedAt / decidedAt
```

普通用户提交的是个人访问申请。负责人审批时可以只批准个人，也可以另行创建组、部门或体系授权；扩大为组织授权必须明确展示影响人数和组织范围，不能静默扩大。

### 7.6 ActingSubjectContext

```text
ActingSubjectContext
├── personId
├── sessionId
├── organizationPath
├── channel: USER | CODE_AGENT
├── agentInvocationId
├── organizationVersion
├── status
└── expiresAt
```

`CODE_AGENT` 渠道必须绑定真实发起人。`agentInvocationId` 仅用于审计，不形成新的授权主体。

## 8. 用户故事

### U01 查看本人可见的知识库目录

作为普通用户，我希望目录只显示对本人组织路径可见或本人已获得授权的知识库，以免泄露其他组织的资源。

验收条件：

- 体系可见知识库只对该体系下人员展示。
- 部门可见知识库不对平级部门展示。
- 组可见知识库不对同部门其他组展示。
- 个人可见知识库只对指定个人展示。
- 隐藏知识库不进入目录、搜索建议、数量统计和最近访问。

### U02 申请访问可见知识库

作为没有检索权限的普通用户，我希望提交个人访问申请，以便由知识库负责人决定。

验收条件：

- 申请记录提交时的体系、部门和组路径。
- 相同人员、知识库和动作只保留一个待处理申请。
- 申请发送给当前有效负责人。
- 批准前不能检索内容。

### U03 通过邀请申请隐藏知识库

作为持有有效邀请的普通用户，我希望看到最小申请信息并提交访问申请。

验收条件：

- 无邀请时无法从目录发现隐藏知识库。
- 邀请页不展示目录结构、文档数量、成员和内容片段。
- 无效邀请和不存在资源采用一致错误结果。
- 接口限制枚举频率并记录异常行为。

### U04 负责人审批个人申请

作为知识库负责人，我希望批准、缩短期限、拒绝或撤销个人访问。

验收条件：

- 负责人只能处理本人负责知识库。
- 申请人与审批人不能是同一人完成全部流程。
- 批准后产生个人 `KnowledgeGrant`。
- 拒绝、撤销和到期后不能继续检索。

### U05 负责人配置组织授权

作为知识库负责人，我希望向体系、部门或组授予检索权限，以便批量覆盖组织成员。

验收条件：

- 界面明确展示授权层级、组织路径和预计覆盖人数。
- 体系授权覆盖下属部门、组和个人，不覆盖其他体系。
- 部门授权不覆盖平级部门，组授权不覆盖平级组。
- 组织关系变化后按人员当前路径重新计算，不保留旧路径继承。

### U06 负责人排除特定个人

作为知识库负责人，我希望对某个个人设置显式拒绝，以便从上级组织授权中排除该人员。

验收条件：

- 个人拒绝优先于体系、部门、组和个人允许授权。
- 拒绝必须记录原因和有效期。
- 撤销拒绝后重新按当前组织路径计算权限。
- 不能通过组级拒绝扩展出第五层策略。

### U07 检索已授权知识库

作为普通用户，我希望只检索当前有效授权覆盖的知识库。

验收条件：

- 每次检索重新验证身份、组织路径、知识库状态、授权和个人拒绝。
- 查询多个知识库时逐库判断，不能由一个授权扩大其他知识库范围。
- 未授权知识库不参与召回、重排、答案生成或来源引用。
- 查询过程中权限失效时，停止返回尚未提交的结果。

### U08 Code Agent 代表用户检索

作为使用 Code Agent 的开发人员，我希望 Agent 在我的现有权限内检索知识库，而不需要定义所属项目。

验收条件：

- Agent 请求绑定发起人的人员身份、会话和当前组织路径。
- 相同查询由用户和其 Agent 发起时，知识库集合保持一致。
- Agent 不能使用仓库名称、目录或代码内容推断额外授权。
- 人员退出组、转部门、离职或被显式拒绝后，Agent 同步失去权限。

### U09 数据管理员维护知识内容

作为数据管理员，我希望新增、修改和删除草稿内容，而不影响当前发布版本。

验收条件：

- 普通用户、Code Agent 和仅有负责人角色的人员不能更新内容。
- 更新使用期望版本，避免并发覆盖。
- 草稿内容在发布前不进入用户索引。
- 变更记录数据管理员、时间、版本和摘要。

### U10 数据管理员原子发布

作为数据管理员，我希望检查通过后一次发布内容与索引，避免用户看到半完成版本。

验收条件：

- 发布前完成解析、权限元数据和新索引构建。
- 发布成功后原子切换稳定版本和索引别名。
- 发布失败继续使用上一稳定版本。
- 重复请求不产生重复版本或索引。

## 9. 公共逻辑契约

### 9.1 AccessDecision

```text
AccessDecision
├── decisionId
├── outcome: ALLOW | APPLY_REQUIRED | DENY | NOT_DISCOVERABLE
├── personId / sessionId
├── organizationPathDigest
├── organizationVersion
├── knowledgeBaseId
├── action
├── matchedGrantId / grantVersion
├── matchedOrganizationLevel
├── individualDenyId / denyVersion
├── resourceVersion
├── reasonCode
├── issuedAt / expiresAt
└── signature
```

M2 必须匹配人员、会话、组织路径、组织版本、知识库、动作、授权或拒绝版本、资源版本和有效期。合法但属于其他人员、知识库或旧组织路径的决定不能复用。

### 9.2 ExecutionControl

所有产生副作用的接口携带：

- `requestId`：端到端追踪。
- `idempotencyKey`：相同业务动作安全重试。
- `expectedVersion`：并发修改保护。
- `deadline`：调用截止时间。
- `actorContext`：执行人员和管理身份。

副作用接口返回稳定状态引用，可查询 `PENDING`、`SUCCEEDED`、`FAILED` 或 `CANCELLED`。调用超时不能被解释为操作一定没有发生。

### 9.3 ErrorResult

```text
ErrorResult
├── code
├── safeMessage
├── retryable
├── requestId
├── statusRef
└── allowedNextActions
```

隐藏资源错误不得泄露资源是否存在。用户提示不暴露内部组织标识、完整成员范围或权限规则表达式。

## 10. 模块逻辑接口

### 10.1 M1 KnowledgeAccess

| 操作 | 输入 | 输出 | 调用方 |
| --- | --- | --- | --- |
| `evaluateVisibility(subjectRef, knowledgeBaseRef)` | 人员或 Agent 关联主体、知识库 | 签名可见决定 | M2 |
| `evaluateAccess(subjectRef, knowledgeBaseRef, action)` | 人员或 Agent 关联主体、知识库、`SEARCH / MAINTAIN / PUBLISH` | 签名访问决定、匹配授权层级或角色 | M2 |
| `submitRequest(subjectRef, knowledgeBaseRef, reason, duration, control)` | 个人申请内容和执行控制 | `AccessRequest` | 用户门户 |
| `decideRequest(ownerRef, requestId, decision, constraints, control)` | 负责人决定和收紧条件 | 个人授权或拒绝结果 | 审批门户 |
| `configureOrganizationGrant(ownerRef, knowledgeBaseRef, targetLevel, targetId, validity, control)` | 体系/部门/组授权 | `KnowledgeGrant` | 审批门户 |
| `configureIndividualGrant(ownerRef, knowledgeBaseRef, personId, validity, control)` | 个人授权 | `KnowledgeGrant` | 审批门户 |
| `configureIndividualDeny(ownerRef, knowledgeBaseRef, personId, reason, validity, control)` | 个人拒绝 | `IndividualDeny` | 审批门户 |
| `revokeGrant(ownerRef, grantId, reason, control)` | 授权和原因 | 撤销版本及生效时间 | 审批门户 |
| `configureVisibility(ownerRef, knowledgeBaseRef, policy, control)` | 可见级别和目标 | `VisibilityPolicy` 版本 | 审批门户 |
| `assignDataAdmin(ownerRef, knowledgeBaseRef, personId, control)` | 人员和角色 | 角色配置版本 | 审批门户 |
| `getEffectiveAccess(ownerRef, knowledgeBaseRef, personId)` | 知识库和人员 | 授权来源、继承路径、拒绝和期限 | 审批门户 |

接口不变量：

- 每次判断从 IAM/HR 获取或复核当前 `OrganizationPath`。
- 只按体系、部门、组、个人四层计算，不接受项目、仓库或 Agent 作为授权目标。
- 个人拒绝优先于所有允许授权。
- 审批、授权和拒绝事务提交后再发布通知事件；事件不能替代在线授权。
- 组织授权必须验证目标节点存在于四层权威结构中。

### 10.2 M2 KnowledgeBaseService

| 操作 | 输入 | 输出 | 权限 |
| --- | --- | --- | --- |
| `getCatalog(subjectRef, page)` | 人员或 Agent 关联主体、分页 | 当前可见知识库目录 | 有效身份 |
| `getApplicationView(subjectRef, knowledgeBaseIdOrInvite)` | 主体和不可枚举引用 | 最小申请信息或统一不可用结果 | 有效身份 |
| `search(subjectRef, knowledgeBaseScope, query, requestId)` | 主体、知识库集合和查询 | 已授权结果与来源 | 每库 `SEARCH` 允许 |
| `createKnowledgeBase(actorRef, configuration, control)` | 负责人、可见策略和初始设置 | 知识库引用 | 平台管理员或获准创建者 |
| `updateContent(dataAdminRef, knowledgeBaseId, changes, control)` | 草稿变更和期望版本 | 新草稿版本、状态引用 | `DATA_ADMIN` |
| `publishContent(dataAdminRef, knowledgeBaseId, draftVersion, control)` | 草稿版本和执行控制 | 发布任务和稳定版本 | `DATA_ADMIN` |
| `getContentStatus(actorRef, knowledgeBaseId, statusRef)` | 知识库和状态引用 | 草稿、解析、索引和发布状态 | 负责人或数据管理员 |

接口不变量：

- `getCatalog`、`getApplicationView` 和 `search` 内部调用 M1，客户端不能提交授权结果。
- `search` 对每个知识库分别调用 M1，并在结果提交前复核决定有效性。
- `CODE_AGENT` 的 `subjectRef` 必须包含真实发起人和 Agent 调用关联。
- `updateContent` 和 `publishContent` 分别调用 M1 校验 `DATA_ADMIN` 对应的 `MAINTAIN` 和 `PUBLISH`；负责人角色不自动通过。
- 草稿、构建中索引和稳定索引隔离，发布使用原子别名切换。

## 11. 关键错误码

| 错误码 | 含义 | 允许的下一步 |
| --- | --- | --- |
| `RESOURCE_NOT_DISCOVERABLE` | 资源不存在或当前不可发现 | 使用有效邀请或联系负责人；不泄露存在性 |
| `KNOWLEDGE_ACCESS_REQUIRED` | 可申请但无检索授权 | 提交个人申请 |
| `KNOWLEDGE_ACCESS_DENIED` | 负责人拒绝或个人显式拒绝 | 查看安全原因或联系负责人 |
| `ORGANIZATION_CONTEXT_INVALID` | 身份或四层组织路径无法验证 | 重新登录或联系组织管理员 |
| `ORGANIZATION_VERSION_CHANGED` | 人员组织路径已变化 | 重新计算目录和访问 |
| `AGENT_ACTOR_BINDING_INVALID` | Code Agent 未绑定有效发起人 | 终止 Agent 检索并重新授权会话 |
| `KNOWLEDGE_UPDATE_FORBIDDEN` | 非数据管理员维护内容 | 由负责人分配数据管理员角色 |
| `VERSION_CONFLICT` | 草稿、资源或授权期望版本不匹配 | 刷新后重新提交 |
| `PUBLISH_IN_PROGRESS` | 已有发布任务 | 查询现有任务状态 |
| `REQUEST_STATE_UNKNOWN` | 调用超时且副作用状态未确认 | 查询状态，禁止盲目重试 |

## 12. 关键流程

### 12.1 四层授权判断

```mermaid
flowchart TD
    A["验证人员身份和当前组织路径"] --> B{"个人显式拒绝有效"}
    B -- 是 --> X["拒绝"]
    B -- 否 --> C{"个人授权有效"}
    C -- 是 --> Y["允许"]
    C -- 否 --> D{"组授权有效"}
    D -- 是 --> Y
    D -- 否 --> E{"部门授权有效"}
    E -- 是 --> Y
    E -- 否 --> F{"体系授权有效"}
    F -- 是 --> Y
    F -- 否 --> G{"资源对本人可见"}
    G -- 是 --> H["需要申请"]
    G -- 否 --> I["不可发现"]
```

### 12.2 访问申请与审批

```mermaid
sequenceDiagram
    actor U as 普通用户
    participant K as M2 知识库服务
    participant A as M1 知识库授权模块
    actor O as 知识库负责人

    U->>K: 查看目录或打开有效邀请
    K->>A: evaluateVisibility / evaluateAccess
    A-->>K: 可检索、可申请或不可发现
    K-->>U: 展示允许的信息
    U->>A: 提交个人 SEARCH 申请
    A-->>O: 待审批申请与当前四层路径
    O->>A: 批准、缩短期限或拒绝
    A-->>U: 结果和生效时间
```

### 12.3 Code Agent 检索

```mermaid
sequenceDiagram
    actor U as 开发人员
    participant C as Code Agent
    participant K as M2 知识库服务
    participant A as M1 知识库授权模块

    U->>C: 发起知识检索任务
    C->>K: 发起人身份、会话、Agent 调用号、知识库和查询
    K->>A: 验证发起人及当前四层组织路径
    A-->>K: 与发起人一致的访问决定
    alt 允许
        K-->>C: 授权范围内的结果和来源
        C-->>U: 展示结果
    else 拒绝或需要申请
        K-->>C: 安全错误，不扩大知识库范围
        C-->>U: 展示申请入口或拒绝说明
    end
```

### 12.4 内容发布

```mermaid
flowchart LR
    A["数据管理员修改草稿"] --> B["检查 DATA_ADMIN 和 expectedVersion"]
    B --> C["生成新草稿版本"]
    C --> D["解析、权限元数据和索引构建"]
    D --> E{"检查通过"}
    E -- 否 --> F["失败并继续使用旧稳定版本"]
    E -- 是 --> G["原子切换稳定版本和索引别名"]
    G --> H["记录数据管理员和发布结果"]
```

## 13. 产品页面

低保真原型见：[企业知识库访问与维护原型](../prototypes/knowledge-base-access-prototype.html)。

### 13.1 用户知识库门户

展示本人可见且可检索、可申请的知识库。提供不可枚举编号或邀请入口。每个知识库明确展示访问来源，例如“组授权”“部门授权”或“个人授权”。

### 13.2 个人访问申请

展示知识库最小信息、申请动作、使用目的、申请期限和当前体系/部门/组路径。用户不能自行申请体系、部门或组授权。

### 13.3 负责人授权中心

包含访问申请、组织授权、个人授权与拒绝、数据管理员四个区域。组织授权固定选择体系、部门或组，并展示预计覆盖人数。个人有效权限页面展示继承来源和拒绝优先关系。

### 13.4 数据管理员控制台

包含内容目录、草稿版本、变更摘要、解析状态、索引状态、发布和历史版本。普通用户、Code Agent 和仅有负责人角色的人员看不到维护入口。

## 14. 审计事件

| 事件 | 必需信息 |
| --- | --- |
| `KnowledgeVisibilityEvaluated` | 人员、组织版本、知识库、可见级别、结果、策略版本 |
| `KnowledgeAccessEvaluated` | 人员、渠道、Agent 调用号、四层路径摘要、匹配授权层级、拒绝和结果 |
| `AccessRequestSubmitted` | 申请人、提交时四层路径、知识库、用途和期限 |
| `AccessRequestDecided` | 申请、负责人、决定、期限、授权版本 |
| `OrganizationGrantChanged` | 知识库、体系/部门/组目标、覆盖人数、负责人和版本 |
| `IndividualDenyChanged` | 知识库、个人、原因、负责人、有效期和版本 |
| `DataAdminAssigned` | 知识库、人员、负责人和角色版本 |
| `KnowledgeContentChanged` | 数据管理员、知识库、草稿版本和变更摘要 |
| `KnowledgePublished` | 数据管理员、稳定版本、索引版本和结果 |
| `KnowledgeSearched` | 人员、渠道、Agent 调用号、知识库集合、授权版本、结果数量和延迟 |

事件包含 `eventId`、`aggregateId`、`aggregateVersion`、`causationId`、`requestId` 和模式版本。事件至少一次投递，消费者按事件及聚合版本幂等；事件只报告已提交结果，不能替代在线授权。

## 15. 验收场景

| 编号 | 场景 | 预期结果 |
| --- | --- | --- |
| T01 | 体系 A 授权，体系 B 用户访问 | 拒绝且不发生跨体系继承 |
| T02 | 部门 A 授权，同体系部门 B 用户访问 | 拒绝 |
| T03 | 组 A 授权，同部门组 B 用户访问 | 拒绝 |
| T04 | 个人无上级授权但具有个人授权 | 允许本人检索 |
| T05 | 个人被显式拒绝但具有体系授权 | 拒绝，个人拒绝优先 |
| T06 | 人员从组 A 转入组 B | 旧组授权立即失效，只按新路径计算 |
| T07 | 隐藏知识库编号枚举 | 不泄露存在性，限速并审计 |
| T08 | 普通用户或负责人更新内容 | 返回 `KNOWLEDGE_UPDATE_FORBIDDEN` |
| T09 | 数据管理员并发更新同一草稿 | 过期版本请求返回 `VERSION_CONFLICT` |
| T10 | 新版本索引构建失败 | 用户继续检索上一稳定版本 |
| T11 | Code Agent 与发起人查询相同知识库 | 可见和可检索集合完全一致 |
| T12 | Agent 缺少有效发起人绑定 | 返回 `AGENT_ACTOR_BINDING_INVALID` |
| T13 | 发起人在 Agent 会话中途退出组 | 尚未提交结果停止返回，后续查询拒绝 |
| T14 | 重放旧组织版本的合法访问决定 | 返回 `ORGANIZATION_VERSION_CHANGED` |

## 16. 设计完成标准

- 设计中只存在知识库授权模块和知识库服务两个模块。
- 授权层级严格固定为体系、部门、组、个人四层。
- 不出现项目、仓库或 Agent 作为授权目标。
- 个人拒绝优先于全部继承允许。
- Code Agent 只继承发起人的最终有效权限。
- 知识库可见性与内容检索权限独立计算。
- 知识内容只能由数据管理员修改和发布。
- 每次目录查询和检索都复核当前身份、组织版本和授权状态。
- 所有副作用接口具备幂等、期望版本和状态查询语义。
