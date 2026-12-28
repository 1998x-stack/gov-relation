# 子代理 #1 —— 数据层与统一平台库审查报告

工作目录：`/Users/x/Desktop/gov-relation`
审查对象：`gov_relation/platform/`（schema.py / importer.py / resolution.py / quality.py / rights.py / identity.py）、`scripts/govdb.py`、`data/platform/gov_relation.db`、`tests/test_platform.py`、`tests/test_rights.py`
依据契约：`docs/ARCHITECTURE_V2.md`

---

## 【结论】

整体架构与 ARCHITECTURE_V2.md 的分层契约（Bronze/Silver/Evidence/Quality/Gold）吻合度高，实现保守、偏向 fail-closed。

- 分层 schema 完整：Bronze（datasets / raw_records / profile_documents）、Silver（persons / organizations / positions / relationships / person_statuses）、Evidence（sources / claims / evidence_links / entity_provenance）、Quality（quality_issues / resolution_candidates / ingest_runs）、Gold（7 个 `gold_*` 只读视图）均已建立，外键自洽（`PRAGMA foreign_key_check` 空、schema 测试通过）。
- 导入流程在 **raw_records 层无损**（每行整行 JSON + SHA-256 校验 + 去重），重复导入可幂等跳过（内容哈希一致）；schema v2→v3 的“不能仅凭版本戳证明迁移”问题处理得相当扎实（REQUIRED_V3_COLUMNS + `has_v3_shape()` + 拒绝隐式升级，测试覆盖）。
- 实体解析**足够保守**：同名不同出生即跳过，name-only 记录保持 dataset 作用域，候选写入独立的 `resolution_candidates`（不自动合并），符合“宁可误分离、不可误合并”。
- 权限/商用门**fail-closed**：默认 blocked（`rights_status='unknown'`、`commercial_use=0`）；签名方案（EC P-256 + ECDSA-SHA256，canonical payload，key 指纹校验，商业化需 `legal_memo_ref` + 明确 `commercial_distribution` + permitted_fields）完整且可审计；过期/不匹配/重叠决策原子回滚，测试覆盖良好。
- 测试：`tests/test_platform.py` + `tests/test_rights.py` 共 12 个用例 **全部通过**。

但存在 **1 个高严重度（但当前未触发的）原子发布数据丢失隐患**，以及若干中/低严重度字段映射、门控覆盖缺口（见下）。

---

## 【问题清单】

### 🔴 高严重度

**H1. `build` 原子发布存在 WAL 侧文件重命名竞态，可静默丢失已提交数据**
- 文件：`scripts/govdb.py:101-197`（重点 `conn.close()` @176 / `os.replace(building, destination)` @181 / `_cleanup_sqlite_sidecars(destination)` @185）
- 现象：build 写 `connect(building)` 即以 **WAL** 模式（schema.py `connect` → `PRAGMA journal_mode=WAL`）。`conn.close()` 在 SQLite 中**不保证**将 WAL checkp-in — 实测 1.5 万~5 万行提交后 close，`<name>-building-wal` 仍保留尾部未合并页。
- 随后 `os.replace(building, destination)` 只重命名主文件；此时未合并数据仍在 `<dest>.building-wal` 名下（而非 `<dest>-wal`）。`_cleanup_sqlite_sidecars(destination)` 先打开 `<dest>` 做 `wal_checkpoint(TRUNCATE)` ——因找不到匹配 WAL 而**空操作**，再把 `journal_mode=DELETE`，最后删除 `<name>.building-wal/-shm`。于是**仅存于孤儿 WAL 的已提交行被直接丢弃**（重放后 DB 无法打开/缺行）。
- 实测：在 `/tmp` 二例复现均出现该丢失（final count 出错 / `unable to open database file`）。当前线上 `data/platform/gov_relation.db` 因恰好在 close 前 checkp-in 而侥幸完整（integrity ok、person 27463），属“未触发但随时可触发”的竞态——**必须修复**。

### 🟠 中严重度

- **M1 旧库 `persons.education` 未映射到 v3 的 `persons.education`**
  文件：`importer.py:292-302`。当前语料 legacy `persons` 明确含 `education` 字段，v3 schema 也预留了该列，但导入 INSERT 仅映射 gender/ethnicity/birth/birthplace/native_place/party_join/work_start，**漏掉 education**（仅存活在 raw_records 的 payload_json 里）。Silver 层非准无损，且使 v3 新增字段在实际数据上形同虚设。

- **M2 legacy `organizations.parent` 层级被丢弃**
  文件：`importer.py:344-365`。legacy organizations 含 `parent` 列，未映射到 `parent_organization_id`（组织层级只存在于 raw_records）。当前不做组织合并问题不算大，但与“无损”契约不符。

- **M3 非核心 legacy 表被整体静默丢弃（不落 raw_records）**
  文件：`importer.py:20`（CORE_TABLES 仅 4 表）及 `import_legacy_database` 只遍历这 4 表。若某 legacy DB 含其它表（如 notes/sources/timeline），整表丢失且不进入 raw_records——违反“no field loss”。当前语料恰好只有 4 表，属潜在缺口。

- **M4 `release-check`/商用发布未落实 FRESHNESS 与 PRIVACY 门禁**
  文件：`quality.py:85-89`（`commercial_release_ready`）、`govdb.py:231-243`（`release_check`）。ARCHITECTURE_V2 明确要求发布需过“integrity、evidence、freshness、privacy”四门，但当前 release-ready 只判：无外键错误 + 无 open error + 商用黄金计数>0 —— 未校验数据新鲜度（`as_of`/`observed_at` 陈旧度），也无私隐门。且 `release_check` 仅返回退出码 I（3/0），本身**不强制导出方走 `gold_commercial_*` 视图**——是否只导出 cleared 源取决于下游导出器是否自觉使用黄金视图。

### 🟡 低严重度

- **L1 热门重名的整组直接跳过候选生成**：`resolution.py:58`（`len(group) > maximum_name_group(40)` → 整组跳过）。像“张伟”等大组永不进入 `resolution_candidates` 供复审；常数 40 无出处、无文档。
- **L2 重叠决策的生效取“最新”按 `rowid` 兜底，非契约顺序**：`schema.py` `gold_commercial_sources` 的 `ORDER BY datetime(effective_from) DESC, d2.rowid DESC`。重叠窗口中无 manifest 优先级概念；弱/撤销包在时间上晚到可覆盖按行号取法。风险低（生效日期模型基本自洽），但语义未显式契约。
- **L3 已吊销密钥的历史决策不回撤**：`rights.py` 的 `rights_review_keys` 支持 status='revoked'，但 `apply_manifest`/黄金视图不检查密钥当前状态；密钥吊销后其先前签名且在有效期内的决策仍可商用。属可接受的信任语义，但应成文为“决策依签发时可信度生效”。

---

## 【建议】

1. **（优先）修复 H1**：在 `os.replace` **之前**对 building 连接执行 `PRAGMA wal_checkpoint(TRUNCATE)`（或先切 `journal_mode=DELETE` 再 close），保证 `conn.close()` 后主文件已自足；`_cleanup_sqlite_sidecars` 中不要删除仍可能含数据的 `<name>.building-wal`，而应先把它作为正确命名的 WAL 合并进新文件。并新增回归测试：构建>1000 页数据→os.replace→复用现有清理逻辑，断言 final 行数与完整性不丢。
2. **补 Silver 字段映射**：`import_legacy_database` 映射 `persons.education`（`_first(row,"education")`），并把 organizations `parent` 链入 `parent_organization_id`；对任意非 CORE 表至少以 raw_record 全量收录，真正做到“no field loss”。
3. **补门禁**：为 `commercial_release_ready`/`release-check` 增加 freshness（最近 `observed_at`/`as_of` 距今阈值）与（若需）隐私字段门；在文档中明确“商用导出必须且只允许基于 `gold_commercial_*` 视图”，并给出导出端强制消费检查。
4. **低优先**：为 `maximum_name_group` 提供可配参数与说明，或将“整组跳过”改为“截断+记录 quality_issue”；明确黄金视图时间并列决策契约（以上午的 manifest/decision 顺序为准）；补充“吊销密钥后决策状态”的语义文档。
5. **测试补齐**（当前缺口最明显）：
   - 增加**正路径**测试：已受理 cleared 的源确实进入 `gold_commercial_*` 视图（本审查手动验证通过，但测试套缺）。
   - 增加 govdb `build --replace` 的原子发布/WAL 数据保全测试（防 H1 回归）。
   - 增加 `release-check` 命令级集成测试（0/其他退出码、门禁触发）。
   - 增加导入器字段无损（education/org parent/多余表）回归测试。
   - 增加 resolution 的 name-group 上限、不同出生同名校对、review merge 上下游不做自动合并的端到端测试。