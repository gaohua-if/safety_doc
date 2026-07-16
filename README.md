# 芯片设计公司 AI 平台安全文档

本仓库汇总 AI 模型网关、企业知识库和用户行为安全治理相关的最终方案、需求规格、交互原型、设计记录与架构决策。

本期需要实现 AI 模型网关安全和企业知识库安全。用户行为安全仅作为治理与后续建设能力，不是本期开发模块，也不作为网关或知识库的上线依赖。

## 推荐阅读顺序

1. [最终安全设计方案](docs/final/芯片设计公司AI平台最终安全设计方案.md)
2. [AI 模型网关安全需求](docs/requirements/2026-07-16-ai-gateway-security-requirements.md)
3. [企业知识库安全需求](docs/requirements/2026-07-16-knowledge-base-security-requirements.md)
4. [AI 模型网关原型](docs/prototypes/ai-gateway-security-prototype.html)
5. [企业知识库原型](docs/prototypes/knowledge-base-access-prototype.html)

管理汇报可直接阅读[书面汇报简版](docs/final/芯片设计公司AI安全建设方案-汇报简版.md)。

## 目录说明

| 目录 | 内容 |
| --- | --- |
| [`docs/final/`](docs/final/) | 最终方案与书面汇报稿 |
| [`docs/requirements/`](docs/requirements/) | 网关与知识库需求规格 |
| [`docs/prototypes/`](docs/prototypes/) | 可交互低保真产品原型 |
| [`docs/designs/`](docs/designs/) | 已确认设计、讨论结果和文档包设计 |
| [`docs/governance/`](docs/governance/) | 用户行为和数据访问安全治理方案 |
| [`docs/adr/`](docs/adr/) | 架构决策记录 |
| [`docs/plans/`](docs/plans/) | 编写、修订和目录迁移计划 |
| [`docs/references/`](docs/references/) | PDF 等参考材料 |
| [`CONTEXT.md`](CONTEXT.md) | 领域术语和统一语言 |

## 核心安全边界

- 网关统一验证人员身份和模型权限；外部模型只能通过受控出口访问。
- 网关一期只把人员身份和最终 Prompt 作为可信输入，决策只有 `ALLOW/BLOCK`。
- 知识库授权固定为一级业务体系、部门、组、个人四层，个人显式拒绝优先。
- Code Agent 只能代表发起人访问知识库，不能拥有独立知识权限。
- 只有数据管理员可以维护和发布知识内容；知识库负责人负责访问治理。
- 用户行为风险分析只作为调查与治理能力，不能替代在线授权和确定性阻断。

## 查看原型

两个原型均为不依赖后端的单文件 HTML，可直接使用浏览器打开：

- `docs/prototypes/ai-gateway-security-prototype.html`
- `docs/prototypes/knowledge-base-access-prototype.html`

原型用于验证信息架构、角色权限、关键状态和需求追踪，不代表最终视觉品牌。
