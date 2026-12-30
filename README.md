# Avidant 中文用户手册

本仓库使用 Mintlify 构建。站点导航在 [docs.json](./docs.json)，中文页面在 `zh/`，截图与品牌资源在 `images/`。

手册围绕品牌团队怎样选题、写稿、审核和发布内容组织。首次使用时，先[创建品牌并确认基础报告](./zh/getting-started/account-and-init.mdx)，再跟随[第一篇产品问答](./zh/tutorials/todo-to-published-article.mdx)完成一次写作。选题研究、分析报告和策略规划可以按需使用。

## 阅读顺序

中文手册共 29 页。目录按读者任务组织，保留既有页面路径。以下顺序与站点导航一致。

| 栏目 | 篇数 | 读者要完成的工作 |
| --- | --- | --- |
| 快速开始 | 3 | 了解平台，创建品牌，选择工作语言和目标市场语言 |
| 内容创作与发布 | 8 | 提出需求，选模板，准备品牌资料，撰写、审核、翻译并发布文章 |
| 实战教程 | 3 | 发布第一篇问答，检查已有内容，安排下一轮写作 |
| 选题与 AI 搜索分析 | 5 | 查看买家问题、原始回答、引用页面和官网搜索表现 |
| 报告与内容规划 | 5 | 撰写和审核报告，将值得跟进的发现整理成写作任务 |
| 支持 | 5 | 查常见问题、排障办法、术语、用量和隐私说明 |

`_planning/` 中的架构提案和页面清单记录了早期方案。当前页面以 `docs.json` 和实际 MDX 文件为准。

## 编辑与检查

- 概览介绍产品用途和创作流程。功能页解释使用条件、操作及结果。贯穿多个功能的案例放在实战教程中，模拟资料须明确标注。
- 区分随任务上传的附件、团队共享的品牌资料和当前文档的证据。明确助手准备什么、作者核实什么、何时需要人工确认。
- 统一使用[术语表](./zh/support/glossary.mdx)中的名称。文章发布要说明外部平台发文和回到 Avidant 登记链接两个步骤。
- 每页保留 `title` 和 `description`。新增或移动页面时，同步更新导航与站内链接。安装 Mintlify CLI 后，在仓库根目录用 `mint dev` 本地预览，用 `mint validate` 和 `mint broken-links` 检查配置和链接。

## 发布前复核

中文稿依据品牌定位资料、现有产品说明和原型整理。功能可用范围、指标口径、计费和法律文本仍需按正式版本复核。发布前需核对截图授权和隐私、在真实产品中走查任务，并检查 Mintlify 渲染结果。英文版尚待同步。

## 联系与法务

- 联系邮箱：[contact@avidant.ai](mailto:contact@avidant.ai)
- 官网：[www.avidant.ai](https://www.avidant.ai/)
- 法律文本：[Privacy Policy](https://www.avidant.ai/privacy) · [Terms of Service](https://www.avidant.ai/terms) · [Cookie policy](https://www.avidant.ai/cookies)
