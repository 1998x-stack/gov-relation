# 子代理 #4 审查报告 —— 工具 / 后端 / 前端发布

工作目录：`/Users/x/Desktop/gov-relation`
审查对象：`scripts/serve_app.py`、`gov_relation/web.py`、`scripts/build_static_site_data.py`、`scripts/inventory.py`、`.github/workflows/pages.yml`、`docs/app.html` / `docs/govrelation_dashboard.html`、`scripts/migrate/*.py`
验证基线：`tests/test_inventory.py`（10 passed）、`tests/test_migrate.py`（5 passed）、`tests/test_legacy_province_migration.py`（3 passed）、`tests/test_schema_migration.py`（10 passed）；`tests/test_partitioned_inventory.py` **2 failed**（环境问题，见 P2-3）。

---

## 结论

后端**只读契约整体成立**：SQLite 全部 `mode=ro` 打开、无任何写端点（仅 `do_GET`）、表名白名单 + 参数化 `LIMIT` 杜绝注入、URL 单段提取 + `.db` 后缀校验基本阻断路径穿越、默认绑定 `127.0.0.1`。Pages 工作流**只构建静态数据并发布 docs/，不运行任何联网调研**（无 curl/wget/requests/HTTP 调用）。迁移工具两者**幂等、可重复、可回滚**（备份仅一次、`INSERT OR REPLACE`、事务回滚、已存在硬链接短路）。inventory 的计数/配对经逐 inode 实测与 filesystem 一致（数据库唯一 inode 749、GEXF 唯一 inode 2384）。

**主要缺口**（新发现，均与子代理 1–3 无关）：
1. **后端 API 与分区数据解析不一致（P1）**：`list_databases()` 枚举 legacy + province 分区目录，但 `database_summary()`/`database_rows()` 只以 `DATABASE_DIR`（legacy）解析 `name`。当前 **93/749** 个数据库仅存在于 `data/provinces/*/database/`，这些库在 `/api/database/{name}` 与 `database_summaries.json` 中一律 `FileNotFoundError`。
2. **Pages 上 Explorer 链接全部失效（P2）**：Pages 只发布 `docs/`，但 `app.html` 用 `../` + `row.path` 链接到 `data/...`、`report/...`，这些文件不进产物 → 本地 `serve_app` 可点开，部署站点全是死链。
3. 项目声明的 Python 3.11+ 与本地 `python3`（3.9.6）不一致，`Path.hardlink_to`（3.10+）导致迁移脚本与 2 个测试在本地失败（详见 P2-3）。

---

## 问题清单

### 高（P1）

1. **`database_summary`/`database_rows` 只按 legacy 目录解析，province 分区库全部 404 / 记 error** —— `gov_relation/web.py:348-377`。
   `list_databases()` 走 `_partitioned_files(DATABASE_DIR,"database","*.db")`，同时枚举 legacy `data/database/*.db` 与 `data/provinces/<slug>/database/*.db`（去 hardlink 去重）。而 `database_summary(name)`/`database_rows(name,...)` 均执行 `DATABASE_DIR / name`（仅 legacy）。实测 **93/749** 个列表内数据库**仅存在于 province 目录**（如 `鸠江区_network.db`、`城中区_network.db`、`定州市_network.db`…），对它们：
   - `GET /api/database/鸠江区_network.db` → 404 `FileNotFoundError`（前端拿不到人数统计）；
   - `GET /api/database/鸠江区_network.db/persons` → 同样无法打开；
   - `static_payload()` 的 `database_summaries.json` 对这些条目记为 `{"name":..., "error": ...}`，统计缺失。
   旧提交的 `docs/assets/data/database_summaries.json`（8 月）只有 2 个 error，因为彼时这些库仍在 legacy 下；迁移到 province 后该缺陷即显现。修复：解析 name 时同时搜索 legacy 与 `PROVINCES_DIR/*/database/`（对照 `list_databases` 的 `_partitioned_files` 口径），`database_rows` 同理。建议加回归测试：构造仅存在于 province 的 `.db`，断言 summary/rows 可读。

### 中/整体一致（P2）

2. **`app.html` 的条目链接在 GitHub Pages 上全部失效（本地可点）** —— `docs/app.html`（`item()`、`renderList()` 用 `"../" + row.path`）。
   `row.path` 形如 `data/database/<x>.db`、`report/…`、`data/persons/…`。本地 `serve_app.py` 从 repo 根提供 `docs/`，`../` 落到 repo 根 → 能打开；但 Pages 产物**只有 `docs/`**（`pages.yml` 的 `upload-pages-artifact path: docs`），这些路径不在产物中 → 部署站点每个条目都是死链。`assets/data/*.json`（元数据）照常加载，故页面“看起来正常但点不开”。修复方向：静态模式下把链接改为指向产物内（或将 db/gexf/报告一并打包进 docs/assets/），本地 API 模式与静态模式分别生成 `href`。

3. **Python 版本漂移（3.9 vs 3.11+）使迁移工具与 2 个测试在本地环境直接崩** —— `scripts/migrate/migrate_legacy_to_provinces.py:104`、`tests/test_partitioned_inventory.py:18,56`。
   项目 `AGENTS.md` 与 `pages.yml` 声明 Python 3.11+，`Path.hardlink_to(...)` 自 3.10 才有；本机 `python3` 为 **3.9.6**（报 `AttributeError: 'PosixPath' object has no attribute 'hardlink_to'`），故 `migrate_legacy_to_provinces.py` 在本地会崩，`tests/test_partitioned_inventory.py` 2 个用例失败。真机上 `python3.12` 与 CI（3.11）不受影响——属**双手动运行环境漂移**，但仍宜在 README/文档明确 `python3.11+`，并在脚本顶部加版本守卫提示。

4. **静态站点生成与 inventory/report 口径不一致 + 可伸缩性** —— `gov_relation/web.py` `write_static_site_data()`/`generate_index_html()`。
   - **province 报告未渲染**：`write_static_site_data` 只对 `REPORT_DIR.glob("*.md")`（legacy report/）渲染 `docs/reports/*.html`，`data/provinces/*/reports/*.md` 不入产物；而 inventory/web 的报告计数（1506）含 province 报告（98 篇）→ `docs/reports/` 与计数、`list_reports()[*].html_path` 不一致。
   - **可伸缩性**：每次部署 `build_static_site_data.py` 都遍历 749 个库各做 4 次 `COUNT(*)` + 读并解析 7077 个 persona JSON + 渲染 1334 篇 legacy 报告 + 读 `data/TODO.json`。当前约数秒级（实测 list 0.06s、person JSON 1.25s），可接受，但会随资产线性增长；建议：略过非法库的代价已由 `static_payload` 妥善捕获（记录 `error` 而非抛断），结构健壮，仅提示后续可加缓存/并发。
   - 好消息：静态构建**不读** `data/platform/gov_relation.db`（199MB 统一库）——只读 legacy 分库+registry，因此大库不会卡死构建。

### 中低（P2/P3）

5. **`do_GET` 一律以 404 吞掉所有异常**（含 `500`/`ValueError`），读端可正常但不利于排查；且无认证。默认 `127.0.0.1` 安全，但 `--host 0.0.0.0` 时会把全部只读研究数据（751 库 + 7000 人档 + 计数）暴露到网络。建议文档标注“仅供本地/受信网络”，或加 token 开关。

6. **`database_rows` 未像 `database_summary` 校验 `.db` 后缀**（`web.py:368`）。若 `name` 指向一个目录名，sqlite 会以 `DatabaseError` 打开失败并被外层 except 捕获返回 404，暂无实际越权；建议与 summary 对齐加后缀约束，逻辑更统一。

---

## 通过项（确认）

- **只读安全**：所有 `sqlite3.connect` 均 `file:...?mode=ro`（web.py 中 summary/rows/central 共 5 处）；仅定义 `do_GET`，无 `do_POST/PUT/DELETE`；表名白名单 `{"persons","organizations","positions","relationships"}`；行数 `LIMIT ?` 参数化；URL 名仅取 `split("/")[3]` 单段 + `unquote`，`../`（含 `%2f` 解码后）会被拆成多段取不到穿越目标，且 `database_summary` 强制 `.db` 后缀 —— 未发现可得穿越/任意文件读取/注入。
- **静态文件服务**：`SimpleHTTPRequestHandler` 以 `directory=DOCS_DIR` 提供，Python 3.11+ 自带 `../` 越界防护。
- **inventory**：`collect_inventory()` 的 `_partitioned_paths` 按 `(st_dev, st_ino)` 去重，与 `web._partitioned_files` 口径一致；实测唯一 inode 数据库 749 / GEXF 2384，脚本输出一致（Databases:749、GEXF:2384、Person JSON:7077、Reports:1506）。配对 `db_stems−graph_stems=0`（无孤儿库）、`graph_stems−db_stems=1635`（**真实存在的** legacy 图无对应库，如 `aksai/baoding` 等，属历史图-only 资产，非误报）。
- **Pages 工作流**：无任何联网调研/科学调用，纯本地 build + upload/deploy；`permissions` 最小（contents:read、pages:write、id-token:write）。✓
- **迁移工具幂等**：`migrate_legacy_to_provinces.py` 对已存在硬链接短路（`existing-hardlink`）、dry-run 不 create、`FileExistsError` 拒绝覆盖；`upgrade_schema_v2_to_v3.py` 以 `has_v3_shape` 短路、`ADD COLUMN` 每列查重、backfill 查 `old_column`、`INSERT OR REPLACE` 打 `schema_meta`、异常 `rollback`、备份仅 `.pre-v3.bak` 一次 —— 可重复可回滚。残留风险：迁移采用硬链接设计，legacy 副本保留（审计友好）；`.pre-v3.bak` 会长期占空间；province 库与 legacy 库 inode 不同（多为重建的新 build），故 legacy+province 会同时存在于库内计数（749 既含两者，属现状而非迁移 bug）。

---

## 建议

1. **修复 P1（数据解析错位）**：在 `web.py` 增加 `_resolve_database(name)`，按 `_partitioned_files` 顺序在 legacy + `PROVINCES_DIR/*/database/` 中定位，`database_summary`/`database_rows` 统一走它；加回归测试（仅存在代理分区的库）。顺带把 `static_payload` 的 error 条目消掉。
2. **修复静态站点链接**：`app.html` 对部署（Pages）与本地（serve_app）分别生成 `href`——部署态指向产物内路径或禁用 `../data`、`../report` 链接，避免整页死链。
3. **统一 Python 版本**：文档/脚本加 `python3.11+` 守卫与 README 说明，替换测试中的 `hardlink_to` 用法以兼容旧解释器或固定使用 `python3.12` 运行。
4. **一致性**：把 province 报告也渲染进 `docs/reports/`（在 `write_static_site_data` 增加对 `PROVINCES_DIR/*/reports/*.md`），使报告产物与计数/`html_path` 对齐。
5. 补 `tests/test_web.py`（API 路由/只读/穿穿/write 端点不存在），巩固只读契约。

---

### 附：审查中运行的验证命令

```bash
python3 scripts/inventory.py                       # Databases 749 / GEXF 2384 / 孤儿图 1635
python3 - <<'EOF'  # 唯一 inode 计数核对
  find data/database data/provinces -name '*.db' -type f -exec stat -f %i {} \; | sort -u | wc -l   # 749
  find data/graph data/provinces -name '*.gexf' -type f -exec stat -f %i {} \; | sort -u | wc -l   # 2384
EOF
python3 -m pytest tests/test_inventory.py tests/test_migrate.py tests/test_legacy_province_migration.py tests/test_schema_migration.py -q  # 28 passed
python3 -m pytest tests/test_partitioned_inventory.py -q   # 2 failed（本地 3.9 hardlink_to）
python3 scripts/web 实测：93/749 库 database_summary FileNotFoundError
grep -nE "curl|requests|research|pip" .github/workflows/pages.yml  # 无联网
```