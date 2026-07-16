# Data Access Monitoring Document Revision Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Revise the chip R&D abnormal data access monitoring proposal so it is technically implementable, measurable, governable, and suitable for internal project review.

**Architecture:** Keep the existing data-centric security direction while separating mandatory access controls from behavioral risk analytics. Expand the architecture to cover EDA-native data paths and controlled egress, then add measurable pilots, evidence preservation, privacy governance, and decision ownership.

**Tech Stack:** Markdown, Mermaid, JSON event schema, local text verification with `rg`.

## Global Constraints

- Modify only `/Users/crown1/workspce/code/knowledge_safety/docs/governance/芯片研发数据异常访问监测与响应建设方案.md` and this plan.
- Preserve the existing L0–L3 internal classification vocabulary while explicitly distinguishing it from statutory data categories.
- Do not bind the proposal to a specific vendor.
- Do not treat risk scoring as proof of malicious intent or as the sole basis for disciplinary action.
- Keep existing deterministic access controls active during any pilot shadow period.

---

### Task 1: Correct the technical trust boundaries

**Files:**
- Modify: `/Users/crown1/workspce/code/knowledge_safety/docs/governance/芯片研发数据异常访问监测与响应建设方案.md:29-222`
- Test: Markdown structure and required-term scans with `rg`

**Interfaces:**
- Consumes: Existing L0–L3 classification and data-centric access model.
- Produces: Threat model, crown-asset handling, EDA-native trust boundaries, controlled egress, and an expanded access-event schema.

- [x] **Step 1: Add threat actors and trust assumptions**

Add a threat-model table covering legitimate insiders, stolen identities, privileged administrators, service accounts, compromised compute nodes, contractors, supplier support, and audit-log tampering.

- [x] **Step 2: Add EDA-native data paths and controlled egress**

Extend the Mermaid architecture and prose to include SSH/PAM, NFS/SMB, schedulers, compute clusters, scratch storage, artifact repositories, network proxies, and an approved cross-domain exchange gateway.

- [x] **Step 3: Refine BYOD and crown-asset policy**

Define ordinary L3 versus crown assets and restrict crown assets to strongly managed devices, secure offices, or dedicated thin clients.

- [x] **Step 4: Expand the event schema and evidence requirements**

Add event identity, observation time, actor type, authentication context, device posture freshness, object version/hash, data direction, destination, decision reason, trace ID, and classification provenance.

- [x] **Step 5: Verify architecture coverage**

Run: `rg -n 'SSH|NFS|scratch|受控出区|皇冠资产|event_id|trace_id|不可变' docs/governance/芯片研发数据异常访问监测与响应建设方案.md`

Expected: Every listed term appears in the revised document.

### Task 2: Separate mandatory policy from behavioral analytics

**Files:**
- Modify: `/Users/crown1/workspce/code/knowledge_safety/docs/governance/芯片研发数据异常访问监测与响应建设方案.md:224-367`
- Test: Policy-precedence and terminology scans with `rg`

**Interfaces:**
- Consumes: Revised trust boundaries and event schema from Task 1.
- Produces: A two-track decision model, contextual clone detection, measurable risk scoring, and a qualified ROI model.

- [x] **Step 1: Define hard-policy precedence**

State that unauthorized identity, noncompliant device, gateway bypass, and forbidden egress are denied before risk scoring.

- [x] **Step 2: Restrict scoring to authorized anomalous activity**

Replace additive examples that double-count deterministic facts with grouped contextual signals and explicit score caps.

- [x] **Step 3: Refine clone and bulk-access rules**

Treat a legitimate first clone separately from multi-repository mirror, unusual ref scope, unapproved device, or external destination.

- [x] **Step 4: Qualify ROI assumptions**

Label 70/20/10 as an initial allocation hypothesis and add three-year TCO/ALE scenario analysis requirements.

- [x] **Step 5: Verify decision consistency**

Run: `rg -n '硬策略|不进入风险评分|首次 clone|初始投入假设|三年 TCO' docs/governance/芯片研发数据异常访问监测与响应建设方案.md`

Expected: Mandatory control precedence, clone context, and qualified ROI language are present.

### Task 3: Make the pilot and governance reviewable

**Files:**
- Modify: `/Users/crown1/workspce/code/knowledge_safety/docs/governance/芯片研发数据异常访问监测与响应建设方案.md:369-539`
- Test: Pilot, compliance, and reference scans with `rg`

**Interfaces:**
- Consumes: Two-track decision model from Task 2.
- Produces: A measurable pilot, operational capacity model, privacy-impact gate, evidence chain, RACI, statutory mapping, and updated references.

- [x] **Step 1: Replace the two-week baseline assumption**

Require at least one representative R&D cycle or historical replay, with role-, phase-, and workload-specific baselines. Keep only new medium-confidence rules in shadow mode.

- [x] **Step 2: Add independent detection truth sets**

Use historical replay, synthetic cases, red-team tests, and independently defined denominators to measure recall, precision, bypass rate, false blocking, and recovery time.

- [x] **Step 3: Define privacy and evidence gates**

Add a lawful-basis matrix, employee-rulemaking and notice process, personal-information impact assessment, human review, immutable evidence, chain of custody, and retention controls.

- [x] **Step 4: Add decision ownership and regulatory mapping**

Add RACI, four-eyes approval, emergency access, statutory-category mapping, vendor processing and cross-border controls, and minimized HR risk flags.

- [x] **Step 5: Update references and verify completeness**

Run: `rg -n '影子模式|真值集|个人信息保护影响评估|交接链|RACI|劳动合同法|工业和信息化领域数据安全管理办法' docs/governance/芯片研发数据异常访问监测与响应建设方案.md`

Expected: Every listed governance and pilot term appears in the revised document.

### Task 4: Review and hand off the completed revision

**Files:**
- Modify: `/Users/crown1/workspce/code/knowledge_safety/docs/governance/芯片研发数据异常访问监测与响应建设方案.md`
- Test: Whole-document section and contradiction scans

**Interfaces:**
- Consumes: Revised document from Tasks 1–3.
- Produces: A consistent v1.1 document ready for stakeholder review.

- [x] **Step 1: Verify all expected sections**

Run: `rg '^## ' docs/governance/芯片研发数据异常访问监测与响应建设方案.md`

Expected: The document contains architecture, policy, analytics, ROI, pilot, governance, compliance, selection, conclusion, and references sections.

- [x] **Step 2: Scan for superseded wording**

Run: `rg -n '非法设备|前两周只记录不阻断|确定性违规自动阻断率.*100%|重大误阻断.*0 个' docs/governance/芯片研发数据异常访问监测与响应建设方案.md`

Expected: No matches.

- [x] **Step 3: Perform the required change review**

Review the revised Markdown for technical correctness, internal consistency, measurable acceptance criteria, privacy safeguards, and reference completeness.

- [x] **Step 4: Commit if repository metadata exists**

Run: `git rev-parse --is-inside-work-tree`

Expected: If true, commit the document and plan; if false, report that the workspace is not a Git repository and do not fabricate a commit.
