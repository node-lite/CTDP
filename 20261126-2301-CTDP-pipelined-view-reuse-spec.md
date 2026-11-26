# 20261126-2301 · CTDP Pipelined + Prepared-View Reuse 实验规范

> 给任意一个新的 AI session：读完本文后，你应当能够
> 1. 解释 CTDP 是什么、解决什么问题、当前代码和数据在哪里；
> 2. 复现我们已经做过的 CTDP Pipelined Pilot（P0–P4）；
> 3. 按本文唯一改动实现并跑通 **预热产物直接被任务复用** 的新实验；
> 4. 导出与现有交付同口径的报告、原始记录、图和验收。
>
> 本文是执行规范，不是结果。禁止用 sleep、模拟耗时、CostDB 加和、读取旧报告数字替代真实安装/测试。

---

## 0. TL;DR

- 现有 P4 的“预热”只把包灌进 native PM cache，**安装出来的 `node_modules` 和 build 产物全部丢弃**；任务真正运行时还要再 install 一次，所以预热是**额外的重复安装**，重叠窗口又小，最终没有收益。
- 新实验只改一件事：**预热产物是一个完整的 prepared view（每个 root 的 `node_modules` + install 产生的 overlay 文件），任务直接 attach 这个 view 来跑，不再执行 install。**
- **所有方法都必须使用同一套 view 复用机制**（P0-R/P1-R/P2-R/P3-R/P4-R）。只让 CTDP 复用、原生基线仍重复安装，结果无效。
- 每次 run 每个 profile 只安装 **一次**（8 个 profile = 8 次 view 准备），任务阶段只有 attach + patch + test + cleanup。
- 核心问题：去掉重复安装后，**P4-R 的流水线重叠是否能真正降低 makespan，且相对 P0-R（按需 + 复用）/P2-R（原生流水线 + 复用）仍有优势**。

---

## 1. CTDP 是什么

### 1.1 一句话

**CTDP（Cross-Task Dependency Preparation）**：在执行一批 JS/TS 任务之前，先扫描所有 profile，用真实包管理器解析 lockfile，把相同不可变 artifact 去重后预取到全局 CAS，再生成各 package manager 的原生缓存和本地 registry；任务安装时从本地获取，而不是重复访问公网。

CTDP 只负责**依赖准备 / 下载 / 物化**，不负责任务排序、环境复用、浏览器/DB、RL 训练。

### 1.2 输入与覆盖

- 固定 64 个 SWE-smith JS/TS profile：`/mnt/Data/xingkun/node-lite/CTDP/swe_smith_64_project_ids.txt`
- 包管理器：npm、pnpm、Yarn Classic v1、Yarn Berry v2+、Bun
- 每个 profile 有 commit、Node 版本、一个或多个 dependency root、原始 install 命令、lockfile
- 数据来源：SWE-smith JS/TS instance 数据集（11,105 条 instance），但本实验的单位是 **profile dependency preparation**，不是 11,105 个 SWE 任务。

### 1.3 CTDP 管线

代码：`/mnt/Data/xingkun/node-lite/CTDP/`

```text
./nodelite-deps discover  --ids swe_smith_64_project_ids.txt --out out
./nodelite-deps resolve   --out out
./nodelite-deps normalize --out out
./nodelite-deps aggregate --out out
./nodelite-deps prefetch  --out out --jobs 8
./nodelite-deps warm-cache --out out
./nodelite-deps validate  --out out
```

产物：

- `out/cas/`：全局内容寻址 artifact store
- `out/native-cache/<pm>/<version>/`：npm/pnpm/yarn/bun 原生 cache
- `out/prefetch.json`：artifact 清单、bytes、`referenced_by`
- `out/warm-cache.json`：每个 PM/版本的原生 cache 路径
- `out/resolution.json`：每个 profile/root 的 source/resolved lock、hash、resolution mode
- `out/validation.json`：G1/G2 验证结果
- `LocalArtifactRegistry`（`src/nodelite_deps/registry.py`）：本地 npm-compatible registry，直接从 CAS 提供 tarball/packument

### 1.4 当前机器上的 CTDP 状态

- 代码 HEAD：`f7357454e749fa53989e2e548319f835adf4c121`（2026-09-05）
- 已有 10-profile CTDP out：`/mnt/Data/xingkun/node-lite/ctdp_only/ctdp-out`
  - 10,487 个 unique artifact，prefetch payload 3.63 GB
  - native cache 约 8–9 GB；CAS 约 3.6 GB
  - pnpm 9.15.0 和 Yarn Berry 4.10.3 的 warm-cache 为 `partial`（真实发现，不要隐藏）
- async 单独 out：`/mnt/Data/xingkun/node-lite/rg_cdb/ctdp-async-out`
- 预构建 view（仅供 precheck/参考）：`/mnt/Data/xingkun/node-lite/rg_cdb/views/`
- 注意：**CAS 是预置的公开 artifact store**。当前实验中的 CTDP 准备是“本地 registry + native cache 物化”，不是从公网重新下载全部 artifact；新实验必须显式声明这一点，Full 若要做公网下载流水线需用空 CAS 重跑。

---

## 2. 已有实验（必须理解，但不要直接复用其数字）

### 2.1 v1：CTDP Standalone Pilot

目录：`experiment_result/20261126-CTDP-ablation-speedup-test/v1-notpipelined/`

方法：B0 Fresh、B1 Native PM Cache、B2 Native PM Prewarm、M CTDP；10 profiles × 2 轮 × 1 次独立运行。

关键结果（历史值）：

| Method | Offline prep | R1 | R2 | Total | Internet | Storage |
|---|---:|---:|---:|---:|---:|---:|
| B0 | 0 | 228.7 | 232.6 | 461.2 | 3.02 GB | 0 |
| B1 | 0 | 223.0 | 151.9 | 374.9 | 1.63 GB | 4.57 GB |
| B2 | 227.2 | 163.7 | 279.1 | 670.1 | 1.78 GB | 4.57 GB |
| M CTDP | 839.3 | 149.3 | 150.2 | 1138.7 | 3.92 GB | 11.89 GB |

结论：CTDP 在线只与 B1 第二轮打平；839 s 预准备在两轮内无法回本；存储 2.6×。

### 2.2 v2：CTDP Pipelined Pilot

目录：`experiment_result/20261126-CTDP-ablation-speedup-test/v2/`

方法：P0/P1/P2/P3/P4，8 profiles、30 个真实 SWE-smith 任务、单 seed。

| Method | TTFE | Makespan | Full | Overlap | Valid |
|---|---:|---:|---:|---:|---:|
| P0 Native Demand | 15.6 | 580.0 | 580.0 | 0 | 30/30 |
| P1 Native Eager | 111.9 | 651.7 | 651.8 | 0 | 30/30 |
| P2 Native Pipelined | 13.9 | 624.2 | 624.2 | 7.9 | 30/30 |
| P3 CTDP Eager | 95.0 | 639.3 | 639.3 | 0 | 30/30 |
| P4 CTDP Pipelined | 12.0 | 582.4 | 582.4 | 4.3 | 30/30 |

结论：

- 首任务 TTFE：P4 vs P3 `7.92×`；
- 整批：P4 vs P3 `1.10×`，P4 vs P0 `1.00×`；
- 任务执行只有 targeted F2P 测试（30 个任务合计约 66 s），后台准备约 140 s，重叠只有 4.3 s；
- **根本问题**：P4 预热只填 native cache，任务仍要再 install；预热是额外重复安装，重叠无法抵消。

### 2.3 本实验要修正的正是这一点

把“预热安装”的产物保留下来，任务直接复用，从而：

```text
旧 P4：
  bg: 安装 profile B（填 cache，node_modules 丢弃）
  task B: 再从 cache 安装一次 B → node_modules → 跑测试

新 P4-R：
  bg: 安装 profile B，保存完整 view（node_modules + overlay）
  task B: attach view B → 跑测试（不再 install）
```

---

## 3. 新实验目标与假设

### 3.1 核心问题

**在预热产物直接复用后，CTDP Pipelined 能否比 CTDP Eager、Native Pipelined、Native Demand 更快？**

### 3.2 假设

- **H1（流水线本身）**：P4-R 相比 P3-R，首任务等待和 batch makespan 降低；且总安装次数相同（8 次/run），收益来自重叠而不是少做工作。
- **H2（CTDP 增量）**：P4-R 相比 P2-R 有额外收益（跨 PM artifact 去重、本地 registry、下载减少）。
- **H3（相对按需）**：P4-R 相比 P0-R（按需 + view 复用）提高有效吞吐，且不改变任务结果。
- **H4（长任务）**：如果任务执行窗口足够长，P4-R 的收益应更大；当前 2 s/task 的短测试会低估流水线。

### 3.3 判断边界

- 只测依赖准备与 view 复用，不启用 Resource Graph 的任务排序、CostDB、Seed Priority Queue、动态放置。
- 前台严格 FIFO / 预定顺序；单 worker、单前台槽位。
- 允许共享不可变下载 artifact 和 native cache；**允许复用 prepared view**（这是本次唯一改动，与旧 pipeline 规则不同）。
- 不允许多个任务同时跑；不允许多个任务共享同一个可写 workspace。

---

## 4. 固定输入（必须完全一致）

### 4.1 机器与工具

- Host：`hydu8x5090gpu`（384 vCPU，Linux x86_64）
- Python 3.12
- Node：
  - 18：`/mnt/Data/xingkun/node-lite/pilot/toolchain/node-v18.20.8-linux-x64/bin`
  - 20：`/mnt/Data/xingkun/node-lite/pilot/toolchain/node-v20.19.5-linux-x64/bin`
  - 22：`/home/xingkun/.local/bin`
- PM 二进制（已固定）：
  - `/mnt/Data/xingkun/node-lite/ctdp_only/tools/pm/pnpm`（9.15.0）
  - `yarn-classic`（1.22.22）
  - `yarn-berry-3`（3.2.3）
  - `yarn-berry-4`（4.10.3）
  - `bun-1.3`（1.3.7）
  - `bun-1.2`（1.2.18）
- 磁盘：`/mnt/Data` 约 1.3 TB 可用；view 总量约 4 GB。
- Docker daemon 不可用；`unshare` 被拒绝；所有执行直接在宿主进行。

### 4.2 Profile 与任务

- Profile manifest：`/mnt/Data/xingkun/node-lite/rg_cdb/profile_manifest.jsonl`（8 个）
- 选中任务：`/mnt/Data/xingkun/node-lite/rg_cdb/state/selected_tasks.json`
- 预检结果：`/mnt/Data/xingkun/node-lite/rg_cdb/state/precheck.json`
- 任务顺序：`/mnt/Data/xingkun/node-lite/rg_cdb/state/task_order.json`（30 条，seed 20261126）
- 任务定义：SWE-smith instance 的 `patch` + F2P 测试文件；每个任务真实执行：
  1. 复制源码到新 workspace；
  2. attach view；
  3. `git apply` 任务 patch；
  4. 运行 F2P 涉及的 1–3 个测试文件；
  5. 与冻结参考失败集合比对；
  6. 删除 workspace。

8 个 profile / 30 任务：

| Profile | PM | 任务数 |
|---|---|---:|
| axios | npm 18 | 4 |
| dayjs | npm 18 | 4 |
| ws | npm 18 | 4 |
| audiobookshelf | npm 18，双 root（`.` + `client`） | 4 |
| redux-saga | Yarn Classic 1.22.22 | 4 |
| pdfkit | Yarn Berry 4.10.3 | 4 |
| emotion | Yarn Berry 3.2.3 | 4 |
| async | npm 18 | 2（仅 2 个任务通过预检） |

### 4.3 源码与 CTDP 状态

- 源码：`/mnt/Data/xingkun/node-lite/ctdp_only/sources/<safe_profile_id>/`（精确 commit）
- 主 CTDP out：`/mnt/Data/xingkun/node-lite/ctdp_only/ctdp-out`
- async CTDP out：`/mnt/Data/xingkun/node-lite/rg_cdb/ctdp-async-out`
- 参考 view（仅用于 precheck / 对照，不要作为正式 run 的起点）：
  `/mnt/Data/xingkun/node-lite/rg_cdb/views/<safe_profile_id>/`
  - `node_modules` 或 `client/node_modules`
  - `overlay/`：install 产生的生成文件（例如 redux-saga/emotion 的 `packages/*/dist`，audiobookshelf 的 `client/.nuxt`、`client/.output`）
- 原生 B2 cache（仅 P1-R/P2-R 的 native 预热可用）：
  `/mnt/Data/xingkun/node-lite/ctdp_only/caches/B2/`

### 4.4 任务参考结果

`precheck.json` 的 `fails_all` 是每个任务的冻结失败集合；新实验中必须逐任务比对，不能只看 exit code。

---

## 5. 旧实现（必须读，理解差异）

代码：

- `/mnt/Data/xingkun/node-lite/CTDP/experiments/ctdp_pipelined/pip_lib.py`
- `/mnt/Data/xingkun/node-lite/CTDP/experiments/ctdp_pipelined/run_pip.py`
- `/mnt/Data/xingkun/node-lite/rg_cdb/code/task_runner.py`（`run_tests` 等）

旧 `pip_lib.install(profile, ws, cache_root, registry, bin_dir)`：

1. 对缺失源锁的 profile 复制 CTDP canonical lock，追加 `package-lock=true`；
2. 若有 registry：`registry.rewrite(ws)` 把 package.json/lock 的 URL 重写到本地 CAS；
3. 对每个 root：设置 native cache、Node/PM PATH、registry 环境；
4. 依次执行 profile 的原始 `install_commands`；
5. 返回 `ok` 与每条命令耗时。

旧 `pip_lib.prewarm(profile, cache_root, registry, bin_dir, run_id)`：

1. 复制源码到 `work/<run>/prewarm/<profile>`；
2. 调用 `install`；
3. **`shutil.rmtree(ws)` 丢掉 node_modules 和所有 build 产物**；
4. 只留下 `cache/<run>/native/<pm>`。

旧 `run_pip.run_method`：

- `pipeline`：先 `execute(first)`，在 first 的 install 之后、test 之前启动其余 profile 的 `prewarm` 后台任务；之后每个任务 `ensure(profile)` 等待自己的 prewarm，再执行。
- `eager`：先启动所有 prewarm，等全部完成后执行所有任务。
- `demand`：不预取，任务安装时填 cache。

**这就是新实验要改的地方：预热的 `ws` 不再删除，而是保存为 view；任务不再 install，而是 attach。**

---

## 6. 新语义：Prepared View Reuse

### 6.1 View 的定义

一个 profile 的 prepared view 是“在干净源码上执行一次真实 install 后，得到的、可被同一 profile 的任务直接复用的依赖环境”。

包含：

1. 每个 dependency root 的 `node_modules/`（包括 audiobookshelf 的 `client/node_modules/`）；
2. install 命令产生的 overlay 文件（相对路径）：
   - redux-saga / emotion：`packages/*/dist/**` 等 preconstruct 产物；
   - audiobookshelf：`client/.nuxt/**`、`client/.output/**` 等；
   - 其他 profile：`prep_views2.py` 的 overlay 清单为准；
3. `manifest.json`：profile、commit、Node/PM、lock hashes、安装命令、每个 root 的 node_modules 统计、overlay 文件 hash、总 bytes、install_ms、created_at。

**不包含**：源码本身、任务 patch、测试结果、测试进程、可写临时文件、jest/vitest transform cache（除非 install 命令显式生成，且 overlay 捕获）。

### 6.2 兼容键

```text
view_key = sha256(
  profile_id + "|" + repo_commit + "|" + node_version + "|" +
  package_manager + "|" + variant + "|" + pm_version + "|" +
  root_lock_hash[0] + "|" + root_lock_hash[1] + ...
)
```

`root_lock_hash` 使用 `resolution.json` 的 `source_lockfile_sha256` 或 `resolved_lockfile_sha256`；缺失时用 canonical resolved hash。

view 只对相同 key 复用。任务 patch 不进入 key（patch 只改源码，不改依赖）。

### 6.3 View 缓存

- 位置：`pip_reuse_work/cache/<run_id>/views/<view_key>/`
- 容量：Pilot 固定 **8**（8 个 profile 全部可驻留）；Full 另做容量 2 的敏感性。
- 淘汰：LRU；淘汰时删除整个 view 目录并记录 `evict` 事件与耗时。
- 每次 run 从空 views 目录开始；禁止把上一个 run 的 view 带入。
- 每个 view 只由一次 `prepare_view` 创建；不允许两个线程同时准备同一个 key（per-key lock）。
- 正式 run 不得直接使用 `rg_cdb/views/` 的预构建 view；它只用于 precheck/参考。

### 6.4 View 准备

`prepare_view(profile, run_id, registry, bin_dir, cache_root)`：

1. 建临时 workspace `work/<run>/views_build/<profile>`，复制源码；
2. 处理 canonical lock（缺失源锁的 profile）；
3. 若 CTDP provider：`registry.rewrite(ws)`；
4. 对每个 root 设置 native cache、Node/PM PATH、registry 环境；
5. 执行 profile 的原始 install 命令（完整语义，包含 lifecycle/build）；
6. 校验每个 root 的 `node_modules` 存在；
7. 把每个 root 的 `node_modules` 复制/硬链到 view：`view/roots/<root>/node_modules`；
8. 计算 overlay：install 前对源码快照（相对路径 → sha256），install 后重新快照；新增或修改的文件按相对路径复制到 `view/overlay/`。`rg_cdb/views/<safe>/overlay` 只能作为“已知可能生成哪些文件”的参考，**不能直接把旧 view 的 overlay 文件复制进新 view**；
9. 写 `manifest.json`（含 hash、bytes、install_ms、commands）；
10. 删除临时 ws；
11. 记录 `view_prepare_ms`、`view_bytes`、`install_commands`、`cache_bytes`。

> 注意：view 准备本身必须是真实 install；不能从 `rg_cdb/views` 直接复制作为正式 run 的 view。

### 6.5 View attach

`attach_view(profile, ws, view)`：

1. 对每个 root：
   - `src = view/roots/<root>/node_modules`
   - `dst = ws/<root>/node_modules`
   - `cp -al src dst`（硬链接；同文件系统）
2. 对 `view/overlay/**` 的每个文件：`cp -a` 到 `ws` 对应相对路径；
3. 记录 `attach_ms`、文件数、bytes。

attach **不执行任何包管理器命令**。

### 6.6 任务执行

```text
copy source -> ws
attach_view(profile, ws, view)
git apply task.patch
run targeted test files (mocha/jest)
compare failure set with reference
rm -rf ws
```

- 每个任务自己一个 workspace；任务之间不复用可写状态。
- 不执行 install；不执行 `npm ci`/`yarn`/`pnpm`/`bun`。
- 测试命令与旧 experiments 完全一致：
  - mocha：`./node_modules/.bin/mocha <files> --reporter json --timeout 30000 --exit`；若 `.bin/mocha` 不存在，用 `node node_modules/mocha/bin/mocha`。
  - jest：`./node_modules/.bin/jest <files> --json --outputFile=... --ci --runInBand --silent`；若 `.bin/jest` 不存在，用 `node node_modules/jest/bin/jest.js`。
- 参考失败集合来自 `precheck.json` 的 `fails_all`；`valid = set(actual_failures) == set(reference_failures)`。

### 6.7 污染与完整性

- 硬链接 attach 后，测试如果写 `node_modules` 会污染 view。要求：
  - 每个任务结束后，抽样校验 view 的 `manifest.json` 中 1% 文件的 sha256；若变化，标记 `view_polluted` 并重建该 view；
  - 记录 `pollution_checks` 事件。
- 如果某 profile 的测试确实会写 node_modules，改为 `cp -a` 真实复制（记录 attach 成本）；不要静默污染。
- view 的 overlay 是复制，不是硬链；任务写 overlay 不影响 view。

---

## 7. 新方法矩阵（必须六组，P5-R 可阻塞但要保留证据）

所有方法都使用 **同一套 prepared-view reuse**；唯一变量是“谁准备、什么时候准备”。

| ID | Method | 依赖获取 | View 准备时机 | 任务阶段 | 与任务重叠 |
|---|---|---|---|---|---|
| **P0-R** | Native PM Demand + View Reuse | 原生 PM + 网络/native cache | 任务第一次需要该 profile 时创建 view；后续 attach | attach | 否 |
| **P1-R** | Native PM Eager Prewarm + View Reuse | 原生 PM | 先把 8 个 profile 的 view 全部准备好，再执行任务 | attach | 否 |
| **P2-R** | Native PM Pipelined + View Reuse | 原生 PM | 首任务 view 前台准备；其余 view 后台准备 | attach | 是 |
| **P3-R** | CTDP Eager + View Reuse | CTDP CAS + 本地 registry + native cache | 先准备全部 view，再执行任务 | attach | 否 |
| **P4-R** | **CTDP Pipelined + View Reuse（Ours）** | 同 P3-R | 首任务 view 前台准备；其余 view 后台准备 | attach | 是 |
| **P5-R** | Shared Registry Proxy Pipelined + View Reuse | 原生 PM + Verdaccio 类代理 | 与 P2-R/P4-R 相同 | attach | 是 |

### 7.1 公平性红线

1. 所有方法使用相同 8 个 profile、30 个任务、相同顺序、相同 patch、相同测试命令、相同 seed。
2. 所有方法都使用 view reuse；**不允许 CTDP 复用、native 不复用**。
3. 每个方法每次 run 从空 view cache、空 native cache 开始；view capacity 8。
4. 同一 Node/PM 版本；同一 install 命令；同一 canonical lock 处理。
5. 后台 worker 固定 2；所有方法一致。
6. CTDP 的 CAS 是预置公共 artifact store；P3-R/P4-R 不从公网重新下载全部 artifact，P0-R/P1-R/P2-R 使用原生 PM 网络/native cache。这是本轮已知口径差异，必须在报告中声明；Full 若要严格 H2，应在空 CAS 上重跑 CTDP。
7. P5-R 未运行则标 NOT RUN，不得用 P2-R 冒充。

### 7.2 每个方法的精确行为

**P0-R（Demand + Reuse）**

```
for task in order:
    if view(task.profile) missing:
        prepare_view(task.profile)     # 前台，真实 install
    attach_view(task.profile)
    task_execute()
    cleanup
```

- 没有后台预取。
- 后续同 profile 任务直接 attach。
- 第一次遇到 profile 的安装阻塞该任务。

**P1-R（Native Eager + Reuse）**

```
pool=2
prepare all 8 views in parallel; wait all
for task in order:
    attach_view(task.profile)
    task_execute()
    cleanup
```

- 首任务要等全部 view 完成（TTFE 高）。
- 没有后台重叠。

**P2-R（Native Pipelined + Reuse）**

```
prepare first task view (foreground)
start first task exec
start background prepare for remaining 7 profiles (2 workers)
for remaining tasks:
    ensure(view(profile))   # 若还在准备，等待
    attach_view; task_execute; cleanup
```

**P3-R（CTDP Eager + Reuse）**

同 P1-R，但 view 准备使用 CTDP registry + native cache。

**P4-R（CTDP Pipelined + Reuse）**

同 P2-R，但 view 准备使用 CTDP registry + native cache。

**P5-R（Shared Proxy Pipelined + Reuse）**

同 P2-R，但 native PM 指向 Verdaccio/共享 proxy；未配置时保留失败证据，状态 PARTIAL。

---

## 8. 实现步骤

### 8.1 目录

新建：

```text
/mnt/Data/xingkun/node-lite/CTDP/experiments/ctdp_pipelined_reuse/
```

工作目录：

```text
/mnt/Data/xingkun/node-lite/pip_reuse_work/
  cache/<run>/views/
  work/<run>/
  logs/<run>/
  results/<run>.json
  analysis/
  figures/
```

交付：

```text
/mnt/Data/xingkun/node-lite/experiment_result/20261127-CTDP-pipelined-reuse/
```

（如果用户另行指定目录，以用户为准。）

### 8.2 代码模块

建议：

- `view_lib.py`：view key、prepare、attach、verify、evict、manifest。
- `run_reuse.py`：方法矩阵、前后台调度、事件记录、任务执行。
- `analyze_reuse.py`：表、speedup、overlap、correctness。
- `figures_reuse.py`：timeline / cumulative / view prep。
- `report_reuse.py`：final_report、pilot_summary。
- `export_reuse.py`：交付目录 + SHA256SUMS。

可以复用：

- `pip_lib.py` 的 `install`、`env`、canonical lock 处理、PM 工具；
- `task_runner.py` 的 `run_tests`、`apply_patch`、`copy_source`；
- `rg_lib.py` 的 profile/registry 加载。

### 8.3 关键函数签名

```python
@dataclass
class View:
    key: str
    profile_id: str
    path: Path
    manifest: dict
    created_at: float

def view_key(profile: dict, registry: Registry) -> str: ...
def prepare_view(profile, run_id, registry, bin_dir, cache_root, views_root) -> tuple[View, dict]: ...
def attach_view(profile, ws, view) -> dict: ...
def verify_view(view, sample_ratio=0.01) -> dict: ...
def evict_view(view) -> dict: ...
```

`prepare_view` 返回 `view_prepare_ms`、`install_commands`、`view_bytes`、`attach_manifest`。

### 8.4 后台调度伪代码

```python
pool = ThreadPoolExecutor(max_workers=2)
futures = {}
locked = {}

def ensure_view(profile):
    key = view_key(profile)
    if view_cache.hit(key): return attach(...)
    if key in futures:
        wait_start = now()
        futures[key].result()
        wait_ms += ...
    return attach(...)

def start_bg(profile):
    if key in view_cache or key in futures: return
    futures[key] = pool.submit(prepare_and_store, profile)

# P2-R/P4-R
first = tasks[0]
prepare_view(first.profile)         # foreground
view_cache.put(...)
start_task_exec(first)
for p in remaining_profiles: start_bg(p)
for task in tasks[1:]:
    ensure_view(task.profile)
    attach_task(task)
```

### 8.5 事件 schema

`stage_events.jsonl` 每条：

```json
{
  "run_id": "P4-R",
  "event": "view_prepare_start|view_prepare_end|view_attach|task_start|exec_start|exec_end|cleanup_end|view_evict|view_polluted|wait_start|wait_end|run_start|run_end",
  "ts_ns": 123456789,
  "profile_id": "swesmith/...",
  "task_id": "...",
  "view_key": "...",
  "ms": 123.4,
  "ok": true,
  "context": {}
}
```

`task_runs.jsonl` 每条：

```json
{
  "run_id": "P4-R",
  "task_id": "...",
  "profile_id": "...",
  "view_key": "...",
  "view_hit": true,
  "view_prepare_ms": 0,
  "attach_ms": 321.0,
  "patch_ms": 1.2,
  "test_ms": 1800.0,
  "cleanup_ms": 300.0,
  "wait_ms": 0,
  "valid": true,
  "ready": true,
  "reference_failures": [...],
  "actual_failures": [...],
  "cache_hit": true
}
```

`view_manifest.json`：

```json
{
  "schema_version": 1,
  "view_key": "...",
  "profile_id": "...",
  "safe_profile_id": "...",
  "commit": "...",
  "node_version": "18",
  "package_manager": "npm",
  "variant": null,
  "pm_version": null,
  "lock_hashes": [{"root": ".", "source": "...", "resolved": "..."}],
  "install_commands": ["npm install"],
  "created_at": "...",
  "install_ms": 12000.0,
  "roots": [{"root": ".", "node_modules_bytes": 123, "files": 1000}],
  "overlay": [{"path": "packages/core/dist/index.js", "sha256": "...", "bytes": 123}],
  "total_bytes": 123456789
}
```

### 8.6 任务执行

复用 `T.run_tests`，但去掉所有 install：

```python
def execute_task(task, view):
    ws = copy_source(task.profile)
    attach_ms = attach_view(task.profile, ws, view)
    patch_ok = apply_patch(ws, task.patch)
    test_ms, rc, fails, passes, stderr = T.run_tests(task.profile, task, ws)
    valid = set(fails) == set(task.reference_failures)
    cleanup
```

### 8.7 方法启动顺序

每个方法独立 run，顺序固定：

```text
P0-R, P1-R, P2-R, P3-R, P4-R, [P5-R]
```

每个 run 开始前：

- 删除 `cache/<run>/views`；
- 删除 `work/<run>`；
- 确认 8 个 profile 的 view key 一致；
- 记录 run_config。

---

## 9. 运行命令

### 9.1 环境检查

```bash
cd /mnt/Data/xingkun/node-lite/CTDP/experiments/ctdp_pipelined_reuse
python3 -c "import sys; sys.path.insert(0,'.'); import view_lib, run_reuse; print('ok')"
```

### 9.2 Smoke（3 个任务）

```bash
python3 run_reuse.py --methods P3-R,P4-R --tasks 3
```

必须检查：

- P4-R 的 `view_prepare_start` 是否在首个 `exec_start` 之后；
- `view_hit` 是否为 true（后续任务）；
- 失败集合是否与参考一致；
- 是否出现 `view_polluted`。

### 9.3 Pilot（30 个任务）

```bash
python3 run_reuse.py --methods P0-R,P1-R,P2-R,P3-R,P4-R
```

### 9.4 分析

```bash
python3 analyze_reuse.py
/path/to/venv/bin/python figures_reuse.py
python3 report_reuse.py
python3 export_reuse.py
```

---

## 10. 必须导出的表与图

### Table 1：主结果

| 列 | 含义 |
|---|---|
| Method | P0-R…P5-R |
| View prep total (s) | 本 run 所有 view 准备时间之和（真实 install） |
| View attach total (s) | 所有任务 attach 时间之和 |
| Task wait total (s) | 任务等待后台 view 的时间 |
| TTFE (s) | run start → 首个 task exec_start |
| Batch makespan (s) | run start → 最后一个 task cleanup |
| Full workflow (s) | run start → 最后 view 准备/任务结束 |
| Throughput (tasks/h) | valid tasks / full workflow |
| Valid/Attempted | 任务正确性 |
| View hits/misses | 复用次数 / 新建 view 次数 |
| Persistent view storage | view cache 磁盘 |

### Table 2：View 准备与重叠

| 列 | 含义 |
|---|---|
| View preparations | 8 |
| Background active (s) | 后台 view 准备活跃时间 |
| Background work (s) | 所有后台 view 准备的 install 时间之和 |
| Overlap (s) | 后台活跃与前台 task exec 的交集 |
| Overlap ratio | overlap / background active |
| Evictions | LRU 淘汰次数 |
| View bytes | 持久 view 总量 |

### Table 3：Speedup

- P4-R vs P3-R：TTFE / makespan / full。
- P4-R vs P2-R：同上。
- P4-R vs P0-R：同上。
- P2-R vs P1-R：同上。
- 可选 P4-R vs P5-R。

### 图

1. `timeline.png`：P3-R 和 P4-R 的前 60–120 s，前台 view 准备 / task exec / 后台 view 准备。
2. `cumulative_tasks.png`：各方法累计完成任务数 vs 时间。
3. `view_prep_breakdown.png`：每个 profile 的 view 准备时间（install vs capture）。
4. 可选 `predicted_vs_actual` 不适用（本实验无 CostDB）。

### 交付文件

```text
final_report.md
README.md
pilot_summary.md
acceptance.json
run_config.json
hardware.json
code_versions.json
input/
  profile_manifest.jsonl
  task_manifest.jsonl
  task_order.json
  reference_results.jsonl
  lockfile_provenance.jsonl
raw/
  P0-R.json … P4-R.json
task_runs.jsonl
stage_events.jsonl
view_events.jsonl
view_manifests/        # 每个 view 的 manifest（可压缩归档）
wait_events.jsonl
cache_events.jsonl
storage_runs.csv
correctness.csv
failures.jsonl
analysis/
  main_results.csv
  view_summary.csv
  speedup.csv
  per_pm_results.csv
  overlap_summary.csv
figures/
logs/
code/
SHA256SUMS
```

---

## 11. 正确性与验收

### 11.1 正确性

- 每个任务必须 `valid == true`（失败集合与参考完全一致）。
- 每个 root 的 `node_modules` 必须存在（除非该 profile 用 PnP；本 8 个 profile 均为 node-modules linker）。
- 任务 patch 必须 apply 成功。
- 不允许 `view_polluted` 未处理；若发生，重建 view 并重跑该任务。
- 任务间不能看到前一个任务的私有文件：在每个任务 workspace 写一个 marker，cleanup 后检查下一个 workspace 不包含它。
- view 的 manifest hash 抽样校验。

### 11.2 验收 P-A1–P-A12（沿用旧规范并适配）

| ID | 要求 | 状态判定 |
|---|---|---|
| P-A1 输入真实性 | 8/64 profiles、30 tasks、真实 commit/patch/test | Pilot 可 PARTIAL |
| P-A2 依赖/任务正确性 | 30/30 valid；ws 修复；view manifest | 必须 PASS 才能进入性能结论 |
| P-A3 首任务优先 | P4-R TTFE < P3-R | Pilot PASS/FAIL 都要报 |
| P-A4 View 复用真实发生 | `view_hit` 计数、attach 证据 | 必须 PASS |
| P-A5 强对照 | P0-R/P1-R/P2-R/P3-R/P4-R 全部真实；P5-R 未跑则 PARTIAL | — |
| P-A6 资源公平 | 同一 worker/预算；view capacity 8；后台 2 | PARTIAL 若无 cgroup |
| P-A7 计时 | 单调时钟、TTFE/makespan/full/overlap | PASS |
| P-A8 机制/资源 | view bytes、install 次数、cache 命中 | PARTIAL 若网络/CPU 未测 |
| P-A9 重复/规模 | Full 500 tasks ×3 seeds 未跑则 NOT RUN | — |
| P-A10 加速表 | 各方法真实值 | PARTIAL if P5 缺 |
| P-A11 成本/边界 | 只测 view reuse，不测 RG/CostDB | 限定结论 |
| P-A12 复现 | 脚本+原始记录+SHA | PARTIAL if Full 未跑 |

**总体状态**：Pilot 完成但 Full 未跑 = `PARTIAL`；不得写成 paper-ready。

---

## 12. 如何解释结果

### 12.1 关键对比

```text
总安装次数 = 8（每个 profile 一次 view 准备）
任务阶段 = attach + patch + test + cleanup
```

因此：

- P0-R 和 P4-R 的**总工作量相同**（都是 8 次 install），差别只在“第 2–8 次 install 是在任务等待时做，还是提前/后台做”。
- 如果 P4-R 仍不优于 P0-R，说明：
  - 任务执行窗口太小，后台装不下；或
  - 后台与前台资源竞争；或
  - 任务等待后台 view；或
  - view attach 成本接近 install。
- 如果 P4-R 优于 P0-R 但不优于 P2-R，说明收益来自“通用流水线”，不是 CTDP。
- 如果 P4-R 优于 P2-R/P5-R，才能说 CTDP 的本地 CAS/去重有独立增量。
- 如果 P4-R 优于 P3-R，只能证明“流水线 + view 复用”比 eager 好，不能证明 CTDP 相对 native 好。

### 12.2 预期量级（不是结果，不要填入表格）

- 每次 view 准备约 3–45 s（audiobookshelf/emotion 最重）；
- attach 约 0.1–3 s；
- 8 次 view 准备合计约 120–150 s；
- 30 个任务测试合计约 60–70 s（当前短测试）；
- 因此 P4-R 最多能隐藏约 60–70 s；若任务更长，收益更大。
- P0-R 的 8 次 install 分散在任务开始处，可能造成任务阻塞；P4-R 把这些工作前移/后台化，但会竞争资源。

### 12.3 长任务补充

当前任务执行只有 1–5 s。为了验证 H4，必须另做一组 **long-task calibration**：

- 对 8 个 profile 运行完整测试套件（或固定的 30–120 s 真实测试命令）；
- 保持相同 view 复用、相同方法；
- 单独命名 `P0-RL…P4-RL`，不得与短任务主表混在一起；
- 报告 `task_exec_total` 与 overlap。

---

## 13. 常见坑（必须先检查）

1. **ws 的 `.npmrc` 有 `package-lock=false`**：所有方法对缺失源锁的 profile 必须复制 CTDP canonical lock，并在项目 `.npmrc` 追加 `package-lock=true`；否则 npm 只装顶层依赖（10 vs 267）。
2. **Node 版本必须按 profile 切换**：18/20/22；PM wrapper 必须指向正确的 Node。
3. **多 root**：audiobookshelf 有 `.` 和 `client` 两个 root，view 必须分别保存/attach。
4. **PM 版本**：pnpm 9.15.0、yarn classic 1.22.22、yarn berry 3.2.3/4.10.3、bun 1.3.7/1.2.18；不要用系统默认。
5. **CTDP registry**：main out 与 async out 是两个 registry；async profile 用 async out。
6. **CAS 预置**：当前 CTDP 准备是本地 registry 物化，不是公网下载；报告中必须声明。
7. **pnpm/berry4 partial**：CTDP warm-cache 对 pnpm 9.15.0 和 Yarn Berry 4.10.3 为 partial；如果 view 准备失败，记录真实错误，不要 fallback 成假成功。
8. **硬链接污染**：attach 用 `cp -al`；测试若写 node_modules，会污染 view；必须抽样校验或改 `cp -a`。
9. **view 容量**：Pilot capacity 8；如果磁盘不足，先清 `pip_reuse_work/cache`，不要删 view 后仍称完整。
10. **后台并发**：2 个 worker；不要为了提高重叠而偷偷加 worker，所有方法必须一致。
11. **任务顺序**：固定 `task_order.json`；不要按 profile 排序。
12. **测试命令**：只跑 F2P 涉及文件；不要换成全量测试后与旧结果混表。
13. **失败集合**：必须与 `precheck.json` 的 `fails_all` 完全一致；只看 exit code 不够。
14. **超时**：install/view prepare 1800 s，test 300 s；记录 timeout。
15. **磁盘**：view 约 4 GB；CTDP CAS/native cache 约 13 GB；预留空间。

---

## 14. 复现清单（新 session 照这个顺序做）

- [ ] 读本文第 1–2 节，能解释 CTDP 与旧实验。
- [ ] 检查 CTDP HEAD、8 个 profile、30 个任务、参考失败集合。
- [ ] 确认 8 个 profile 的源码、CTDP out、async out、PM 工具存在。
- [ ] 实现 `view_lib.py`（prepare/attach/verify/evict/manifest）。
- [ ] 实现 `run_reuse.py`（P0-R…P4-R，后台 2 worker，capacity 8）。
- [ ] 跑 smoke（P3-R/P4-R，3 tasks）：检查 view_hit、overlap、valid。
- [ ] 跑 Pilot（P0-R…P4-R，30 tasks）：30/30 valid，无污染。
- [ ] 导出 Table 1–3、timeline/cumulative 图、原始 JSONL。
- [ ] 报告明确：CTDP CAS 预置、P5-R 未跑、Full 未跑、任务执行是 targeted tests。
- [ ] 给出结论：P4-R 是否优于 P3-R/P2-R/P0-R；若不优于，说明是等待/竞争/窗口/attach 成本。
- [ ] 打包到 `experiment_result/20261127-CTDP-pipelined-reuse/`，生成 SHA256SUMS，提交并推送。

---

## 15. 最终报告必须回答的问题

1. 每个 view 是怎么准备的？包含哪些 root/overlay？view 复用命中多少次？
2. P4-R 是否真的在第一个任务执行期间准备后续 view？给出时间线与事件。
3. P4-R vs P3-R：TTFE、makespan、full 各减少多少？总安装次数是否都是 8？
4. P4-R vs P2-R/P0-R：是否仍有优势？如果没有，为什么（等待、竞争、attach、窗口）？
5. View 的存储/attach 成本是多少？是否出现污染或失效重建？
6. 任务结果是否全部正确？ws/多 root/PM 版本是否处理？
7. P-A1–P-A12 状态；P5-R 与 Full 的阻塞和剩余运行清单。

---

## 16. 一句话总结

**旧 P4 的问题是“预热只填 cache，任务还要再装一遍”；新实验把预热产物变成可直接 attach 的 prepared view，使每个 profile 只安装一次。所有方法都必须复用 view，这样 P4-R 与 P0-R 的总安装次数相同，才能真正回答“流水线重叠是否值钱”，而不是把重复安装的浪费算成 CTDP 的成本。**
