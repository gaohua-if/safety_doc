# 安全文档仓库目录整理与发布实施计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 将现有安全文档整理到统一产品文档目录，修复全部相对引用，提交并推送到空的 GitHub 仓库。

**Architecture:** 根目录只提供仓库入口和领域词汇，具体文档按最终交付、需求、原型、设计、治理、ADR、计划和参考材料分类。迁移保持文件名和内容语义不变，通过 README 建立阅读入口，并在推送前校验链接、编号、原型和 Git 状态。

**Tech Stack:** Git、Markdown、HTML/CSS/JavaScript、POSIX shell、Python 标准库、Node.js 语法检查。

## Global Constraints

- 目标分支固定为 `main`，远程固定为 `git@github.com:gaohua-if/safety_doc.git`。
- 不使用强制推送，不覆盖远程新增历史。
- 保留现有中文文件名，不修改安全边界、需求编号、验收语义或原型行为。
- `CONTEXT.md` 保留在根目录；根目录新增 `README.md` 和 `.gitignore`。
- `.playwright-cli/`、`.superpowers/` 和 `.DS_Store` 不进入 Git。
- 移动后必须修复全部 Markdown 相对链接，不写入本机绝对路径。
- 两份需求的编号数量保持 `US=10、FR=20、SR=16、AT=16`。
- 两个原型必须继续通过 HTML、JavaScript 和需求引用检查。
- 推送前再次执行 `git ls-remote`；若远程出现未知提交，停止推送并检查差异。

---

## 文件结构

| 路径 | 责任 |
| --- | --- |
| `README.md` | 仓库定位、阅读顺序、目录索引和原型打开方式 |
| `.gitignore` | 排除本地工具产物和系统文件 |
| `CONTEXT.md` | 跨文档领域术语和统一语言 |
| `docs/final/` | 最终安全方案和书面汇报稿 |
| `docs/requirements/` | 网关与知识库需求规格 |
| `docs/prototypes/` | 网关与知识库交互原型 |
| `docs/designs/` | 已确认设计、设计过程和初始总体方案 |
| `docs/governance/` | 用户行为与数据访问治理方案 |
| `docs/adr/` | 架构决策记录 |
| `docs/plans/` | 实施与修订计划 |
| `docs/references/` | PDF 参考材料 |

---

### Task 1: 创建目录、入口和排除规则

**Files:**
- Create: `.gitignore`
- Create: `README.md`
- Create: `docs/final/`
- Create: `docs/designs/`
- Create: `docs/governance/`
- Create: `docs/plans/`
- Create: `docs/references/`

**Interfaces:**
- Consumes: 已确认的目录整理设计和现有文件清单。
- Produces: 后续迁移的目标目录、读者入口和 Git 排除规则。

- [ ] **Step 1: 创建目标目录**

  Run:

  ```bash
  mkdir -p docs/final docs/designs docs/governance docs/plans docs/references
  ```

  Expected: 五个目录存在，现有 `docs/requirements`、`docs/prototypes`、`docs/adr` 不变。

- [ ] **Step 2: 创建 `.gitignore`**

  文件内容固定为：

  ```gitignore
  .DS_Store
  **/.DS_Store
  .playwright-cli/
  .superpowers/
  ```

- [ ] **Step 3: 创建 README 导航**

  README 必须包含以下相对链接：

  ```markdown
  - [最终安全设计方案](docs/final/芯片设计公司AI平台最终安全设计方案.md)
  - [书面汇报简版](docs/final/芯片设计公司AI安全建设方案-汇报简版.md)
  - [AI 模型网关安全需求](docs/requirements/2026-07-16-ai-gateway-security-requirements.md)
  - [企业知识库安全需求](docs/requirements/2026-07-16-knowledge-base-security-requirements.md)
  - [AI 模型网关原型](docs/prototypes/ai-gateway-security-prototype.html)
  - [企业知识库原型](docs/prototypes/knowledge-base-access-prototype.html)
  ```

  README 同时说明用户行为安全位于 `docs/governance/`，本期不作为实现模块。

- [ ] **Step 4: 检查入口文件**

  Run:

  ```bash
  test -s README.md && test -s .gitignore && \
  rg -n '最终安全设计方案|AI 模型网关安全需求|企业知识库安全需求|用户行为安全' README.md
  ```

  Expected: README 和 `.gitignore` 非空，四类入口均可检索。

---

### Task 2: 移动文件并清理旧目录

**Files:**
- Move: `芯片设计公司AI平台最终安全设计方案.md` → `docs/final/芯片设计公司AI平台最终安全设计方案.md`
- Move: `芯片设计公司AI安全建设方案-汇报简版.md` → `docs/final/芯片设计公司AI安全建设方案-汇报简版.md`
- Move: `芯片设计公司AI Coding与知识库平台安全建设方案.md` → `docs/designs/芯片设计公司AI Coding与知识库平台安全建设方案.md`
- Move: `芯片研发数据异常访问监测与响应建设方案.md` → `docs/governance/芯片研发数据异常访问监测与响应建设方案.md`
- Move: `docs/superpowers/specs/*.md` → `docs/designs/`
- Move: `docs/superpowers/plans/*.md` → `docs/plans/`
- Move: `Agent 审计：从海量噪音中捞出真风险.pdf` → `docs/references/Agent 审计：从海量噪音中捞出真风险.pdf`
- Remove when empty: `docs/superpowers/`

**Interfaces:**
- Consumes: Task 1 的目标目录。
- Produces: 设计说明中的最终文件布局，供链接修复和 README 引用。

- [ ] **Step 1: 移动根目录交付和治理文档**

  Run:

  ```bash
  mv 芯片设计公司AI平台最终安全设计方案.md docs/final/
  mv 芯片设计公司AI安全建设方案-汇报简版.md docs/final/
  mv '芯片设计公司AI Coding与知识库平台安全建设方案.md' docs/designs/
  mv 芯片研发数据异常访问监测与响应建设方案.md docs/governance/
  mv 'Agent 审计：从海量噪音中捞出真风险.pdf' docs/references/
  ```

  Expected: 五个根目录文件均出现在目标目录。

- [ ] **Step 2: 移动设计与计划**

  Run:

  ```bash
  mv docs/superpowers/specs/*.md docs/designs/
  mv docs/superpowers/plans/*.md docs/plans/
  rm -f docs/superpowers/.DS_Store
  rmdir docs/superpowers/specs docs/superpowers/plans docs/superpowers
  ```

  Expected: `docs/superpowers` 不再存在，全部 Markdown 已进入 `docs/designs` 或 `docs/plans`。

- [ ] **Step 3: 检查目标目录文件数量**

  Run:

  ```bash
  test "$(find docs/final -type f | wc -l | tr -d ' ')" -eq 2
  test "$(find docs/governance -type f | wc -l | tr -d ' ')" -eq 1
  test "$(find docs/references -type f | wc -l | tr -d ' ')" -eq 1
  test ! -e docs/superpowers
  ```

  Expected: 全部命令返回 `0`。

---

### Task 3: 修复引用并执行内容验收

**Files:**
- Modify: `README.md`
- Modify: `docs/final/芯片设计公司AI平台最终安全设计方案.md`
- Modify: `docs/designs/*.md`
- Modify: `docs/plans/*.md`
- Verify: `docs/requirements/*.md`
- Verify: `docs/prototypes/*.html`

**Interfaces:**
- Consumes: Task 2 的最终路径。
- Produces: 无断链的 Markdown 文档和语义不变的需求/原型。

- [ ] **Step 1: 扫描旧路径引用**

  Run:

  ```bash
  rg -n 'docs/superpowers/|芯片设计公司AI平台最终安全设计方案\.md|芯片研发数据异常访问监测与响应建设方案\.md' \
    --glob '*.md' --glob '*.html' .
  ```

  Expected: 输出只包含需要修复的旧路径和文件名引用；逐项按新目录更新。

- [ ] **Step 2: 修复总体方案的配套链接**

  `docs/final/芯片设计公司AI平台最终安全设计方案.md` 中链接固定为：

  ```text
  ../designs/2026-07-16-ai-gateway-security-design.md
  ../designs/2026-07-16-knowledge-base-access-design.md
  ../governance/芯片研发数据异常访问监测与响应建设方案.md
  ../plans/2026-07-16-revise-data-access-monitoring-plan.md
  ../designs/2026-07-16-final-ai-security-document-package-design.md
  ../requirements/2026-07-16-ai-gateway-security-requirements.md
  ../requirements/2026-07-16-knowledge-base-security-requirements.md
  ../prototypes/ai-gateway-security-prototype.html
  ../prototypes/knowledge-base-access-prototype.html
  ```

- [ ] **Step 3: 修复设计和计划中的路径**

  将 `docs/superpowers/specs/` 替换为 `docs/designs/`，将 `docs/superpowers/plans/` 替换为 `docs/plans/`；从 `docs/designs/` 或 `docs/plans/` 指向需求、原型或治理文档时使用 `../requirements/`、`../prototypes/`、`../governance/`。

- [ ] **Step 4: 校验全部 Markdown 链接**

  Run:

  ```bash
  python3 - <<'PY'
  import re
  from pathlib import Path
  failures=[]
  for p in Path('.').rglob('*.md'):
      if any(part.startswith('.') for part in p.parts):
          continue
      text=p.read_text(encoding='utf-8')
      for target in re.findall(r'\[[^]]+\]\(([^)#]+)(?:#[^)]+)?\)',text):
          if '://' in target or target.startswith('mailto:'):
              continue
          resolved=(p.parent/target).resolve()
          if not resolved.exists():
              failures.append((str(p),target))
  assert not failures, failures
  print('Markdown links: PASS')
  PY
  ```

  Expected: 输出 `Markdown links: PASS`。

- [ ] **Step 5: 校验需求编号与原型**

  Run:

  ```bash
  python3 - <<'PY'
  import re
  from pathlib import Path
  for prefix,req,proto in [
      ('GW',Path('docs/requirements/2026-07-16-ai-gateway-security-requirements.md'),Path('docs/prototypes/ai-gateway-security-prototype.html')),
      ('KB',Path('docs/requirements/2026-07-16-knowledge-base-security-requirements.md'),Path('docs/prototypes/knowledge-base-access-prototype.html')),
  ]:
      rt=req.read_text(encoding='utf-8'); pt=proto.read_text(encoding='utf-8')
      expected={'US':10,'FR':20,'SR':16,'AT':16}
      got={k:len(set(re.findall(rf'{prefix}-{k}-\d{{3}}',rt))) for k in expected}
      assert got==expected,(prefix,got)
      defined=set(re.findall(rf'{prefix}-(?:FR|SR)-\d{{3}}',rt))
      used=set(re.findall(rf'{prefix}-(?:FR|SR)-\d{{3}}',pt))
      assert used and used<=defined,(prefix,used-defined)
  print('Requirement trace: PASS')
  PY
  for f in docs/prototypes/*.html; do
    python3 -c 'import re,sys,pathlib; print("\n".join(re.findall(r"<script[^>]*>([\s\S]*?)</script>",pathlib.Path(sys.argv[1]).read_text(),re.I)))' "$f" | node --check -
  done
  ```

  Expected: 输出 `Requirement trace: PASS`，两个 Node.js 语法检查返回 `0`。

---

### Task 4: 提交并推送整理结果

**Files:**
- Stage: `.gitignore`
- Stage: `README.md`
- Stage: `CONTEXT.md`
- Stage: `docs/**`

**Interfaces:**
- Consumes: Tasks 1～3 的最终布局和校验结果。
- Produces: 干净的本地 `main` 和与其一致的 `origin/main`。

- [ ] **Step 1: 确认排除规则和待提交内容**

  Run:

  ```bash
  git status --short --ignored
  git check-ignore .playwright-cli .superpowers docs/superpowers/.DS_Store
  ```

  Expected: 三类临时路径显示为 ignored，不出现在待提交文件中。

- [ ] **Step 2: 检查远程仍为空**

  Run:

  ```bash
  test -z "$(git ls-remote origin HEAD)"
  ```

  Expected: 返回 `0`；若非空，停止并检查远程历史。

- [ ] **Step 3: 提交目录整理**

  Run:

  ```bash
  git add .gitignore README.md CONTEXT.md docs
  git status --short
  git diff --cached --check
  git commit -m "docs: organize security documentation"
  ```

  Expected: 提交成功且不包含空白错误。

- [ ] **Step 4: 推送 `main`**

  Run:

  ```bash
  git push -u origin main
  ```

  Expected: 创建 `origin/main` 并设置上游分支。

- [ ] **Step 5: 验证本地和远程一致**

  Run:

  ```bash
  test -z "$(git status --short)"
  test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)"
  git log --oneline --decorate -3
  ```

  Expected: 工作区干净，本地与远程提交相同，日志包含设计、计划和目录整理提交。
