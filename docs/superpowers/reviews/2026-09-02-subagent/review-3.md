# 子代理 #3 审查报告 —— 队列 / Worker / 调研流水线
工作目录：`/Users/x/Desktop/gov-relation`
审查对象：`gov_relation/queue.py`、`gov_relation/dispatch.py`、`gov_relation/todo.py`、`gov_relation/slugs.py`；`scripts/worker_loop.py`、`scripts/concurrency_gate.py`、`scripts/todo_queue.py`、`scripts/dispatch_todo.py`、`scripts/dispatch_batches.py`、`start_workers_nohup.sh`/`start_workers_tmux.sh`/`stop_workers.sh`/`worker_status.sh`、`scripts/process_tmp.py`（+skill 版 `.agents/skills/china-gov-network/scripts/process_tmp.py`）；`tests/test_queue`/`test_todo`/`test_dispatch`/`test_process_tmp*`。
验证基线：`tests/test_queue.py`、`test_todo.py`、`test_dispatch.py`、`test_process_tmp.py`、`test_process_tmp_province.py` **全部通过（65 + 10 passed, 未破坏）**；并实测了两个 CLI 运行时崩溃。

---

## 结论

核心并发状态机的**骨架是健康且自我一致的**：
- claim/done/fail/release 全部跑在 `queue_lock`（`mkdir` 原子互斥 + `owner.json` + 10 分钟 stale 自愈）内，串行化了对 `TODO.json` 与 `dispatch_state.json` 的读改写，**无死锁、无写-写竞态**；`save_state` 用临时文件 `tmp.replace` 原子落盘。
- **重复分配不会发生**：`claim_next` 在锁内把认领标记为 `active`，后续 worker 扫描 `find_next_claimable` 会跳过 `active` 与 `done`，多 worker 轮询同一队列不会拿到同一任务。
- worker_loop 的 `concurrency gate`（按 worker 的 lease 计数）在 **认领之前** 获取，使 active claim 数量与实际运行中的 agent 数量一致，避免“幽灵认领”。
- `process_tmp.py` 校验→apply 链路有良好防护：SQLite 用 `mode=ro&immutable=1` 只读打开、拒绝对非 v3 形状覆盖、默认拒绝覆盖已有目标，test 覆盖了 `FileExistsError` 拒绝路径。

**但存在 2 个已实测的 CLI 运行时崩溃**（`todo_queue.py fail`、`dispatch_todo.py`），以及 **崩溃 worker 的 active claim 无自动超时释放**、**git 提交路径过滤会漏/误提交** 等健壮性缺口。由于 worker_loop 走的是 `set_claim_status` 库函数（不经过坏掉的 CLI），生产流水线仍可运行，但运维与单独的派发工具不可用。

---

## 问题清单

### 高（P1）

1. **`scripts/todo_queue.py` 的 `fail` 子命令必然崩溃** —— `todo_queue.py:110` 在 `fail` 分支引用了未定义的 `claim`。`claim` 在 `done`/`release` 分支局部定义，在 `fail` 分支落到**模块级 `claim`（即 argparse 的 claim 子解析器对象）**，`claim.get(...)` 实测抛 `AttributeError: 'ArgumentParser' object has no attribute 'get'`（rc=1）。这使 CLI 的手动 `fail` 完全不可用——而 retries/blocked 阈值本来靠 `fail` 触发的 `attempts` 累积驱动，运维无法通过 CLI 标记失败并计数，只能依赖 worker_loop 库函数路径。
- 修复：`fail` 分支需与 `done`/`release` 一致地从 `queue_status()` 取 claim 上下文（或直接传 `province/parent_city`），而不是引用 `claim`。

2. **`scripts/dispatch_todo.py` 100% 崩溃** —— `dispatch_todo.py:34` 调用 `build_dispatch_plan(item, model=args.model)`，但函数签名为 `model_intent=`。实测抛 `TypeError: build_dispatch_plan() got an unexpected keyword argument 'model'`（rc=1）。该脚本作为独立派发工具完全不能用（`--next` 与 `--task-id` 均命中）。`tests/test_dispatch.py` 只测了 `build_dispatch_prompt/plan` 库函数，**没有覆盖 CLI 入口**，故未拦截。
- 修复：改为 `build_dispatch_plan(item, model_intent=args.model)` 并补一个 CLI 冒烟测试。

3. **崩溃 worker 的 `active` claim 无自动超时释放，任务会被无限搁置** —— `queue.py` 只有 `cleanup_worker_active_claims_unlocked` 清理**本 worker 自身**的遗留 active claim（worker_loop 下一个循环回归时用）；stale 自动释放只存在于**锁**（10min）与 **blocked**（24h）两条路径；active claim 本身没有年龄上限。若 worker-1 在构建中途被 `kill -9`/崩溃，其 `active` 任务既非 done 也非 blocked，其它 worker 的 `find_next_claimable` 会一直 `continue` 跳过它，任务**永久搁浅**直到有人手动 `todo_queue.py reconcile --release-active` 或 worker-1 重启。在长期 nohup 4 worker + 崩溃恢复场景下，这是最现实的卡死来源。
- 建议：为 active claim 增加“认领超时自动 release”逻辑（参照 concurrency lease 的 4h），或在 `find_next_claimable` 里对超过 N 分钟的 active claim 做 stale 接管（用 `claimed_at` 判断，避免与存活 worker 抢活）。

### 中（P2）

3. **git 提交路径过滤存在“漏提交”与“误提交”双向问题** —— `worker_loop.task_commit_paths`：
   - **漏**：`report/*{region}*`、`data/persons/*{region}*/*{province}*` 是 `Path.glob` **非递归** 且按中文 region/province 精确匹配，而报告/人物 JSON 文件名（`YYYYMMDD-安徽省-合肥市-...`）**不一定含 region 对应串**（如纯任务名 `瑶海区` 在 report/persons 中 0 命中，实测 `rglob` 也 0）。故报告与部分 person JSON **不会被提交**，任务“done 但残留未入库”的报告/人员数据。
   - **误提交（宽）**：`docs/assets/data/*.json` **一次性纳入全部 8 个静态站点 JSON**（`central_*.json`、`databases.json`、`inventory.json` 等，均未 gitignore），这些是由 `build_static_site_data.py` 全局生成的**他人/整个仓库**的产物，不按任务过滤，一次 commit 可能带上无关任务的站点数据。
   - 另有可靠性问题：`git_commit_task` 失败（`git add`/`commit` 出错）时 `worker_loop` 直接 `return 1`，**中止整个 worker 循环**，而不是跳过继续；`git addable` 用逐路径 `git check-ignore` 子进程，路径多时偏慢。
   - 说明：`data/TODO.json`、`*.db` 均被 `.gitignore` 过滤（`check-ignore` 会在 add 前剔除），所以不会因 db/TODO 导致整批 `git add` 失败——这一层是对的。
   - 建议：报告/人员提交改为**按 province 目录递归**并以日期+province 前缀匹配；任务提交范围只保留本任务明确产物（build_script/gexf/persons 按任务 id 前缀），`docs/assets/data` 改由专门的静态站构建提交，或每任务只 commit 其 `task_id` 前缀路径。

4. **`set_claim_status(..., "done")` 本身不做 canonical artifact 校验** —— 校验逻辑只存在于调用方（`todo_queue.py done` 先查 `canonical_artifacts_ready`；`worker_loop` 在 `--auto-done` 下先查）。任何直接调用 `set_claim_status("done")` 的入口会**无校验地**把 TODO 标 done。属于接口不封闭，建议在 `set_claim_status` 的 `done` 分支内也做一次 `canonical_artifacts_ready` 检查（默认可配置为只告警不阻断，避免 `--skip-artifact-check` 语义丢失）。

5. **`MAX_RECLAIM_ATTEMPTS=10` 的“静默跳过”会永久遗弃任务** —— `find_next_claimable` 在 `total_attempts >= 10` 时 `continue`，既不 blocked 也非 done、无任何标记/告警，任务就此**永远不会被认领**。在 release/失败频发的任务上可能无声弃养。

### 低（P3）

6. **认证度命名 / 归档路径小债**：审查范围里写的包路径是 `gov/relation/*`，实际包名为 `gov_relation/`（AGENTS.md 也写 `gov_relation/`）。README/审查说明中引用旧名偶有出入。
7. **process_tmp 的 report 分类过于宽松**：任何 `.md`/`.html`（包括 agent 随手写的 notes、scratch 说明，不含 checkpoint_/manifest）都会在 apply 时被promote 到 `report/`。建议对非规定的报告命名（如 `YYYYMMDD-<省>-<市>-...`）降级为 `unknown` 或不 promote，避免把草稿塞进 report。
8. **`dispatch_batches.py` 只遍历顶层 `tasks`，不含子任务（sub_tasks）**，而队列 `iter_items` 会认领 subtask；`--list --n` 只对 province 顶层 `tasks` 计数，与队列实际待办可能有出入（可作列表参考，不影响 worker 流水线）。
9. **`concurrency_gate` lease 4h 过期**：`LEASE_TIMEOUT_SECONDS = 4h`，若 opencode 调研 >4h，该 worker 的 lease 会被其它 worker 视为 stale 清掉，从而**并发数可超 `max_active`**。目前实际触发需多 worker 同时跑 >4h，风险较低；建议与异常长任务提示/分段提交配合，或对“仍持有 claim”的 worker 不清其 lease。
10. **CLI 端到端回归缺失**：`tests/` 无 `test_todo_queue.py` / `test_dispatch_todo.py` / `test_worker_loop.py` 入口级测试（现有 test_dispatch 只到库函数），导致上述 P1 崩溃长期未被发现。

---

## 建议

1. **修 P1**：`todo_queue.py fail` 分支改为从 `queue_status()` 取 claim 上下文传省/父市（与 `done`/`release` 一致）；`dispatch_todo.py` 改 `model_intent=args.model`。
2. **补 stale active claim 自动接管**：在 `find_next_claimable` 或 claim 前，对 `claimed_at`/`updated_at` 超过阈值（如 6~8h）的 `active` claim 由任意 worker 安全置为 `released`（并校验 canonical，若已 ready 则 done），与 worker_id 无关。加回归测试。
3. **收窄并补全 git 提交范围**：人物/报告改用 province 目录 + 日期前缀精确 glob；`docs/assets/data` 从任务提交中移除（交静态站脚本）；git 失败改为“记录并跳过”而非中止整个 worker 循环。
4. **在 `set_claim_status(done)` 内加 canonical 校验**（fail-closed，保留 `--skip` 逃生口），并把 `MAX_RECLAIM_ATTEMPTS` 超出改为“block 并写 blocked_reason”而非静默 continue。
5. **新增 CLI 冒烟测试**：`tests/test_todo_queue_cli.py`（claim/fail/done/release/status/reconcile 退出码）、`tests/test_dispatch_todo_cli.py`、并给 `process_tmp` 补一条“report 分类误伤草稿”用例。

---

### 附：审查中运行的验证命令

```bash
python3 -m pytest tests/test_queue.py tests/test_todo.py tests/test_dispatch.py tests/test_process_tmp.py tests/test_process_tmp_province.py -q
# 65 passed (queue/todo/dispatch) + 10 passed (process_tmp)

# 实测 P1 崩溃
python3 scripts/dispatch_todo.py --next --model standard
# TypeError: build_dispatch_plan() got an unexpected keyword argument 'model'
python3 scripts/todo_queue.py fail --task-id x --worker-id w
# AttributeError: 'ArgumentParser' object has no attribute 'get'

# git 提交范围抽查
ls report | grep -i 瑶海区        # 0 命中（非递归 glob 漏）
find report -name '*瑶海区*'     # 0 命中
ls docs/assets/data/             # 8 个全局 JSON（误提交宽范围）
```