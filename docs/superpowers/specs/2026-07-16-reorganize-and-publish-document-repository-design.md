# 安全文档仓库目录整理与发布设计

## 1. 目标

将当前安全方案、需求、原型、设计过程和参考材料整理为面向阅读者的产品文档仓库；保持文档内容不变，修复移动产生的引用，并将结果提交、推送到 `git@github.com:gaohua-if/safety_doc.git`。

远程仓库当前无分支和提交，因此本地仓库以 `main` 作为首个分支，不需要合并远程历史。

## 2. 目标目录

```text
README.md
CONTEXT.md
docs/
├── final/          # 最终方案与书面汇报稿
├── requirements/   # 网关、知识库需求规格
├── prototypes/     # 可交互低保真原型
├── designs/        # 讨论设计与文档包设计
├── governance/     # 用户行为与数据访问安全治理方案
├── adr/            # 架构决策记录
├── plans/          # 编写、修订和迁移计划
└── references/     # PDF 等外部参考材料
```

`CONTEXT.md` 保留在仓库根目录，作为跨文档领域术语入口。根目录新增 `README.md`，作为面向读者的导航页。

## 3. 文件移动映射

| 当前文件或目录 | 目标位置 |
| --- | --- |
| `芯片设计公司AI平台最终安全设计方案.md` | `docs/final/` |
| `芯片设计公司AI安全建设方案-汇报简版.md` | `docs/final/` |
| `芯片设计公司AI Coding与知识库平台安全建设方案.md` | `docs/designs/` |
| `芯片研发数据异常访问监测与响应建设方案.md` | `docs/governance/` |
| `docs/superpowers/specs/*.md` | `docs/designs/` |
| `docs/superpowers/plans/*.md` | `docs/plans/` |
| `Agent 审计：从海量噪音中捞出真风险.pdf` | `docs/references/` |
| `docs/requirements/` | 保持不变 |
| `docs/prototypes/` | 保持不变 |
| `docs/adr/` | 保持不变 |

移动完成后删除空的 `docs/superpowers/` 目录。原文件名保持不变，避免不必要的中文标题重命名。

## 4. README 导航

`README.md` 包含：

1. 仓库定位和本期范围。
2. 推荐阅读顺序：最终方案 → 两份需求 → 两个原型。
3. 最终交付、治理、设计、计划、ADR 和参考资料的目录索引。
4. 关键边界摘要：网关与知识库需要实现，用户行为安全只作治理与后续能力。
5. 原型打开方式，说明 HTML 可直接用浏览器打开。

## 5. 引用修复规则

- 扫描全部 Markdown 和 HTML 中的相对文件路径，包括 Markdown 链接、代码格式路径和正文路径。
- 根据移动后的文件所在目录重新计算相对链接，不使用本机绝对路径。
- 总体方案中的配套文件引用必须全部可解析。
- 需求和原型内的需求编号不因目录整理而改变。
- 不修改已确认的授权、安全边界、需求编号或验收语义。

## 6. Git 与排除规则

新增 `.gitignore`，至少排除：

```gitignore
.DS_Store
.playwright-cli/
.superpowers/
```

Git 操作顺序：

1. 初始化仓库并使用 `main` 分支。
2. 配置远程 `origin` 为 `git@github.com:gaohua-if/safety_doc.git`。
3. 先提交本设计说明。
4. 完成目录迁移、README、引用修复和校验。
5. 提交整理结果。
6. 推送 `main` 并设置上游分支。

不使用强制推送，不删除远程历史。若推送前发现远程新增提交，则先停止并检查差异。

## 7. 验收标准

- 仓库根目录只保留 `README.md`、`CONTEXT.md`、`.gitignore` 和必要的 Git 元数据。
- 目标八个文档目录存在，文件分类与映射一致。
- 不跟踪 `.playwright-cli`、`.superpowers` 或 `.DS_Store`。
- 全部 Markdown 相对链接指向现存文件。
- 两份需求的 `US/FR/SR/AT` 编号数量保持不变。
- 两个原型 HTML 和 JavaScript 语法检查通过，需求引用仍可解析。
- Git 工作区提交后干净。
- 本地 `main` 与 `origin/main` 指向同一最终提交。
