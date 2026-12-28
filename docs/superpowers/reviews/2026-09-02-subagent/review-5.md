# 子代理 #5 —— 工程健康度 / 一致性 / 文档审查（review-5）

工作目录 /Users/x/Desktop/gov-relation。只读审查，未改动任何文件（仅落盘本报告）。

## 【结论】

PostgreSQL 已彻底清除：全仓正引用为 0，仅剩「不依赖 PostgreSQL」的否定表述（README.md L28、superpowers/specs 历史设计、migration 文档）。`data/platform/gov_relation.db`（199MB）单文件 SQLite 平台库在位，`scripts/govdb.py` 的 `build/audit/release-check/resolve/rights-sign/rights-verify` 子命令均真实存在，ARCHITECTURE_V2.md 与 govdb.py 一致。

**最大一致性 / 健康度缺口 = 运行时产物反被提交进源目录 `scripts/build/`**：在 `data/database`（651 db）、`data/graph`（2286 gexf）、`data/persons`（6739 json）之外，`scripts/build/` 内另有 **49 个被 git 跟踪的 `*_network.gexf`、50 个 `*_network.db`（由 `*.db` 忽略而未入库）、以及约 24 个被跟踪的人物 `.json`**，与规范目录内容重复（如 `scripts/build/七台河市_network.gexf` 与 `data/graph/七台河市_network.gexf` 内容一致，仅 `lastmodifieddate` meta 不同）。`.gexf` 与人物 `.json` 没有任何 gitignore 规则，因此这些运行时副本被反复版本化。这正是布局整理路线图「阶段 4（固化规范：构建模板输出指向规范目录）」尚未落地而留下的现场堆积。

文档方面：`AGENTS.md`、`README.md`（除少量失真）、`ARCHITECTURE_V2.md`、`docs/design/*` 与真实文件基本吻合且所列命令均可运行；**`docs/SYSTEM_OVERVIEW.md` 严重失真**（更新时间钉在 2026-07-15，未跟进 v2/v3、目录迁移、平台库与命名归一）。

---

## 【文档失真清单】（与真实文件系统逐项对照）

| # | 位置 | 文档说法 | 真实状态 |
|---|---|---|---|
| D1 | `docs/SYSTEM_OVERVIEW.md` L23 | `build_*_data.py 当前约 98 个`（根目录） | 根目录 0 个；`scripts/build/` 跟踪 2346 个 `build_*.py` + `legacy/` 435 个 |
| D2 | `docs/SYSTEM_OVERVIEW.md` L25–26,69–73,157,311–316 | 命令写根目录 `generate_build_template.py` / `run_todo_loop.py` | 实为 `scripts/tools/generate_build_template.py`、`scripts/tools/run_todo_loop.py` |
| D3 | `docs/SYSTEM_OVERVIEW.md` L51–52 | `data/database/*.db` 107、`data/graph/*.gexf` 93 | 实际 651 db、2286 gexf（另有 `scripts/build/` 50 db / 49 gexf） |
| D4 | `docs/SYSTEM_OVERVIEW.md` L121 | 把 `build_hebei_all_data.py` 当作“生成器”样例 | 该文件已不存在（已被归并 / 移除） |
| D5 | `docs/SYSTEM_OVERVIEW.md` L298 | `report/*` 约 99 | 实际 `report/*.md` 1334 + `report/*.html` 73；另有 `docs/reports/*.html` 1370 |
| D6 | `docs/SYSTEM_OVERVIEW.md` 全局 | 未提及 `govdb.py` / 平台库 / data-platform | `scripts/govdb.py`（6+ 子命令）、`data/platform/gov_relation.db`、`gov_relation/platform/`（identity/importer/quality/resolution/rights）均未覆盖，仍是 v1 视角 |
| D7 | `docs/SYSTEM_OVERVIEW.md` 队列统计 | “总 3116 / 完成 237 / 未完成 2879” | 已过时（`data/TODO.json` 已转 gitignore 运行时队列） |
| D8 | `README.md` | “旧脚本仍在根目录” | 根目录实际 0 个 `build_*_data.py`（已迁 `scripts/build/` 与 `legacy/`） |
| D9 | `docs/FILESYSTEM_LAYOUT_AND_RENAMING_PLAN.md` 诊断表 | `data/database/` 标注“空” | 实为 651 个 db（系历史诊断画像，非现状，建议标注日期） |
| D10 | `docs/FILESYSTEM_LAYOUT_AND_RENAMING_PLAN.md` | 出现两个重复小节标题「### 关键层级决策」 | 文档内部重复，建议合并去重 |

**未失真（印证准确）**：AGENTS.md 全部列出命令存在；README 常用命令文件全部存在（govdb / inventory / build_static_site_data / serve_app / todo_queue / process_tmp / dispatch_todo / start_workers_nohup / worker_status / stop_workers）；ARCHITECTURE_V2.md 的 `release-check` 等子命令存在于 `scripts/govdb.py`；`docs/design/README.md` 指向的 API_CONTRACT / DOMAIN_MODEL / IMPLEMENTATION_ROADMAP / SYSTEM_DESIGN / STEP_02 均存在。

---

## 【命名不一致清单】

1. **构建脚本 slug 双语混排（同处一个活动目录 `scripts/build/`）**：同时容纳中文 slug（`build_南澳县_data.py` 等约 2000+）与英文/pinyin slug（`build_aksai_data.py`、`build_jiangdu_data.py`、`build_changdu_data.py` 等约 96 个不含中文 `_data` 命名的文件、其中约 90 个 `build_[a-z_]+_data.py`），另有混合名 `build_guangxi_南丹县_data.py`。英文 slug 脚本尚未归入 `legacy/`。
2. **非区域性工具脚本混入区域构建目录**：`scripts/build/build_data.py`、`build_data_jingdezhen.py`、`build_graph_html.py`、`build_hebei_all_data.py`、`build_guangxi_province_data.py`、`build_ganzhou_remaining_data.py`、`build_guangxi_南丹县_data.py` 等为一次性 / 省级 / 工具脚本，与「一区一脚本」约定不符。
3. **graph 命名双版本残留**：`<slug>.gexf` 与 `<slug>_network.gexf` 并存（布局计划 §4.3 已指出，仍有个别未归一为 `_network`）。
4. **`data/tmp/<task_id>` 目录名乱**：混用 `gongjingqu_20260726`（slug+日期）、`guangxi_八步区`（省+中文区名）、`hebei_峰峰矿区`、`heilongjiang_东风区` 等，日期位置 / 前缀不统一。
5. **`data/` 根层残留**：`data/` 根有被跟踪的 `build_双牌县_data.py`（构建脚本错位放置），以及 `宾阳县_network.db`、`隆安县_network.db` 运行时残留（`*.db` 忽略）。

---

## 【可清理的死代码 / 残留清单】（带路径）

| 类别 | 路径 | 建议 |
|---|---|---|
| 版本化运行时产物 | `scripts/build/*_network.gexf`（49 被跟踪）、`scripts/build/*_network.db`（50，忽略）、`scripts/build/*.json` 人物档案（约 24 被跟踪） | 删除或迁移到 `data/graph` / `data/database` / `data/persons` 规范位；`scripts/build` 只留源 `.py` |
| 误放 data 根的构建脚本 | `data/build_双牌县_data.py`（tracked） | 移入 `scripts/build/` |
| data 根运行时 db | `data/宾阳县_network.db`、`data/隆安县_network.db` | 清理（`*.db` 忽略但不应留存） |
| 违反「不提交」的跟踪文件 | `opencode.jsonc`（已 tracked；AGENTS.md 明言 Never commit，且 `.gitignore` 首行列出） | `git rm --cached opencode.jsonc` |
| 临时 / 工具脚本 | `scripts/data/_mk_yt_tmp.py`（已被 `_mk_*.py` 忽略，未跟踪） | 若不再用可删；至少保持忽略 |
| 空位占位 | `data/work/placeholder_del.txt`（未跟踪、未忽略） | 确认是否版本化，或入 ignore |

**确认无需清理（有意保留）**：`scripts/build/legacy/` 435 个零风险归档脚本、`report/_unpublished_tools/`、`.trash_batch/`、`.omo/`、`.claude/`、`.playwright-mcp/` —— 均已在布局计划「风险」一节声明为迁出范围。

---

## 【.gitignore 遗漏 / 未匹配】

1. **`.gexf`（通用）完全没有 ignore 规则** —— 仅 `data/graph/test_*.gexf` 豁免 test 前缀；`scripts/build/*.gexf`、`data/graph/*.gexf`（非 `_network`）都会被跟踪，是 49 份版本化副本的直接原因。建议把 `data/graph/` 明确为忽略生成区只保留规范 `_network.gexf`，或确保 `scripts/build` 产物不提交。
2. **人物 `.json` 官方源在 `data/persons/`（应跟踪），但 `scripts/build/*.json` 也被跟踪** —— 需规则区分构建产生的镜像副本。
3. **`data/work/` 未忽略也未版本化**（仅有 `placeholder_del.txt`）—— 若为非源工作区应入 ignore，否则提交并注明用途。
4. **`.DS_Store` 已命中 ignore（根目录仍有一个未跟踪文件）** —— 覆盖正常，可选 `find . -name '.DS_Store' -delete` 打扫。
5. **`data/TODO.json` 被 ignore（运行时队列，gitignore 已列出）** —— 属顶层研究队列不版本化；若仓库清空或淘汰前未先导出将丢失，建议在 README 注明或改为定期提交。

---

## 【风险点清单】

- **`*.db` 全仓库忽略规则过宽**：`data/provinces/*.db`、未来 `gov_relation/` 内潜在源库都会落在这条规则边缘；目前仅 2 个被强加的 db（`data/database/zigong_network.db`、`scripts/data/database/*.db`）是例外强提交，提示规则边界需显式化。
- **平台库不可复现风险**：199MB `data/platform/gov_relation.db` 被忽略不参与版本化，依赖 `govdb.py build` 从头重建；建议补齐从规范目录幂等重建的 CI 覆盖（当前 `release-check` / `audit` 已存在）。
- **版本化翻倍**：`scripts/build/` 与 `data/` 双份生成产物使 git 历史体积与 codereview 噪音增大，是操作层面最核心风险。
- **`data/TODO.json` 不版本化**：若 checkout 新环境或清理后未先导出，全国调研队列将丢失。

---

## 【三阶段整理路线图进展】

对照 `docs/FILESYSTEM_LAYOUT_AND_RENAMING_PLAN.md`（阶段 1–4）与 `docs/superpowers/plans/2026-08-10-v3-phase*.md`：

- **阶段 1（规范库 + 工具）✅**：person 规范位 `data/provinces/<slug>/persons/`、`scripts/layout/`（plan_mapping / province_map / apply_migration / migrate_persons_to_provinces）已落地。
- **阶段 2（数据统一镜像）✅**：person 日期归一 `YYYYMMDD`（commit f9c6c1e）、graph `<slug>_network` 归一（commit 5f52014b）、6620 硬链接镜像、zigong db 归位 `data/database/`。
- **阶段 3（回归校验）✅**：`inventory.py` person=6850 一致，pytest 全量仅剩预置环境性失败。
- **阶段 4（固化规范）❌ 待做**：AGENTS / CLAUDE 目录约定与 `scripts/build/build_*_data.py` 模板尚未改写为规范输出地址 —— 这正是 `scripts/build/` 堆积 gexf / db / json 的根本原因，也是本次审查最大遗留。

**综合结论**：工程主体健康、PostgreSQL 已净、文档以 SYSTEM_OVERVIEW 失真为主（建议将其沉为历史快照，或按 `scripts/inventory.py` 现数据重写）；当前最高优先行动 = 「阶段 4」——更新构建模板写入规范目录、清理并忽略 `scripts/build` 的运行时产物、移除对 `opencode.jsonc` 的跟踪并补 `.gexf` 忽略规则。