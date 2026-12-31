# Avidant 用户手册

文档站使用 Mintlify。简体中文、繁体中文和英文页面分别位于 `zh/`、`zh-Hant/` 和 `en/`，图片位于 `images/`，导航由 [docs.json](./docs.json) 定义。首次阅读建议从[认识 Avidant](./zh/getting-started/overview.mdx)开始，[创建品牌](./zh/getting-started/account-and-init.mdx)后跟着教程[完成第一篇文章](./zh/tutorials/todo-to-published-article.mdx)。

## 多语言版本

目录中的 25 篇常驻文档均已提供[简体中文](./zh/getting-started/overview.mdx)、[繁體中文](./zh-Hant/getting-started/overview.mdx)和 [English](./en/getting-started/overview.mdx) 版本。各语言沿用相同的相对路径。另有 4 篇简体中文延伸阅读，保留原有网址。

快速开始的配图位于 `images/{语言}/quickstart/`，其他栏目通常使用 `images/{语言}/{栏目}/{页面名}/`。例如[《隐私与数据安全》](./zh/support/privacy-and-security.mdx)的配图位于 `images/{语言}/support/privacy-and-security/`。这些截图使用 Avidant 前端组件（`61c0b26c`）、系统模板和虚构的示例资料在本地渲染。更新时请分别切换为 `zh-CN`、`zh-TW` 和 `en-US`，检查按钮名称、示例文案与截图是否相符。

## 简体中文目录

29 篇文档沿用原有网址。侧栏包含 25 个常驻入口，另有 4 篇从相关正文进入。目录顺序由读者要完成的工作决定，文件夹只用于保存源文件。

| 区块 | 分组 | 常驻页数 | 用途 |
| --- | --- | --- | --- |
| 快速开始 | 直接展示 | 3 | 认识产品、创建品牌、完成第一次创作和发布 |
| 功能指南 | 文章创作与发布 | 6 | 从写作需求到审核、翻译和登记发布链接 |
| 功能指南 | 品牌知识库 | 2 | 管理多篇稿件共用的事实和表达规则 |
| 功能指南 | AI 搜索分析 | 4 | 研究选题、追溯回答和引用 |
| 功能指南 | 报告与内容策略 | 4 | 提交内部分析，再按需安排一批写作工作 |
| 设置与帮助 | 设置与计费 | 3 | 管理语言、数据源和账单 |
| 设置与帮助 | 帮助与参考 | 3 | 排查问题、查阅术语和了解隐私安排 |

## 延伸阅读

以下页面登记在隐藏分组，保留独立网址和返回功能页的链接。

| 入口 | 延伸页 |
| --- | --- |
| [创建与定稿报告](./zh/content/reports.mdx) | [检查已有文章还缺什么](./zh/tutorials/first-brand-and-report.mdx) |
| [创建与管理策略](./zh/strategy/actions.mdx) | [发现、策略与任务的关系](./zh/strategy/concepts-and-flow.mdx) |
| [生成与执行任务计划](./zh/strategy/todos.mdx) | [把编辑建议变成写作任务](./zh/tutorials/findings-to-plan.mdx) |
| [常见问题与排查](./zh/support/faq.mdx) | [按操作异常查找解决办法](./zh/support/troubleshooting.mdx) |

## 编辑与检查

- 产品概览交代平台全貌，首篇教程负责带读者做完一次创作。监测、报告和策略均可按需使用。涉及示例条款或模拟分析时，明确资料性质。
- 核对稿件中的说法请维护[证据与引用](./zh/content/evidence-and-writeback.mdx)。报告定稿时的知识写回规则集中在[报告页](./zh/content/reports.mdx)。文章对外发布与保存公开链接分两步说明。
- 标题下直接进入正文。操作页先给入口，概念页先讲含义。分享摘要使用 `og:description`，避免在页面上重复标题或首段。调整标题或段落时检查导航、跨页链接和小节锚点。新增延伸页时确保能从相关功能页进入并返回。
- 在本仓库根目录运行 `mint validate`、`mint broken-links`，用 `mint dev` 预览站点。发布前核对实际界面、套餐与法律文本，检查截图中的敏感信息。
- `_planning/` 记录早期提案，当前内容与阅读顺序以 MDX 和 `docs.json` 为准。

[官网](https://www.avidant.ai/) · [文档站](https://docs.avidant.ai/zh/getting-started/overview) · [联系我们](mailto:contact@avidant.ai)
