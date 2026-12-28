# Avidant Docs

> Avidant 用户手册 · 中文版 v0.1

Avidant 是面向 AI 搜索（GEO）的 **Evidence-led GEO content platform**：将品牌知识、AI 搜索观察、证据与人工审核连接到同一条工作链，帮助团队交付值得写、代表品牌、有据可查的报告与文章。

本仓库是 Avidant 的官方文档源码，使用 [Mintlify](https://mintlify.com/) 构建，仓库结构与 [bianjieai/genaura-docs](https://github.com/bianjieai/genaura-docs) 保持一致：`docs.json` 定义站点与导航，`zh/` 存放中文页面，`images/` 存放品牌与图片资源。

## 当前状态

- **文档版本**：v0.1 中文初稿，共 43 个页面（含文档首页）。
- **编写依据**：Avidant 官网公开内容（www.avidant.ai）与产品原型 v1.0–v1.0.2 的界面、需求和规则记录。
- **就绪程度**：内容架构与页面初稿已落库；**产品功能状态、指标公式、计费规则与部分原型交互仍待产品/数据/法务负责人签核**。尚未完成真实上线走查、截图补充与英文版同步。
- **不得把初稿当作上线承诺**：页面中对原型能力的“待确认”、对 Reserved 能力的说明、以及对效果与自动化的限制，都是有意保留的边界。

## 文档架构

本仓库延续内容架构提案的六栏结构，并使用 Mintlify 的嵌套分组呈现“操作指南”的六个工作阶段：

```text
zh/
├── index.mdx                              # 文档首页
├── getting-started/                       # 快速开始（3）
│   ├── overview.mdx
│   ├── account-workspace.mdx
│   └── interface-overview.mdx
├── concepts/                              # 核心概念（6）
│   ├── how-avidant-works.mdx
│   ├── brand-knowledge.mdx
│   ├── evidence-and-citations.mdx
│   ├── ai-search-analysis.mdx
│   ├── report-finding-campaign-todo.mdx
│   └── content-lifecycle.mdx
├── guides/                                # 操作指南（21）
│   ├── home/                              # 开始工作（1）
│   ├── brand/                             # 品牌与知识（5）
│   ├── analysis/                          # AI 搜索与报告（1）
│   ├── reports/                           # AI 搜索与报告（4）
│   ├── planning/                          # 发现、策略与任务（4）
│   ├── content/                           # 创作与发布（4）
│   └── account/                           # 账户与用量（2）
├── tutorials/                             # 实战教程（3）
├── reference/                             # 参考（6）
├── faq.mdx                                # 支持（3）
├── troubleshooting.mdx
└── glossary.mdx
```

- **快速开始**：建立全局认识，找到进入产品的第一步。
- **核心概念**：先理解品牌知识、证据、AI 搜索分析、对象关系与生命周期。
- **操作指南**：按工作阶段组织的具体任务；每页包含目标、前置条件、操作步骤、结果确认与边界。
- **实战教程**：从首个品牌到第一份报告、从报告到任务计划、从 Todo 到已发布文章。
- **参考**：指标口径、模板、发布平台、功能状态、套餐与 Credits、数据隐私。
- **支持**：FAQ、按症状排障、中英术语对照。

完整的架构判断、页面模板、写作规则与治理方案见 [`_planning/content-architecture.md`](./_planning/content-architecture.md)；逐页的读者任务、前置条件与链接目标见 [`_planning/page-inventory.csv`](./_planning/page-inventory.csv)。

## 本地预览与发布

1. 将本仓库连接到 Mintlify（项目根目录为文档根目录，入口配置为 `docs.json`）。
2. 或在安装 Mintlify CLI 后，在仓库根目录运行：

   ```bash
   mint dev
   ```

   `mint validate` 可检查 `docs.json` 与导航结构，`mint broken-links` 可检查站内链接。**本仓库在创建时未运行 Mintlify CLI 或线上部署**，这些检查需在具备 Mintlify 权限的环境补跑。

## 编辑与贡献

- 页面使用 MDX，每页开头保留 `title` 与 `description` frontmatter；正文使用简洁的 Markdown。
- 新增或移动页面时，同时更新 `docs.json` 的导航与所有入站链接；不要留下孤立页面。
- 统一使用[术语表](./zh/glossary.mdx)中的词汇：`Campaign` 中文为“策略”（不是广告活动），`Todo` 中文为“任务”，`Finding` 为“发现”，`Article` 为“文章”。
- 写作前先确认来源与能力状态：**未上线的能力不写成操作步骤**；Preview/Reserved 必须标注并链接到[功能状态](./zh/reference/feature-status.mdx)。
- 不写效果保证（AI 提及/引用/排名、流量、线索或收入），不把“有来源”写成“自动核真”，不把人工发布登记写成“自动发布”。
- 示例与截图只能来自自有授权演示环境，仿真数据需明确标注；不得使用未公开客户材料或真实账号隐私。
- 涉及价格、配额、法律条款时，链接官网权威页面，不在正文硬编码易变数字。

## 当前缺口与下一步

| 项目 | 状态 | 说明 |
| --- | --- | --- |
| 产品功能状态签核 | not_run | 逐项确认原型能力与正式上线状态；更新功能状态页 |
| 指标口径签核 | not_run | RF-01 的公式、分母与空值规则待数据/产品确认 |
| 真实界面截图与走查 | not_run | P0 指南需按上线版本补充真实截图并完成任务走查 |
| 英文版同步 | 未开始 | 英文是目标市场主版本；当前仅中文版，后续使用同一 page ID 增加 `en/` 与 `docs.json` 语言配置 |
| Mintlify 线上预览 | not_run | 尚未连接 Mintlify 项目、未配置自定义文档域名 |
| 计费与法务内容复核 | not_run | 参考页的计费与隐私摘要需产品/法务确认生效版本 |

## 联系与法务

- 联系邮箱：[contact@avidant.ai](mailto:contact@avidant.ai)
- 官网：[www.avidant.ai](https://www.avidant.ai/)
- 法律文本：[Privacy Policy](https://www.avidant.ai/privacy) · [Terms of Service](https://www.avidant.ai/terms) · [Cookie policy](https://www.avidant.ai/cookies)
