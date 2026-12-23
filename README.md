# 画室 · Atelier

为 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 设计的个人绘图工作台。选中一张图，就能回到对应的提示词、当时的评价和前后版本，决定下一版要改什么。

**公开仓库：设计文档与离线原型。** 原型不登录 ChatGPT，不发起模型请求，也不读取真实聊天记录。2026-12-23 审计的本地开发版已实现部分 Host 和 Client 功能；本次仅发布审计与规划，不包含该实现或安装包。

**开发入口：** [独立审计报告](docs/AUDIT-2026-12-23.md) · [后续开发卡片 6–26](docs/DEVELOPMENT-CARDS.md) · [最初交接与 A0 验收](docs/HANDOFF.md)。已有本地实现请从 **Card 6：持久化与测试隔离** 开始，不要根据早期交接重复搭建。

[下载原型与文档 ZIP](https://github.com/Sakauma/dsh-atelier/archive/refs/heads/main.zip) · [原型源码](prototype/index.html) · [产品规格](docs/PRD.md) · [技术验证清单](docs/ROADMAP.md#phase-0)

![画室离线原型：按项目、评分与模型浏览插画，选择历史版本继续创作](docs/gallery.png)

## 先试一轮

解压后双击 **`prototype/index.html`**，用新版 Chrome 或 Edge 打开即可。单文件内置 24 张示例插画、图标和模板，无需安装依赖。GitHub 文件页展示源码，下载到本地才能操作。

1. **比两版图。** 在「全部图片」点第一张肖像，进入「对比」。固定 A，用方向键切换 B，查看完整词中光线和色彩的差异。选中文字可合并到草稿，不改原档。
2. **自己评图。** 返回详情，输入 0–100 分和一句意见，比如「背景再亮一点，侧脸不要变」。点「交给 1214」整理意见，或直接选「与 GPT 讨论」。
3. **逐步确认。** 预览写词请求，确认后采纳示例回复，编辑草稿，再预览生图会话实际会收到的文字。改词后生成新版本；在详情点「同词重抽」只增加候选，例如 V4.1 → V4.2。
4. **整理旧作。** 在「关联整理」拖动或点选一条词与一张图，试试撤销、按序配对与保存为序列。回到画廊可批量选择、收藏、加标签、回收和恢复。
5. **反推提示词。** 在「图片反推」选择示例图或本地图片。每轮模拟新会话，返回预写英文示例，不识别图片内容。可复制或主动带入写词草稿。

原型用内置 SVG 插画演示版本变化。**刷新会重置**草稿、评分、所选图片、会话和模板编辑；仅界面主题、布局与缩略图尺寸尝试保存在浏览器本地。正式版的独立图库与 SQLite 存储见数据模型。

## 三个上下文，分别确认

| 上下文 | 这一步做什么 | 什么会进入下一步 |
| --- | --- | --- |
| A · DSH / 1214 | 把自然语言需求或反馈整理成写词指令，推理强度可调。评价由创作者完成。 | 选中的指令，只带入输入框。可以跳过 A。 |
| B · ChatGPT 写词 | 讨论、修改或定稿。 | 只有主动采纳的内容进入草稿。 |
| C · ChatGPT 生图 | 同一序列复用另一条独立对话，接收确认过的内容。 | 一张输出图对应一份记录，保留完整词和实发内容。 |

反推另开一次性对话。历史导入与绑定原会话是两个操作：前者整理已有记录，后者需要核实真实对话身份。

**验证边界：** [Phase 0](docs/ROADMAP.md#phase-0) 的本地探针已取得部分实机证据。GPT-6.2 Sol · Instant 与 GPT-6.3 Astra · Light 是目标预设；读到页面标签不代表已能选择并核验档位。本地任务冻结已通过主路径测试，真实发送仍待单独验收。

## 设计文档

| 文件 | 适合查什么 |
| --- | --- |
| [产品需求](docs/PRD.md) | 角色、工作流、首版范围、八轮决策索引 |
| [交互规范](docs/UI-SPEC.md) | DSH 三个入口、画廊、编辑、对比、批量操作 |
| [提示词设计](docs/PROMPT-DESIGN.md) | 如何把意见交给 1214、GPT 如何接力、[六套默认模板](templates/defaults.json) |
| [技术架构](docs/ARCHITECTURE.md) | Host / Client 责任、网页桥接、确认和故障恢复 |
| [数据模型](docs/DATA-MODEL.md) | 版本、来源、配对、去重、SQLite 建表与样例 |
| [路线与验收](docs/ROADMAP.md) | 哪些能力必须实机验证，何时可以日用 |

## 参考项目

独立开发，不要求安装以下插件。参考的是各自擅长的环节，而非将多个插件直接捆绑。

- [dsh-image-gen](https://github.com/shanliuling/dsh-image-gen)：画廊、工作台、收藏和图片管理。画室优先解决「这张图对应哪次确认、下一版从哪改」。
- [GPT2DSH](https://github.com/coolcoldplay/GPT2DSH)：浏览和转换 ChatGPT 导出档案。归档后仍需核验分支、输出附件与提示词的对应关系。
- [dsh-subscription-plugin](https://github.com/HuaiminHuang/dsh-subscription-plugin)：模型选择、思考强度和独立生图工具。订阅接入与复用指定网页会话分别验收。
- [dsh-plugin-dsweb-harness](https://github.com/HAN-050917/dsh-plugin-dsweb-harness)：真实网页历史与 DSH 侧栏协作的交互参考，其目标服务是 DeepSeek。

## 许可

项目沿用 [GNU AGPL v3](LICENSE)。原型内嵌的 [Lucide](https://lucide.dev/) 图标保留各自许可声明，见 HTML 文件末尾。
