# 画室 · 数据模型与恢复规则

[项目首页](../README.md) · [产品需求](PRD.md) · [技术架构](ARCHITECTURE.md) · [验收用例](ROADMAP.md)

本文定义目标插件的本地数据契约。下方 SQL 用于验证核心约束，不是已安装数据库或完整发布迁移脚本。离线原型有独立的演示状态。

## 1. 先区分四件事

| 对象 | 例子 | 归属与规则 |
| --- | --- | --- |
| 提示词版本 | V1、V2 | 在**原生序列**内编号。草稿不是版本；修改后首次成功归档才分配新主版本号 |
| 生成结果 | V1.1、V1.2、V2.1 | 一条记录关联一份词快照和一张图。评分、评价、收藏跟着结果，不能跟着文件哈希 |
| 图片文件 | 一份 PNG | 相同字节只落盘一份。参考图单独引用；手动编排或内容相同不会合并结果记录 |
| 序列成员 | 在另一个序列排第 3 | 只描述展示顺序与定稿状态；可以调整、移除，不改生成来源。一个结果可加入多个序列 |

以「夏日午后 → 人物设计」为例：

| 结果 | 产生原因 | 存储的完整词 | 实际发送 | 分数 |
| --- | --- | --- | --- | --- |
| V1.1 | 初次出图 | P1 | P1 | 未评分（`NULL`） |
| V1.2 | 沿用原条件重抽 | P1 的独立快照 | P1 | 0 |
| V2.1 | 修改目光，锁定嘴角描述 | P2 | 本轮确切文本，可为 P2 或增量编辑指令 | 91 |

**版本身份不由文字哈希决定。** 同一回复的多张输出、用户明确“重抽”且文本和生成条件一致时，共用主版本。条件至少比较完整词、实发文本、绑定会话、模型和档位、参考图顺序、显式出图参数；记录上下文锚点，但不假设远端随机性可控。任一关键条件改变，提示按新版本处理。回到更早的文本也不自动并回旧版。新建序列从 V1.1 开始，原序列来源可以追溯。

## 2. 记录与存储边界

```text
<用户选择的数据目录>/
  database/gallery.db          SQLite 主库
  images/YYYY/MM/              按首次入库时间分桶，文件名为字节摘要和真实扩展名
  thumbnails/                  可按原图重建的预览缓存
  references/                  用户导入的参考素材暂存；长期资产同样走 images 去重
  templates/                   用户导入导出模板的文本副本
  imports/                     导入任务预览清单与可清理的临时文件
  staging/                     写入中的文件、待核对清单，和 images 同卷
  backups/                     带清单的备份包
  exports/                     主动导出的序列与侧车文件
```

- 所有持久化资源路径都是数据目录内的**相对路径**。由 Host 生成文件名并核验最终路径，拒绝绝对路径、向上跳转与越界链接；外部选中的源文件只读。账号登录环境、浏览器配置、Cookie、令牌均在数据目录及导出范围之外。
- 使用本机磁盘；SQLite 写入由一个 Host 队列协调，每条连接打开后先设 `PRAGMA foreign_keys=ON` 并验证。采用 WAL 时遵守[本地文件系统限制](https://sqlite.org/wal.html)，不要在网络共享目录上直接运行活动主库。每个短写事务采用有界等待；不持有事务等待网络、模型或用户。
- 主键使用 Host 分配的稳定文本 ID；示例用短 ID 便于阅读。时间统一为 UTC 毫秒，版本号、展示序号、会话 ID 和磁盘位置都不是主键。
- 绑定只记本地登录环境代号、角色、对话标识或规范链接及代次；不记访问凭据。换绑只停用旧记录并新增一代。A 对应当前 DSH 会话，T06 对应一次性 R，二者均不占 B/C 持久绑定。

## 3. 可执行核心 DDL

面向空的 SQLite 3.37+ 测试库，使用 [STRICT 表](https://sqlite.org/stricttables.html)和[外键约束](https://sqlite.org/foreignkeys.html)。表名是内部约定。`prompts` 是不可变快照，`drafts` 是可编辑候选，`prompt_links` 追加记录纠错、补全和反推。生产迁移应另加版本管理、配额、完整索引和备份。

```sql
PRAGMA foreign_keys = ON;
BEGIN IMMEDIATE;

CREATE TABLE projects (
  id TEXT PRIMARY KEY, name TEXT NOT NULL, workspace_id TEXT
) STRICT;

CREATE TABLE series (
  id TEXT PRIMARY KEY, project_id TEXT NOT NULL REFERENCES projects,
  name TEXT NOT NULL, next_major INTEGER NOT NULL DEFAULT 1 CHECK(next_major >= 1)
) STRICT;

CREATE TABLE session_bindings (
  id TEXT PRIMARY KEY, series_id TEXT NOT NULL REFERENCES series,
  role TEXT NOT NULL CHECK(role IN ('B','C')),
  profile_key TEXT NOT NULL, conversation_key TEXT NOT NULL,
  epoch INTEGER NOT NULL CHECK(epoch > 0), retired_at INTEGER,
  UNIQUE(series_id,role,epoch), UNIQUE(id,series_id,role)
) STRICT;
CREATE UNIQUE INDEX current_role ON session_bindings(series_id,role)
  WHERE retired_at IS NULL;
CREATE UNIQUE INDEX distinct_chats
  ON session_bindings(series_id,profile_key,conversation_key)
  WHERE retired_at IS NULL;

CREATE TABLE drafts (
  series_id TEXT PRIMARY KEY REFERENCES series,
  body TEXT NOT NULL, revision INTEGER NOT NULL CHECK(revision >= 0),
  locks_json TEXT NOT NULL DEFAULT '[]', updated_at INTEGER NOT NULL
) STRICT;

CREATE TABLE images (
  hash TEXT PRIMARY KEY CHECK(length(hash)=64 AND hash NOT GLOB '*[^0-9a-f]*'),
  rel_path TEXT UNIQUE NOT NULL, media_type TEXT NOT NULL,
  byte_length INTEGER NOT NULL CHECK(byte_length > 0)
) STRICT;

CREATE TABLE prompts (
  id TEXT PRIMARY KEY,
  origin TEXT NOT NULL CHECK(origin IN
    ('authored','imported','manual','reconstructed','reversed','unknown')),
  full_text TEXT, sent_text TEXT, instruction TEXT,
  user_input TEXT, translated_brief TEXT, gpt_draft TEXT, human_edit TEXT,
  template_revision TEXT, created_at INTEGER NOT NULL,
  CHECK(origin NOT IN ('reversed','reconstructed') OR sent_text IS NULL)
) STRICT;
CREATE TRIGGER immutable_prompt BEFORE UPDATE ON prompts
BEGIN SELECT RAISE(ABORT,'append another prompt snapshot'); END;

CREATE TABLE versions (
  id TEXT PRIMARY KEY, series_id TEXT NOT NULL REFERENCES series,
  major INTEGER NOT NULL CHECK(major > 0),
  parent_id TEXT REFERENCES versions, conditions_key TEXT NOT NULL,
  next_candidate INTEGER NOT NULL DEFAULT 1 CHECK(next_candidate >= 1),
  UNIQUE(series_id,major), UNIQUE(id,series_id)
) STRICT;

CREATE TABLE jobs (
  id TEXT PRIMARY KEY, series_id TEXT NOT NULL REFERENCES series,
  role TEXT NOT NULL CHECK(role IN ('A','B','C','R')),
  binding_id TEXT, request_key TEXT NOT NULL UNIQUE,
  payload_digest TEXT NOT NULL, prompt_id TEXT REFERENCES prompts,
  state TEXT NOT NULL CHECK(state IN
    ('queued','blocked','dispatching','waiting','fetching',
     'needs_review','complete','failed','cancelled')),
  requested_json TEXT NOT NULL, observed_json TEXT, reported_json TEXT,
  anchor TEXT, created_at INTEGER NOT NULL, updated_at INTEGER NOT NULL,
  CHECK((role IN ('B','C')) = (binding_id IS NOT NULL)),
  CHECK(role <> 'C' OR prompt_id IS NOT NULL),
  FOREIGN KEY(binding_id,series_id,role)
    REFERENCES session_bindings(id,series_id,role),
  UNIQUE(id,series_id,role)
) STRICT;

CREATE TABLE generations (
  id TEXT PRIMARY KEY, series_id TEXT NOT NULL,
  version_id TEXT NOT NULL, candidate INTEGER NOT NULL CHECK(candidate > 0),
  image_hash TEXT NOT NULL REFERENCES images,
  prompt_id TEXT NOT NULL UNIQUE REFERENCES prompts,
  job_id TEXT, job_role TEXT NOT NULL DEFAULT 'C' CHECK(job_role='C'),
  output_index INTEGER NOT NULL CHECK(output_index >= 0),
  created_at INTEGER NOT NULL, trashed_at INTEGER,
  FOREIGN KEY(version_id,series_id) REFERENCES versions(id,series_id),
  FOREIGN KEY(job_id,series_id,job_role) REFERENCES jobs(id,series_id,role),
  UNIQUE(version_id,candidate), UNIQUE(job_id,output_index)
) STRICT;
CREATE TRIGGER immutable_origin BEFORE UPDATE OF
  id,series_id,version_id,candidate,image_hash,prompt_id,job_id,job_role,
  output_index,created_at ON generations
BEGIN SELECT RAISE(ABORT,'generation provenance is immutable'); END;

CREATE TABLE image_refs (
  generation_id TEXT NOT NULL REFERENCES generations ON DELETE CASCADE,
  ordinal INTEGER NOT NULL CHECK(ordinal >= 0),
  image_hash TEXT NOT NULL REFERENCES images,
  PRIMARY KEY(generation_id,ordinal)
) STRICT;

CREATE TABLE series_items (
  series_id TEXT NOT NULL REFERENCES series,
  generation_id TEXT NOT NULL REFERENCES generations ON DELETE CASCADE,
  position INTEGER NOT NULL, is_final INTEGER NOT NULL DEFAULT 0
    CHECK(is_final IN (0,1)), PRIMARY KEY(series_id,generation_id)
) STRICT;
CREATE UNIQUE INDEX one_final_per_series ON series_items(series_id)
  WHERE is_final = 1;

CREATE TABLE feedback (
  generation_id TEXT PRIMARY KEY REFERENCES generations ON DELETE CASCADE,
  score INTEGER CHECK(score BETWEEN 0 AND 100),
  note TEXT NOT NULL DEFAULT '', favorite INTEGER NOT NULL DEFAULT 0
    CHECK(favorite IN (0,1)), revision INTEGER NOT NULL DEFAULT 0
) STRICT;

CREATE TABLE prompt_links (
  generation_id TEXT NOT NULL REFERENCES generations ON DELETE CASCADE,
  revision INTEGER NOT NULL CHECK(revision > 0),
  prompt_id TEXT REFERENCES prompts, reason TEXT NOT NULL,
  PRIMARY KEY(generation_id,revision)
) STRICT;

CREATE TABLE source_map (
  source_key TEXT PRIMARY KEY,
  state TEXT NOT NULL CHECK(state IN ('pending','linked','purged')),
  generation_id TEXT REFERENCES generations,
  CHECK((state='linked') = (generation_id IS NOT NULL))
) STRICT;
CREATE INDEX source_result ON source_map(generation_id);
CREATE INDEX gallery_order ON generations(trashed_at,created_at DESC,id);
CREATE INDEX member_order ON series_items(series_id,position,generation_id);
CREATE INDEX output_hash ON generations(image_hash);
CREATE INDEX input_hash ON image_refs(image_hash);
CREATE INDEX inbound_members ON series_items(generation_id);
COMMIT;
```

### 必须由 Host 同时执行的约束

- 数据库阻止同一序列在同一浏览器配置下重复绑定同一对话、跨序列挂错版本，以及写入非生图任务的结果。Host 还要跨浏览器配置核对实际账号及会话身份，防止 B/C 指向同一真实对话；身份不明时暂停。发送前检查绑定是否已停用、当前登录环境、完整目标、草稿修订号、是否为本次内容及锁定片段。跨序列复用同一真实对话时，按已核验的账号与对话身份串行化，不按标签页标题加锁。
- `prompts.full_text` 存用户确认的完整稿，`sent_text` 仅记录确切发送或在原消息中读取的文本。一次多图时每张结果复制一条独立快照，首张可沿用任务快照。归档缺词的本地图可以指向 `unknown` 快照；未取到图片的消息只进待整理清单。反推或重建不得覆盖原文。已发送的原文与提供商可能报告的修订词分列。
- 手动换词追加 `prompt_links`；最近修订是当前展示关联，解除关联追加空 `prompt_id`。未修正时读原始快照。比较“实际发送”始终取原始快照；人工选择另一份展示稿不改历史证据。历史修订仅追加，撤销也记为一条新修订。
- `jobs.id` 是本地任务，`request_key` 表示一次明确确认，重入同一个键先比较摘要；摘要不一致即拒绝。`job_id=NULL` 表示历史或手动导入，不适用本地请求去重。对话重命名、重新排序、AI 返回顺序都不决定身份。
- `feedback` 缺行或 `score=NULL` 均表示未评分；`0` 是有效值。多序列引用同一结果共享评价；同字节的两条生成结果独立评价。切换定稿在同一事务先撤销旧定稿再设新定稿。移除成员只改 `series_items`，显示顺序按 `position, generation_id`。

### 生产扩展表（不在以上最小 DDL 中）

| 表/视图 | 需要记录的关键数据 |
| --- | --- |
| `job_payloads`、`job_refs`、`job_events` | 冻结的实际载荷、来源 DSH 会话、确认修订号、有序参考图、目标、可续查锚点、状态变更与失败原因；任务引用参与文件保留 |
| `generation_params`、`version_sources` | 每张结果的实际模型证据、尺寸与生成参数；新建/继承/分支的来源结果。分支指向已存在的历史对象，禁止环 |
| `templates`、`template_revisions`、`model_presets` | T01–T06 与自定义模板的版本、变量、默认值、恢复记录；B/C 预设可分别保存 |
| `collections`、`tags`、各自的成员表 | 结果多对多引用，复合唯一键；收藏夹、收藏标志和定稿互不推导 |
| `draft_history`、`draft_refs`、`translation_cache` | 可撤销的修订、附图、译文；缓存键覆盖精确原文、语言、模型、档位、模板版本 |
| `import_records`、`import_items` | 导入批次、会话和分支、节点、附件、待补项、匹配依据、冲突、失败原因。只保留用户选定范围 |
| `trash` 视图、`undo_log`、`gc_queue` | 由 `trashed_at` 筛出回收站；批次、原位置、可恢复操作、待清理文件。永久删除不提供撤销 |

## 4. 写入顺序、幂等与恢复

**正常提交。** 操作键在发送前落库；`queued → dispatching` 先持久化后发出。冻结任务后再改草稿不影响在途内容。处理图像时：

1. 只从已核验的本轮输出读取字节。写到同卷 `staging/` 临时文件并关闭，记录任务键与输出槽位。校验类型、可解码性、大小和 SHA-256。资源链接、截图、缩略图不当作原图。
2. Host 按摘要串行处理。文件已在库中则核对长度和摘要；否则同卷移动到最终位置，禁止覆盖不一致的旧文件。失败时保留待补取状态。数据库事务与文件移动不是一个原子操作。
3. 开短写事务，重查来源和 `(job_id, output_index)`；命中同一结果即复用。首次成功才分配主版本及候选号，事务内递增计数器、写入文件索引、快照、结果、引用与来源映射。回滚不占号；已归档后删除不复用编号。提交后通知 UI，再清理临时标记。全部目标完成才结束任务。
4. 重启时核对未决任务、临时清单与已入库文件。文件已落盘但无索引时按清单重新核对归档；未知孤立文件隔离待查，不自动删除。索引有记录但原图丢失时显示“待补原图”，从备份或经核验的原来源恢复，不用缩略图替换。

**去重分三层。** 一次点击用 `request_key` 去重；一个外部输出用 `source_key` 去重；磁盘字节用 `images.hash` 去重。优先按“来源命名空间 + 登录范围 + 稳定对话 ID + 回复节点 ID + 输出资源 ID”生成稳定键；同节点多张同资源需加入可核对的输出序位。共享分支祖先不加分支名，避免重复导入。跨网页和官方备份仅在身份可靠一致时添加同一结果的来源别名；只剩内容一致时交给用户判断。

**并发修订。** 草稿保存采用 `UPDATE drafts SET body=?, revision=revision+1, updated_at=? WHERE series_id=? AND revision=?`。影响 0 行时并存候选并显示冲突，不用迟到响应覆盖编辑。评分、关联整理、批量管理采用同样的版本检查。远端历史修改与本地不一致时保留旧证据，列为新候选或待核对。

## 5. 回收、备份与迁移

| 操作 | 必须满足 |
| --- | --- |
| 从序列移除 | 只移除该成员关系；其他序列、原始生成记录、评分和文件不变 |
| 移入回收站 | 设置 `trashed_at`，从所有正常列表隐藏，撤销其定稿并记录旧位置。默认永不自动清空 |
| 批量恢复 | 按结果 ID 去重，在批次中恢复；有新定稿时保留新选择；失效序列的结果进入待整理 |
| 永久删除 | 展示共享引用及预计可释放空间，二次确认。未决任务先处理。来源映射改为 `purged`、解除结果引用，清除仅属此次结果的元数据、孤立快照和衍生缓存；同一来源再次导入须明确确认。备份、外部文件和原会话不随之删除 |
| 物理清理 | 写入持久化清理队列；按摘要加锁后再次查输出、参考、草稿、任务、导入及回收站引用，全部为零才清理受管文件与索引。失败保留可重试记录，不反向触发生图 |
| 库迁移 | 暂停写入，核验备份；逐版在副本执行迁移及一致性检查；校验通过再切换目录。失败回到原库，不向前硬开更高版本 |

备份用 [SQLite 一致快照](https://sqlite.org/backup.html)或关闭连接后的完整库；备份窗口暂停文件回收。复制快照所引用的原件、模板与必要配置，附结构版本、大小、摘要清单。恢复到新的空目录，运行 `integrity_check`、`foreign_key_check` 和文件摘要校验。恢复成功后，远端绑定仍需复核；不自动续发旧任务。

**序列导出 ≠ 全库备份。** `sequence.json` 保存格式版本、序列、结果 ID、显示顺序、来源关系、完整词/实发词/指令、参数、分数和评价；每张成图及引用资源带相对路径和摘要。可选 TXT/JSON 侧车与离线 HTML。导入新库时按映射重建 ID，保留原始来源；不携带可登录信息或完整浏览器配置。缺图、格式未知和文件不匹配应给出逐项报告。

## 6. 可复现的最小验收

先执行上方 DDL，在同一空库顺序运行以下示例。摘要和文件名仅为测试占位，验证的是数据库语义，不代表读写了真实图片。

```sql
BEGIN IMMEDIATE;
INSERT INTO projects VALUES ('p','夏日午后',NULL);
INSERT INTO series VALUES ('s','p','人物设计',3),('s2','p','精选',1);
INSERT INTO versions VALUES
  ('v1','s',1,NULL,'settings-1',3),('v2','s',2,'v1','settings-2',2);
INSERT INTO images VALUES
  (printf('%064d',1),'images/01.png','image/png',100),
  (printf('%064d',2),'images/02.png','image/png',110),
  (printf('%064d',3),'images/03.png','image/png',120);
INSERT INTO prompts(id,origin,full_text,sent_text,created_at) VALUES
  ('p11','imported','P1','P1',1),('p12','imported','P1','P1',2),
  ('p21','imported','P2','Soften the gaze.',3);
INSERT INTO generations VALUES
  ('g11','s','v1',1,printf('%064d',1),'p11',NULL,'C',0,1,NULL),
  ('g12','s','v1',2,printf('%064d',2),'p12',NULL,'C',0,2,NULL),
  ('g21','s','v2',1,printf('%064d',3),'p21',NULL,'C',0,3,NULL);
INSERT INTO feedback(generation_id,score) VALUES ('g12',0),('g21',91);
INSERT INTO series_items VALUES
  ('s','g11',1,0),('s','g12',2,0),('s','g21',3,1),('s2','g21',1,0);
COMMIT;
SELECT printf('V%d.%d',v.major,g.candidate) AS label,
       p.full_text,p.sent_text,f.score
FROM generations g JOIN versions v ON v.id=g.version_id
JOIN prompts p ON p.id=g.prompt_id
LEFT JOIN feedback f ON f.generation_id=g.id
WHERE g.series_id='s' AND g.trashed_at IS NULL
ORDER BY v.major,g.candidate;
PRAGMA foreign_key_check;
PRAGMA integrity_check;
```

预期按顺序返回 V1.1 / V1.2 / V2.1，分数为 `NULL / 0 / 91`。V2.1 被两个序列引用但只有一条生成记录。外键检查返回空集，完整性检查返回 `ok`。追加测试应拒绝：101 分、同序列第二个定稿、重复候选编号、直接覆盖历史词稿、B/C 指向同一网页对话。
