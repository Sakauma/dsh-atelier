# 画室 · 技术架构

[项目首页](../README.md) · [产品需求](PRD.md) · [交互规范](UI-SPEC.md) · [数据模型](DATA-MODEL.md) · [提示词](PROMPT-DESIGN.md) · [实施路线](ROADMAP.md)

**设计基线：** Windows 桌面版 DeepSeek Harness（DSH）`0.3.0-rc.4`。本文是开发约定，不是接入成功报告。[离线原型](../prototype/index.html)只演示操作。下文的 `Atelier*`、`WebBridge` 等名称是本项目拟定的接口，不是 DSH 已提供的服务。

## 1. 核心取舍

建立独立的 `dsh-atelier` 组合包。一个包同时交付 Host 和 Client，内部按职责划分模块。**用户决定何时发送，Host 记录发送的确切内容，图库依据已核对的结果归档。** 跨会话传递靠用户采纳草稿，不靠几个模型共享聊天记录。

| 环节 | 上下文归属 | 本轮接收的内容 | 生效边界 |
| --- | --- | --- | --- |
| A · 1214 | 当前 DSH 会话 | T01 输入，或 T02 的当前完整词与用户评价 | 仅转译用户的明确意图；不替用户看图打分。可跳过 |
| B · GPT 写词 | 每个序列绑定一条真实的 ChatGPT 对话 | 自由讨论，或确认过的 T03/T04/T05 | 回复留在 B，采纳后才更新草稿；讨论本身不产生图像版本 |
| C · GPT 生图 | 同一序列的另一条真实 ChatGPT 对话 | 经确认的实际发送文本与明确勾选的参考图 | 不附带 A/B 的讨论、评分、译文或 UI 控制字段 |
| T06 · 反推 | 每次新建一条独立网页对话 | 用户选定的一张图片和反推模板 | 只取文字；可另存、复制、送入草稿。结果标为反推，不改原词 |

A 仍有原 DSH 会话的既有上下文；上表指**插件新增**的载荷。导入、比较、评分、收藏、自动保存草稿均不触发模型调用。发给 A 做翻译、让 B 整理草稿、发到 C 和 T06 上传各需要一次明确操作。

## 2. 运行边界与依赖

```mermaid
flowchart LR
  UI["DSH 原生三入口"] -->|命令 / 订阅| H["Host · AtelierService"]
  H --> A["当前 DSH Agent · 1214"]
  H --> W["WebBridge · 待实测"]
  W --> B["GPT 写词 B"]
  W --> C["GPT 生图 C"]
  W --> R["反推 · 新会话"]
  H --> DB[("SQLite 资产与任务")]
  H --> F["本地原图与缩略图"]
  I["只读导入器"] --> H
  P["DSH 会话投影"] --> H
```

- **Client** 持有视图状态：选中项、筛选、排序、缩放、比较基准、滚动位置。按数据修订号订阅，多个入口共享同一份业务状态。编辑中的文字可暂存；Host 回执确认后才显示“已保存”。
- **AtelierService** 统一处理草稿、绑定、发送、收图、评价、关联、导入、导出、撤销及回收。通过宿主允许的命令或远程入口供界面调用；适合 Agent 的读操作、生成草稿等走同一服务。确认发送、扩大授权、永久删除只能由用户触发。符合 [DSH 用户操作与工具约定](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/preset/agent-preset/skills/dsh-doc/references/user-actions.md#L5-L15)。
- **WebBridge** 只处理用户为画室单独登录的浏览器环境，不接管日常浏览器。桥接失败时本地资产仍可访问。模拟桥只在开发测试可用，必须显著标明；生产中的故障不切成模拟结果。
- **资产服务** 持有唯一数据库写入通道、文件目录和缩略图任务。网页或 DSH 的临时图片地址仅用于读取；取得、校验并持久化后才算已归档。原图可用性、手动修正、去重与备份见[数据模型](DATA-MODEL.md)。
- **插件协作** 优先消费明确公开的服务定义，其次是当前 Agent 获准调用的已注册工具。工具是否可见由 [DSH 工具注册表](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/core/tools/README.md#L24-L36)及调用上下文决定。第三方插件未安装或版本不匹配时隐藏可选入口，不影响主流程。

参考 [img-gen 的图库、收藏与批量管理](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/gallery-view.tsx#L419-L466)及[图像元数据](https://github.com/shanliuling/dsh-image-gen/blob/1386e951c4b3a3cbb2aad7950470bea9107cfc4f/src/client/gallery-store.ts#L1-L54)。不读写其私有 IndexedDB、不导入其 React 组件，不把它的 `generate_image` 订阅工具当作网页原会话。后续若直接引入第三方源文件，先核对该版本许可、依赖及声明要求。

## 3. 挂载到 DSH

| 位置 | 集成约定 | 体验 |
| --- | --- | --- |
| 全局 | [`sidebar.panellist` 与 `main`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/client/ui-sidebar/README.zh.md#L42-L44) 共用 `dsh-atelier` 键 | 无会话也能查看个人库，按需切到当前工作区 |
| 会话 | 注册独立的 [`conversation.view`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/docs/subsystems/slots.zh.md#L192-L220) 入口 | 当前 DSH 会话关联的图像及序列；按来源显示，不随当前选中图伪造隶属 |
| 右侧 | [`ctx.sidebarRightTabs.register` 和 `sidebar.right.pane.tab`](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/client/ui-sidebar-right/README.zh.md#L83-L97) 共用独立标签 ID | A/B/C 切换，可把 C 固定在右侧，支持宿主全屏 |

1. 初版按 [Host 组合包规范](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/preset/agent-preset/skills/dsh-doc/references/host-plugin.md)声明 `dsh.bundle.patch`、唯一的 patch 行、Host 入口、语言包与图标；按[客户端规范](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/preset/agent-preset/skills/dsh-doc/references/ui-plugin.md)声明 `dsh.client`、`./client`。首次测试锁定 `engines.dsh: "0.3.0-rc.4"`，扩大范围前逐版验证。[官方版本规则](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/preset/agent-preset/skills/dsh-doc/references/dsh-version.md)
2. 界面以宿主 React、语言服务、`--dsw-alias-*` 主题变量实现。用 `ctx.slots.inject` 等待槽位，再 `register`。使用独立键，避免替换现有图库；不将离线 HTML 直接作为 iframe 交付。停用时释放监听、定时器、可撤销 URL 和资源句柄。
3. DSH 内的会话内容仍以宿主事件为准。用 `ctx.sessionProjections` 按增量折叠已提交的消息和工具结果，按调用 ID/附件 ID 连接；通过 `wire.view` 提供轻量视图。不要向宿主日志追加自定义事件类型，也不要把外部 ChatGPT 消息当成既有 DSH 消息。[官方开发实践](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/preset/agent-preset/skills/dsh-doc/references/practices.md#L20-L39)
4. 1214 只使用用户当前选定的模型路由，推理级别来自该路由的 [`resolveModel` 能力](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/docs/user/develop/practice/llm-adapter.zh.md#L112-L116)。不要无提示地切换 DSH 主模型；当前会话忙时先保留草稿。图片读取使用宿主授权的[附件接口](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/client/ui-conversation/README.zh.md#L14)，不把短期 URL 当作持久主键。

## 4. GPT 网页桥：先证明可行，再集成

选择真实网页对话，原因是用户需要在 ChatGPT 中直接找到 B/C、继续创作并回到 DSH 取图。[DSH 浏览器标签](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/client/ui-sidebar-browser/README.md#L24-L47)提供浏览界面；[实验性浏览器组件](https://github.com/deepseek-ai/deepseek-harness/blob/dsh-v0.3.0-rc.4/packages/experimental/browser-use-playwright-mcp/README.md#L10-L14)也不是现成的原图、模型档位与消息归属契约。下列接口是**待验证要求**。

| 拟定调用 | 成功证据 | 失败处理 |
| --- | --- | --- |
| `openOrBind(role, target)` | 用户确认的稳定会话标识或链接、登录范围、本地绑定代次 | 新建时先记临时身份，首条成功后固化；意外跳转、换账号或 B/C 重合时暂停 |
| `inspect(binding)` | 当前页面身份、可选模型与档位、生成状态、最新可见消息标识 | 无法确认时不把标题或首个标签页当成依据 |
| `prepare(binding, preset)` | 发送前重新读到目标模型及档位；记录检查时间与证据类型 | 不一致或未知则保留草稿，提示重新检测、改选或人工核验 |
| `submitOnce(confirmedJob)` | 当轮用户消息的可辨识锚点；提交使用已确认的不可变快照 | 可能已经发送时转“状态待确认”；禁止自动重发 |
| `observe(binding, anchor)` | 同一会话、同一轮已完成的助手回复与输出清单 | 无法区分时进入待整理；历史图片重渲染不算新结果 |
| `acquire(resultRef)` | 与输出记录对应的原图字节、媒体类型及完整性检查 | 网络中断可只重试读取；仅有缩略图时明确标记“待补原图” |
| `readLatest(binding)` | 主动同步当前绑定对话最近一个已完成轮次 | 纯文字不补旧图；多轮缺口提示导入或手动核对 |

**模型证据分层。** 预设为 GPT-6.2 Sol · Instant、GPT-6.3 Astra · Light，允许自定义；B/C 默认相同，允许分别保存，切换步骤不自动改档。记录用户请求值、界面观察值、后端明确报告值三列。界面选择不证明实际推理耗时；后端未报告就留空。`quality` 与推理档位分栏保存。人工核验仍需明确确认；错账号、错会话或已知档位不符时必须更正后再发。

**连接边界。** 限定本机独立浏览器环境，登录、二次验证及服务提示均由用户本人完成。仅考虑服务允许且能稳定验证的交互方式，不采集登录凭据、不依赖未公开服务端接口，不绕过登录、额度或访问限制。验证失败时停用对应自动能力，保留复制、粘贴、手动导入及本地创作，并明确标记该项未通过。不得替换成 GPT 订阅绘图工具后仍声称满足原会话要求。

## 5. 发送、归档与恢复

### 一次用户确认对应一次任务

1. **预览。** 在一个序列内共享草稿，展示发送角色、绑定目标、实际文本、参考图顺序、模型与档位。模板或 Diff 合并仅更新草稿。已锁定片段逐字校验，冲突时阻止覆盖。
2. **冻结。** 用户确认时 Host 校验草稿修订号、绑定代次、有效会话、内容摘要和参考图 ID；生成唯一任务键。重复点击或同一次 UI 请求重放返回原任务。再次“重抽”是新的明确意图，获得新的键。
3. **排他。** 同一真实对话最多一个未决发送。首版独立网页环境串行执行，避免模型切换影响另一页。等待中的任务若目标或预设变动，重新要求确认。发送前写入 `dispatching` 并提交事务，再做外部调用。
4. **归档。** 对比发出前锚点、当轮用户消息及其回复，排除用户参考图；按输出标识逐项归档。一次回复含多张图时逐图独立计分。失败项可补取，已入库项保持幂等。仅当全部预期结果落盘并登记成功才标记完成。
5. **回执。** 呈现任务状态、对应会话、实际发送稿、候选编号和已核验信息。取回 B 的文字只生成候选，不覆盖当前草稿；C 的图始终回到发起时的序列，哪怕用户已切换到其他项目。

| 状态 | 允许的下一步 |
| --- | --- |
| `queued` / `blocked` | 已确认待发送 / 发送前受阻；用户可取消或修正后重新确认 |
| `dispatching` | 已登记即将提交；取得回执进 `waiting`，结果不明进 `needs_review` |
| `waiting` / `fetching` | 等生成 / 只读补取；正常完成进 `complete`，网络中断不重发 |
| `needs_review` | 保留现有证据，用户检查原会话、补取、手动关联或明确结束追踪 |
| `complete` / `failed` / `cancelled` | 终态；再次发送一定是新任务。已提交后的“停止追踪”不承诺远端取消 |

网页端不提供本插件可依赖的原子提交证明。**本地去重做到的是避免主动重复发送，不是承诺远端恰好执行一次。** 重启发现 `dispatching` 时只核对原对话；没有明确未提交证据也没有结果时，保持待确认。重启后排队项仍需用户恢复，禁止启动即发送。

### 外部会话与冲突

- **首版手动刷新**读取最近完成轮次，提示本次覆盖范围。不要将“最近一段文字”和“最近一张图片”分别拼接。存在多轮缺口时显示缺口，后续再做逐轮补取。若有未决任务，优先按其原锚点核对。
- **历史导入**只读取用户选定的目录、分片、对话和分支；先预览再写库。记录原始对话、节点、父子链和输出标识。档案不是可发送的网页绑定；绑定另行确认。[GPT2DSH 的分支与附件处理参考](https://github.com/coolcoldplay/GPT2DSH/blob/main/docs/CHATGPT-ARCHIVE.md)
- **外部重生成或编辑**保留旧证据，新增候选或建立待核对项；本地修改后的草稿、评分、手动配对优先保留。多端写入基于修订号冲突检测，冲突选择保留两份而不是最后写入覆盖。
- **包导入及外部文本**均视为数据。校验媒体、文件范围、解压体积和引用完整性；不执行导入内容、外部命令或 HTML 脚本。日志默认只记任务 ID、耗时、状态与错误码；不记录整段聊天、原图、登录环境或敏感链接参数。

## 6. Phase 0 验证门槛

用专门创建的无敏感内容序列实测。每项留版本、环境、步骤、脱敏证据与结果；模拟测试与真实网页验证分列，未测项不能标为通过。

| 编号 | 场景 | 通过标准 |
| --- | --- | --- |
| A0 | 安装、切换入口、停用、重装 | 三入口共用状态；监听不重复，停用后无残留；原图库仍可打开 |
| A1 | 独立登录，创建并重开 B/C；手动切错标签 | 两个真实会话保持独立，错误目标阻断，重启后可核验再绑定 |
| A2 | 两套预设分别用在 B 与 C；模拟档位缺失 | 每次发送前展示可核验档位，缺失即暂停；无隐式换档 |
| A3 | B 写词、C 生图、重抽、改词 | 无隐式跨会话发送；得到 V1.1、V1.2、V2.1；来源可核对，原图可重开 |
| A4 | 发送后断网、重启、重复刷新、外部仅发文字 | 原任务不重发，不复收旧图，不向新序列写错结果 |
| A5 | T06 连续两张图 | 每次新会话、仅回文字，不混入 B/C 或覆盖原词 |
| A6 | 同一档案导入两次，含丢失附件与手动配对 | 记录不重复、缺项可辨、人工修正保留；离线图库在桥接失效时仍可用 |

若 A1–A5 的真实链路存在阻塞，先报告具体平台、账号能力和缺失证据，再决定是否调整范围。本地原型、普通订阅出图和离线导入均不能代替该验证。
