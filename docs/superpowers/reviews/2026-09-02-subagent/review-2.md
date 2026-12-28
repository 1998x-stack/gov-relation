# 子代理 #2 审查报告 —— 构建系统（runner / factories / 构建脚本）

审查人：子代理 #2　审查日期：2026-09-02
审查范围：`gov_relation/runner.py`、`gov_relation/factory/*`、旧库 `schema.py/gexf.py/colors.py/regions.py`、抽样 `scripts/build/build_*_data.py`、`tests/test_runner.py` 与 factory 相关测试。
本次运行了 `tests/test_runner.py` 与 `tests/test_factory/` 全量（40 passed）。

---

## 一、结论

`runner.py` 的 **v3 后端在正常失败路径下是健全的**：临时文件 + WAL checkpoint + 原子发布（`_publish_outputs` 备份/回滚）+ 环境清理都有测试覆盖且测试通过。`_resolve_reference` 的歧义处理（重名 → `None` → 报错强制走显式 ref）设计正确、有测试。

但**双后端并存并不清晰，且一致性缺口很大**。构建脚本的现状是"一套大而杂的遗产 + 寥寥几个 v3 试点"，二者不联通：

- 后端使用极度偏斜：2346 个根目录 `build_*.py` 中只有 **4 个显式用 `backend="v3"`**，**0 个显式 legacy**，其余 **~1380 个靠默认参数走 legacy 后端**；另有 **435 个藏在 `scripts/build/legacy/`**、**294 个根 + 10 个 legacy 硬编码不存在的 `/workspace` 路径**（僵尸脚本）。
- v3 与 legacy 产物格式不兼容，且**平台 importer 只认 legacy 4 表格式**，无法消费 v3 21 表 `_network.db`（见 S1-1）。
- factory 层一半是死代码：`RegionResearchFactory`、`BuildScriptFactory` 在生产零引用；`ReportFactory` 生产零引用；审查范围里的 `gov_relation/regions.py` **根本不存在**（无文件、无 import）。真正在用的只有 `SchemaFactory / InsertFactory / GEXFFactory / PersonJSONFactory`。
- 4 个 v3 脚本是**手写**的，与 `BuildScriptFactory` 生成模板风格完全不同（`TASK_DIR`/scripts/build + 内联 add_evidence 自定义报告），没有被任何厂牌生成器覆盖，一致性差。

一句话：**v3 方向是对的、单条路径是可靠的，但从"双后端"到"统一 v3"的迁移几乎没有启动，绝大多数构建脚本仍是 legacy/僵尸脚本。**

---

## 二、问题清单（按严重度）

### 高（S1）

**S1-1　双后端产物格式互不兼容，且平台 importer 只认 legacy。**
`runner.run_build`（legacy）产出 4 表 `_network.db`（persons.id/name/…）；v3 产出 21 表 `_network.db`（person_id/canonical_name/…）。`gov_relation/platform/importer.py::import_legacy_database` 读取的是 `_first(row,"id","pid")` / `_first(row,"name")`（legacy 列名）。把 v3 `_network.db` 直接喂给它会 `person_missing_name` 跳过。因此 4 个 v3 脚本的产出**进不了平台统一库**。这是"双后端并存"最伤的一点：两套产物是两条互不相通的管线。

**S1-2　绝大多数构建脚本仍是 legacy/文档，v3 迁移基本未启动，且存在"僵尸"脚本。**
- `grep -l run_build = 1386`，其中仅 4 个 v3、**0 个显式 legacy**，其余走默认 `backend="legacy"`。
- **294 个根脚本 + 10 个 legacy 子脚本**硬编码 `BASE="/workspace/data/xieming/other-codes/gov-relation"`（本环境不存在），构成不可运行、不可维护、污染可复现性的**僵尸脚本（约 13% 的构建脚本）**。
- 另 `scripts/build/build_data.py / build_data_jingdezhen.py` 等是手工拼接 GEXF 的递归旧稿，未走 runner。

**S1-3　`scripts/build/*.gexf` 生成件被提交进 Git（49 个），同类 `.db` 却被忽略。**
`.gitignore` 忽略了 `*.db`/`*-wal`/`*-shm`，但**未忽略 `*.gexf`、`*.building`、`*.backup`**。`git ls-files 'scripts/build/*.gexf' = 49`。这违反 AGENTS.md"Never commit unrelated generated artifacts"，且 `*.gexf/.building/.backup` 一旦 SIGKILL 残留会污染 git（v3 临时件 `.{name}.{token}.building` / `.backup` 均未被忽略）。

### 中（S2）

**S2-1　factory 层大量死代码，且"生成模板与真实脚本脱节"。**
- `RegionResearchFactory`（region_factory.py）仅被自身 + `__init__` + `tests/test_region_factory.py` 引用；生产零使用。
- `BuildScriptFactory` 仅被 `RegionResearchFactory` 引用；其生成模板（写 `data/provinces/<slug>/…`、用 `ReportFactory`）与仓库里真实存量的 4 个 v3 脚本（写 `scripts/build/TASK_DIR`、内联报告、内联 `add_evidence`）完全两套风格，**没有 1 个存量脚本由它生成**。
- `ReportFactory` 在 production 零引用（4 个 v3 脚本各自手写报告；`data/provinces/*/reports` 内容是 legacy 迁移产物，非 v3 ReportFactory 输出）。
- `gov_relation/platform/provinces/*` 目录（`data/province/*/database|graph|persons`）目前装的是 **legacy 格式** 输出（`scripts/migrate/migrate_legacy_to_provinces.py` 写盘），并非 v3 语义，进一步说明 v3 目标目录尚无真实产出。

**S2-2　legacy 后端无原子性/崩溃残留保护。**
`run_build` legacy 分支直接向 `db_path`/`gexf_path` 写盘，无临时文件、无回滚；写入 `sqlite3.connect` 即覆盖既有文件。若中途崩溃或超时，会留下半成品 `.db`/`.gexf`。与 v3 的原子路径形成反差。legacy 是本仓库绝大多数脚本的唯一入口，这部分健壮性缺失影响面最大。

**S2-3　v3 崩溃残留在极值下仍会泄漏，且 `overwrite` 守卫非原子。**
`_run_v3_build` 在"进程被 SIGKILL/断电"时仍会留下 `*.building` / `*.backup` 残留（正常异常路径已清理，测试通过）。同时"不 overwrite 就 raise"的检查发生在开始处，不是"创建 temp→publish 时"的原子比较，两个并发同名构建可同时通过检查后互相 os.replace（后者覆盖前者，备份逻辑仍保留一份，但不报竞态告警）。

**S2-4　legacy 的 GEXF 节点 id 与 v3 不同，且 org 用 `id+100000` 拼接。**
legacy 用整数 id（org = person id +100000 规避撞车）；v3 用 `person:<hash>` / `organization:<hash>` 字符串，`{kind}:` 前缀防止撞车但**名称正则 id 与前缀不一致**（`_node_id` 用 `f"{kind}:{entity_id}"`，可接受）。两种 GEXF 的节点标识系统不互通，若下游统一按 id 过滤将失配。另 v3 `GEXFFactory.build` 对每个 person 执行 2 条内层查询（N+1，512 人 × 2 即 1k+ 查询），数据量大时慢。

### 低（S3）

**S3-1　`gov_relation/regions.py` 不存在。** 审查范围请检此文件，但仓库中无此模块、无任何 import。若曾存在则已被删除，若文档仍有引用需要清理文档/引用。

**S3-2　`gov_relation/central.py` 已弃用且生产无使用。** `CentralRegistry`（central writer）在 runner 只有 legacy 分支可传 `central=`，全仓库 0 个脚本使用（无生产调用），测试中亦被 `DeprecationWarning` 标废。应明确删除或全量迁移到 `InsertFactory`。

**S3-3　报告计数/字段散落。** 审查文档称"2330 个构建脚本"，实际 `build_*.py` 根目录 = 2346、`scripts/build` 全量 .py = 2781（含 legacy/ 435）。口径不一致，建议在 inventory 中统一口径并留 trace。

**S3-4　少量杂类脚本未被归类。** 如 `build_graph_html.py`、`build_data.py`、`build_data_jingdezhen.py`、`build_ganzhou_remaining_data.py` 等，非 `build_<slug>_data.py` 命名、不调 runner，增加"脚本分类"的噪声。

---

## 三、建议（按优先级）

1. **（P0）统一产物格式并让 v3 可被 importer 消费。** 让 v3 后端产出也被 `import_legacy_database`（或新增 `import_v3_database`）读取，保证 `data/platform/gov_relation.db` 能吸收两种后端；或把 v3 定为唯一后端，让 legacy 只读一条迁移路径重放。
2. **（P0）清理/归档僵尸脚本。** 把硬编码 `/workspace` 的 304 个脚本（294 根 + 10 legacy）移到 `legacy/`（或删除），在 AGENTS/inventory 里标注“已失效”，避免被误执行、污染可复现性。
3. **（P1）把 `*.gexf`、`*.building`、`*.backup` 加入 `.gitignore`**，并把已提交的 49 个 `*.gexf` 移出 git（按 AGENTS 规范）。
4. **（P1）让 factory 模板与真实脚本对齐。** 要么把 4 个手写 v3 脚本重构为 `BuildScriptFactory` 产物样式（统一 `data/province/` 目标、用 `ReportFactory`），要么删除/重写 `BuildScriptFactory`/`RegionResearchFactory` 死代码与 tests，避免"模板与真实脱节"。
5. **（P2）为 legacy 分支补原子写盘**（沿用 v3 的 `_publish_outputs`/temp 流程），或显式声明 legacy 仅为过渡。至少为 legacy `run_build` 走一次 temp→replace。
6. **（P2）修 `_publish_outputs` 并发/崩溃残留**：给临时件安排重启清理（如进程启动删除同目录 `*.building/*.backup`），并考虑用"创建临时文件时原子测试 overwrite"替代开始时的非原子守卫。
7. **（P3）删 `central.py`/`regions.py` 引用，清文档口径**（"2330 vs 2346"统一），并在 inventory 里对脚本做后端分类统计。

---

## 四、证据要点

- 测试：`python3 -m pytest tests/test_runner.py tests/test_factory/ -q` → 40 passed（覆盖 v3 失败回滚、歧义拒绝、ref 解析、无序幂等）。
- 脚本统计（根目录 `scripts/build/build_*.py`）：run_build 调用 1386（其中 v3 显式 4、legacy 显式 0、默认 legacy 其余）；`backend="v3"` 4；`/workspace` 硬编码 294（根）+10（legacy，共 304）。
- 死代码：`RegionResearchFactory`/`BuildScriptFactory`/`ReportFactory` 在生产引用 = 0；`regions.py` 不存在。
- Git：`scripts/build/*.gexf` 跟踪 49 个；`.db` 被忽略。