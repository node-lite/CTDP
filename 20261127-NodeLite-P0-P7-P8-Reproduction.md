# NodeLite 的 P0、P7、P8 复现与 P2 对照

给独立复现实验的 Agent。本文约定 **P0 = P0-R，P2 = P2-R**，二者均指 2026-11-27 空状态、复用已安装视图的版本。P7 和 P8 直接使用仓库里的原名。本文件包含全部公共准备步骤、三个分支的执行规则、P2 参照和可执行脚本，可单独使用。

## 1. 一眼看清四种方法

每个方法从各自的空包缓存和空视图开始。每批有 30 个固定任务、8 个 profile，同一环境在一轮内只准备一次。原生包管理器最终都必须生成 `node_modules` 和必要的构建产物。**P2-R 是比较基准。** 它保持前台 FIFO，用两个后台 worker 调用原生 PM 取包和安装，随后复用完整视图。

| 机制 | P2 主线 | P0 对照 | P7 对照 | P8 对照 |
|---|---|---|---|---|
| 何时开始准备 | 第一个同步，其余按首次出现顺序提前提交 | 任务首次用到该环境时同步准备 | 与 P2 相同，之前增加整批元数据阶段 | 与 P2 相同 |
| 包如何到达 PM | 原生 PM 按需访问 registry，复用其本轮缓存 | 同 P2 | 每个 profile 先独立预取包到共享 CAS，再经本地 registry 交给 PM | 原生 PM 发出请求，本地代理在同一次安装中按需上游取包并缓存 |
| 后台资源 | 最多 2 个环境作业 | 无后台环境作业 | 最多 2 个环境作业，各预取子进程 `--jobs 8` | 最多 2 个环境作业，代理单独提供 HTTP 服务 |
| 与 P2 的单独比较回答什么 | 基准 | 直接量出提前准备的收益 | 量出“全局元数据 + 分环境预取 + 本地物化”的整体增量 | 量出在原生安装路径中加入按需代理的整体增量 |
| 共用的工作 | FIFO、按 profile 复用 view、每任务独立源码、打补丁、目标测试 | 同 P2 | 同 P2 | 同 P2 |

旧版 `20261126…/v2/P0`、`P2` 每任务仍重新安装，本轮 `P0-R` 也复用安装结果。所有数值都按本表口径写。[P0/P2 分派](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/code/run_clean.py#L51-L72) · [P7 执行](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p7-per-profile/code/run_p7.py#L65-L110) · [P8 执行](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/code/run_p8.py#L14-L41)

## 2. 冻结样本并准备复现环境

用 Linux x86-64、Python ≥3.11（含 venv）、Git、curl、GNU coreutils、tar/xz。实跑时需要 GitHub、依赖注册表及 CTDP 元数据发现阶段所访问的上游。原机为 5090 主机，该测量的主要资源是 CPU、存储和网络。下载本文到单独工作目录，在同一个 Bash 会话从头执行。

### 2.1 下载固定提交并从原始 JSON 重放四种方法

```bash
set -euo pipefail
export NL_GUIDE="$PWD/NodeLite-P0-P7-P8-Reproduction.md"
export NL_KIT
NL_KIT=$(mktemp -d "$PWD/nodelite-kit.XXXXXXXX")
git clone --filter=blob:none --no-checkout https://github.com/node-lite/experiment_result.git "$NL_KIT/experiment_result"
git -C "$NL_KIT/experiment_result" sparse-checkout set 20261127-CTDP-p6-fresh-state \
  20261126-components-speedup-test/code \
  20261126-CTDP-ablation-speedup-test/v2/code \
  20261126-CTDP-p6-view-reuse/input \
  20261127-CTDP-p7-per-profile \
  20261127-CTDP-p8-one-pass
git -C "$NL_KIT/experiment_result" checkout --detach d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22
python3 - "$NL_GUIDE" "$NL_KIT" <<'PY'
from pathlib import Path
import sys
source = Path(sys.argv[1]).read_text()
for name in ("setup.py","run.py","audit.py"):
    tag = "<!-- nodelite-file: " + name + " -->\n\n" + chr(96)*3 + "python\n"
    if source.count(tag) != 1:
        raise SystemExit("找不到唯一的代码块: " + name)
    body = source.split(tag, 1)[1].split("\n"+chr(96)*3, 1)[0]
    compile(body, name, "exec")
    (Path(sys.argv[2])/name).write_text(body+"\n")
PY
for method in P2-R P0-R P7 P8; do
  python3 "$NL_KIT/audit.py" "$method"
done
```

上一步会对同一批次的 5 个输入文件及每种方法的 raw 文件逐份验 SHA-256，按 task ID 比较顺序、补丁、目标测试和预检。公开的 `selected_tasks.json` 是候选集合，不能直接遍历作为批次。所有组使用同一个 `task_order.json`，其 SHA-256 为 `10bbb0cacc7fedc4801bbb4e8031891fd48a0b4b4cee5e889d7e4864d1292529`。归档失败列表最多保存 20 项，验收器会标出被截断的那一行。新实跑保存完整列表。[原始输入](https://github.com/node-lite/experiment_result/tree/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/input) · [三组及 P2 的结果总表](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/analysis/p8_main_results.csv)

| 环境 | 提交前缀 | PM 与原始安装命令（从项目根运行） | 定向测试 | 任务数 |
|---|---|---|---|---:|
| dayjs | `c8a26460` | npm · `npm install` | Jest | 4 |
| axios | `ef36347f` | npm · `npm install` | Mocha | 4 |
| redux-saga | `a4ace10d` | Yarn Classic 1.22.22 · `yarn install --frozen-lockfile` | Jest | 4 |
| emotion | `b882bcba` | Yarn Berry 3.2.3 · `yarn install` | Jest | 4 |
| async | `23dbf76a` | npm · `npm install` | Mocha | 2 |
| pdfkit | `d0108157` | Yarn Berry 4.10.3 · `yarn install` | Jest | 4 |
| audiobookshelf | `626596b1` | npm · `npm ci`，再 `cd client && npm ci && npm run generate` | Mocha | 4 |
| ws | `726c3732` | npm · `npm install`，使用冻结的补充锁 | Mocha | 4 |

### 2.2 准备源码、工具链和 canonical lock

```bash
set -euo pipefail
# 可选：在 setup.py 运行前设置 NL_WS_LOCK / NL_HIST_ROOT，见正文。
python3 -m venv "$NL_KIT/py"
git clone --filter=blob:none --no-checkout https://github.com/node-lite/CTDP.git "$NL_KIT/CTDP"
git -C "$NL_KIT/CTDP" checkout --detach b94867172f9f68bc4083d8bbb57cb07499b31a3c
"$NL_KIT/py/bin/python" -m pip install --disable-pip-version-check "$NL_KIT/CTDP"
mkdir -p "$NL_KIT/node" "$NL_KIT/pm"
(
  cd "$NL_KIT/node"
  nodepkg=node-v18.20.8-linux-x64.tar.xz
  curl -fsSLO "https://nodejs.org/dist/v18.20.8/$nodepkg"
  curl -fsSLo node-shasums.txt https://nodejs.org/dist/v18.20.8/SHASUMS256.txt
  awk -v name="$nodepkg" '$2 == name' node-shasums.txt > check.txt
  test -s check.txt
  sha256sum -c check.txt
  tar -xf "$nodepkg"
)
nodebin="$NL_KIT/node/node-v18.20.8-linux-x64/bin"
for spec in 'yarn-classic yarn@1.22.22' 'yarn-berry-3 @yarnpkg/cli-dist@3.2.3' \
            'yarn-berry-4 @yarnpkg/cli-dist@4.10.3' 'resolver npm@10.9.8'; do
  read -r label package <<< "$spec"
  env PATH="$nodebin:$PATH" "$nodebin/npm" install --prefix "$NL_KIT/pm/$label" \
    --cache "$NL_KIT/setup-cache" --no-audit --no-fund --ignore-scripts "$package"
done
(
  cd "$NL_KIT"
  env PATH="$nodebin:$PATH" "$nodebin/node" --version
  env PATH="$nodebin:$PATH" "$nodebin/npm" --version
  env PATH="$nodebin:$PATH" "$NL_KIT/pm/resolver/node_modules/.bin/npm" --version
  for label in yarn-classic yarn-berry-3 yarn-berry-4; do
    env PATH="$nodebin:$PATH" "$NL_KIT/pm/$label/node_modules/.bin/yarn" --version
  done
  python3 --version
  uname -a
  git -C "$NL_KIT/experiment_result" rev-parse HEAD
) | tee "$NL_KIT/toolchain.txt"
python3 "$NL_KIT/setup.py"
```

只将冻结源码、工具链和锁元数据跨轮共享。每个方法必须使用独立 HOME、PM 缓存、工作目录、view，P7/P8 还各有空 CAS。包管理器安装工具在计时外准备。本批 Node 为 v18.20.8，Node 18 安装用 npm 10.8.2，旧 `ws` 锁追溯到 npm 10.9.8，Yarn 版本见上表。保留 `toolchain.txt` 和 `source-manifest.json`。

**`ws` 原项目没有锁文件。** P0/P2/P8 仅从相同外部元数据取这一个冻结锁并为该 root 启用 `package-lock=true`，不借用其中任何包。历史输入哈希是 `3cfce1d3360d443b2bb3078f7b3eda107b7749b98d2dba3271c1253b7d484e51`。在原机可用 `ctdp_only/ctdp-out/projects/websockets__ws.726c3732/resolved-lockfiles/root/package-lock.json`，也可提前设置 `NL_WS_LOCK` 指向同哈希副本。早期 `phase1` 存档的同名锁是 `1473dbc1…`。P7 在自己的计时窗口重新解析，要对四种方法做同输入比较，核对这轮生成的哈希与其他三组相同。若重建得到新锁，保留真实哈希并用 `NL_ALLOW_NEW_LOCK=1` 为其他方法建立同一新基线。[历史锁指纹](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-CTDP-p6-view-reuse/input/lockfile_provenance.jsonl#L1-L5) · [P7 的元数据阶段](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p7-per-profile/code/run_p7.py#L32-L63)

## 3. 依次实跑四个分支

```bash
# 输入和导入预检，随后用前三个不同环境实跑，再执行完整批次。
for method in P2-R P0-R P7 P8; do
  python3 "$NL_KIT/run.py" "$method" --stage-only --tasks 3
  python3 "$NL_KIT/run.py" "$method" --tasks 3
done
for method in P2-R P0-R P7 P8; do
  python3 "$NL_KIT/run.py" "$method"
done
```

每次独立建目录和进程。启动器打印 `CASE`，结束时打印 `RAW` 并自动验收。P7 的 smoke 缩短前台任务列表，但仍按 8 个固定 profile 做整批元数据准备，这与归档入口一致。原机运行入口分别是 `run_clean.py --methods P0-R`、`run_clean.py --methods P2-R`、`run_p7.py`、`run_p8.py`，均支持 `--tasks 3`。原入口按固定目录名清理旧结果，本文启动器把每一轮放入自己的目录。

### P0-R · 原生按需构建与复用

1. 从 FIFO 取下一个任务。在内存视图表按 profile 查找。已有视图直接挂接。
2. 未命中则在前台同步复制干净源码，用原生 npm/Yarn 执行所有 root 的安装命令。发布完整视图后才运行当前任务。整批应有 8 次同步准备。
3. 每次在新工作区挂接、打补丁、运行指定 Mocha/Jest 测试、清理。P0-R 的 `wait_s=0` 表示没有等待后台 future，同步安装时间已包含在批次墙钟时间中。

**与 P2 的差别只有准备时机。** 两者都保留视图、都能复用原生 PM 缓存、都执行同样的任务。P0-R 是估计 P2 后台策略收益的直接对照。[顺序执行分支](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/code/run_reuse.py#L79-L91)

### P7 · 按 profile 分段预取，再安装

1. 从真实空状态计时运行 `discover → resolve → normalize → aggregate`，处理 8 个 profile。保存每阶段返回码和耗时，将它们的总和加进完整成本。
2. 从全局清单选择 `referenced_by` 中含当前 profile 的条目。为每个 profile 生成自己的输出目录，所有目录通过符号链接指向同一份本轮 CAS。
3. 对该 profile 启动 `nodelite-deps prefetch --jobs 8`，等待子进程成功结束。之后才启动这个 profile 的本地 registry，让真实 npm/Yarn 安装并生成一个 view。保存 `prefetch_ms`、`view_ms`、条目数、返回码。不同 profile 可并行，同一 profile 的这两个步骤串行。
4. 第一个环境同步准备。之后最多两个后台环境作业，前台 FIFO 到某个环境尚未准备好时只等这个 future。保留 `base_stages.jsonl`、`ctdp-profiles/*/prefetch.json`、`view manifest` 与逐任务事件。

**与 P2 的差别是额外工作和等待边界。** P2 一次原生安装即可生成 view，P7 增加整批元数据准备，并在每个环境安装前等待其预取结束。历史 `emotion` 的 81.1 秒预取和 80.6 秒视图准备导致前台等待 152.1 秒。[P7 代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p7-per-profile/code/run_p7.py#L32-L99) · [原始时间线](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p7-per-profile/stage_events.jsonl#L8-L30)

**复现历史版本时保留其行为，诊断修复版单独命名。** 归档所用 CAS 代码的旧文件迁移可移动已有 SHA-512 包，使后续请求重新下载。Yarn Berry 的真实 registry 也要核对。新诊断跑可记录逐包下载/复用、registry 请求和安装进程公网流量，检查同内容从上游只取一次、旧地址保持可读、Berry 在 CAS 已具备所需包时能只经本地 registry 完成安装。归档 `rx_bytes` 是主机非 loopback 网卡区间差，并发区间可重复计数，且未覆盖之后的完整安装。[CAS 迁移代码](https://github.com/node-lite/CTDP/blob/b94867172f9f68bc4083d8bbb57cb07499b31a3c/src/nodelite_deps/cas.py#L370-L391) · [P7 计量边界](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p7-per-profile/code/run_p7.py#L65-L81)

### P8 · 在原生安装中通过按需代理取包

1. 启动监听本机 `127.0.0.1` 随机端口的 caching proxy。`P8` 没有全局依赖扫描、后台全量预取、`warm-cache` 或 `validate` 屏障。历史 `t0` 在 proxy 创建后设置，`full_s` 在其关闭前结束。
2. 复用 P2 的单前台、双后台和同一套 view 捕获。建某个 view 时，将适用的 `.npmrc`、`.yarnrc.yml`、package-lock 及 Yarn Classic 的显式 tarball URL 指向代理。历史实现仅在尚无 `npmRegistryServer` 时给根 `.yarnrc.yml` 加配置。用同一次原生安装直接得到 `node_modules`。
3. 显式 `/tarball?url=…` 请求先查 URL 缓存，未命中则读取上游，计算内容 SHA-512，写入 `proxy/cas/blobs/sha512` 及 URL 缓存，再向 PM 返回数据。已有 URL 直接从 URL 缓存读取。其他 GET 走上游转发分支，JSON 中的 tarball URL 会改写。文中区分 URL 命中和内容相同，共享同一份 CAS 内容不保证两个不同 URL 只发一次公网请求。
4. 按 `P8.json.proxy` 原字段记录 `tarballs / metadata / bytes / hits`，另保存 `cas_bytes`、视图大小，实跑可另量整个 proxy 和 PM 缓存。该实现没有为并发相同 URL 做完整的请求合并，包管理器走普通 tarball 路径时也可能进通用 GET 分支。`metadata` 是该分支成功请求计数，`bytes` 只覆盖专门 tarball 路径的下载，不能当作整机公网账单。

**与 P2 的核心差别是包经过哪一条路径。** 两者都让 PM 一次安装直接产出 view，也都后台提前构建。P2 直接使用原生 registry / PM 缓存。P8 插入本地代理、URL 改写和另存包内容。相对 P7，P8 去掉了“每个 profile 全部预取完才能开始安装”的边界。[代理代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/code/proxy_registry.py#L20-L104) · [P8 入口与统计](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/code/run_p8.py#L58-L89)

## 4. 结果、口径和验收

| 方法 | 全局准备 | 在线整批 | 完整成本 | 相对 P2 的完整时间差 | 在线首测 / 从冷启动到首测 | 前台等后台 |
|---|---:|---:|---:|---:|---:|---:|
| P2-R | 0.0 s | 246.9 s | 246.9 s | 基准 | 22.8 / 22.8 s | 92.2 s |
| P0-R | 0.0 s | 358.8 s | 358.8 s | +111.84 s | 20.4 / 20.4 s | 0.0 s |
| P7 | 25.2 s | 359.0 s | 384.2 s | +137.30 s | 45.3 / 70.5 s | 198.0 s |
| P8 | 0.0 s | 251.6 s | 251.6 s | +4.72 s | 30.1 / 30.1 s | 95.4 s |

完整成本 = 全局准备 + 在线阶段到 worker 收尾结束的时间，在线整批取最后一个任务完成时刻。`view_prepare_s` 是 8 个环境各自耗时的和。重算后台与测试的墙钟交叠，先分别将并发区间取并集，再求交集。归档 `bg_wall_s` 和 `overlap_s` 有按 worker 累加的重复覆盖。P2、P7、P8 此轮都出现 26 次立即就绪、3 次等待后台、1 次同步构建。P7、P8 归档直接把首任务之后标成 hit，新实验以事件为准。[原始主表](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/analysis/p8_main_results.csv) · [计时代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p8-one-pass/code/run_p8.py#L59-L86)

- **任务正确性。** 30 个 task ID 及顺序一致。每个 task 在独立源码中挂接、打补丁并运行指定测试，完整失败名称集合与冻结参考一致。102 个失败名的 axios 任务能检验日志有没有静默截断。归档 `valid` 表示匹配预期，不等于所有单测通过。
- **机制正确性。** 四组各有 8 次成功构建、30 次挂接与测试、9 个安装根。P0 全部同步。P2/P7/P8 各有 1 次同步、7 次后台。P7 另有 4 个成功的全局阶段和每个 profile 的两个分段。P8 应有代理请求、实际取包字节和 CAS 文件，并有 30 次完整任务记录。
- **P8 历史指纹。** `tarballs=5,195`、`metadata=3,829`、`hits=773`、`bytes=217,870,996`、`cas_bytes=204,370,653`。这次 P8 比 P7 快 1.53×，比 P2 多用约 1.9%。只有一次运行，不能把 4.72 秒解释成稳定收益或固定代理开销。
- **交付与重复。** 每次提交运行编号、机器和工具版本、输入哈希、`provenance.json`、`runner.log`、原始 JSON、`rg_cdb/install-logs/`、views manifest 和验收输出。比较时将方法放在同一主机，分轮换顺序，各轮独立冷启动，报告配对差和离散程度。某一组改了锁、挂接实现、可见队列、资源上限或修复了 CAS/代理，则把新配置与同口径 P2 重新配对。归档没有训练 RL 或测模型推理。

历史四组均使用硬链接挂接。若进入可写 rollout，改为写时复制、只读下层配私有写层或单独复制，验证改一个任务不会污染模板及后续任务。该变更会影响挂接成本，应四组同步使用并重新计时。

## 可执行附录

第 2.1 节会从本文件提取以下脚本。原机存在当前接口的 `pip_lib.py` 时优先使用并记录哈希，在其他机器上用公开 v2 脚本适配接口，传入 `canon_out`、从该元数据补无源锁、对 P8 代理只要求 `url/rewrite`。该适配不重写调度或修复 P7。启动器还固定子进程 PATH，记录安装返回码和失败 stderr，并保留完整测试列表。来自新机器的结果标为“公开脚本适配实跑”。[原始辅助代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-CTDP-ablation-speedup-test/v2/code/pip_lib.py#L38-L80)

<details>
<summary>setup.py · 冻结源码与锁文件</summary>

<!-- nodelite-file: setup.py -->

```python
import hashlib
import json
import os
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

kit = Path(os.environ["NL_KIT"]).resolve()
archive = kit / "experiment_result"
inputs = archive / "20261127-CTDP-p6-fresh-state/input"
profiles = [json.loads(line) for line in (inputs / "profile_manifest.jsonl").read_text().splitlines()]
assert len(profiles) == 8
sources = kit / "sources"
sources.mkdir(exist_ok=True)
host = Path(os.environ.get("NL_HIST_ROOT", "/mnt/Data/xingkun/node-lite"))
snapshots = {}
provenance = archive / "20261126-CTDP-p6-view-reuse/input/lockfile_provenance.jsonl"
locks = {(r["profile_id"],r["dependency_root"]):r for r in
         (json.loads(s) for s in provenance.read_text().splitlines())}
for p in profiles:
    safe = p["safe_profile_id"]
    dest = sources / safe
    original = host / "ctdp_only/sources" / safe
    if dest.exists():
        print(safe, "existing-kit-source")
    elif original.is_dir():
        shutil.copytree(original, dest, symlinks=True)
        print(safe, "historical-source")
    else:
        with tempfile.TemporaryDirectory(dir=kit) as work:
            subprocess.run(["git", "init", "-q", work], check=True)
            subprocess.run(["git", "-C", work, "fetch", "-q", "--depth=1",
                            p["git_url"], p["commit"]], check=True)
            subprocess.run(["git", "-C", work, "checkout", "-q", "--detach", "FETCH_HEAD"], check=True)
            head = subprocess.check_output(["git", "-C", work, "rev-parse", "HEAD"], text=True).strip()
            assert head == p["commit"]
            shutil.copytree(work, dest, symlinks=True, ignore=shutil.ignore_patterns(".git"))
        print(safe, "git", p["commit"])
    if any((dest / r["dependency_root"] / "node_modules").exists() for r in p["roots"]):
        raise SystemExit(f"源码夹带 node_modules，需要新的干净源码快照: {dest}")
    fingerprint = hashlib.sha256()
    for f in sorted(dest.rglob("*")):
        rel = f.relative_to(dest)
        if ".git" in rel.parts or not (f.is_file() or f.is_symlink()):
            continue
        fingerprint.update(os.fsencode(str(rel)) + b"\0")
        if f.is_symlink():
            fingerprint.update(b"L" + os.fsencode(os.readlink(f)))
        else:
            fingerprint.update(b"F" + hashlib.sha256(f.read_bytes()).digest())
    root_hashes = {}
    for root in p["roots"]:
        name = root["dependency_root"]
        for fn in root["lockfiles"]:
            value = hashlib.sha256((dest/name/fn).read_bytes()).hexdigest()
            root_hashes[f"{name}/{fn}"] = value
            historical = locks.get((p["profile_id"],name),{})
            if historical.get("source_lockfile")==fn and value!=historical["source_lockfile_sha256"]:
                raise SystemExit(f"源码锁不同于冻结输入: {safe} {name}/{fn}")
    if p["repo"]=="ws" and (dest/"package-lock.json").exists():
        raise SystemExit("ws 的干净源码不含 package-lock.json；请区分源码和补充锁。")
    snapshots[safe] = {"commit":p["commit"], "tree_digest":fingerprint.hexdigest(),"source_locks":root_hashes}
(kit/"source-manifest.json").write_text(json.dumps(snapshots, indent=2))
ws = next(p for p in profiles if p["repo"] == "ws")
safe = ws["safe_profile_id"]
relative = Path("resolved-lockfiles/root/package-lock.json")
canon = kit / "lock-fixture"
target = canon / "projects" / safe / relative
target.parent.mkdir(parents=True, exist_ok=True)
expected = "3cfce1d3360d443b2bb3078f7b3eda107b7749b98d2dba3271c1253b7d484e51"
given = os.environ.get("NL_WS_LOCK")
historic = host / "ctdp_only/ctdp-out/projects" / safe / relative
source = Path(given) if given else historic
if given and not source.is_file():
    raise SystemExit(f"指定的 NL_WS_LOCK 不存在: {source}")
if source.is_file():
    shutil.copyfile(source, target)
elif not target.exists():
    with tempfile.TemporaryDirectory(dir=kit) as td:
        tmp = Path(td)
        checkout = tmp / "source"
        shutil.copytree(sources / safe, checkout, symlinks=True)
        env = dict(os.environ, npm_config_cache=str(tmp / "cache"), npm_config_userconfig="/dev/null")
        npm = kit / "pm/resolver/node_modules/.bin/npm"
        env["PATH"] = str(kit / "node/node-v18.20.8-linux-x64/bin") + ":" + env["PATH"]
        subprocess.run([str(npm), "install", "--package-lock-only", "--package-lock=true",
                        "--ignore-scripts", "--no-audit", "--no-fund"], cwd=checkout, env=env, check=True)
        shutil.copyfile(checkout / "package-lock.json", target)
actual = hashlib.sha256(target.read_bytes()).hexdigest()
record = {"profile_id": ws["profile_id"], "dependency_root": ".", "source_lockfile": None,
          "resolved_lockfile": str(relative), "resolved_lockfile_sha256": actual}
(canon / "resolution.json").write_text(json.dumps({"profiles": [record]}))
(canon / "LOCK_STATUS.json").write_text(json.dumps({"expected": expected, "actual": actual,
                                                      "historical_match": actual == expected}, indent=2))
print("ws lock", actual, "historical_match", actual == expected)
if actual != expected:
    print("锁文件不同。可先跑 smoke，或为整批显式选择 portable 新基线。", file=sys.stderr)
```

</details>

<details>
<summary>run.py · 装配入口并实跑</summary>

<!-- nodelite-file: run.py -->

```python
import argparse
import hashlib
import json
import os
import shutil
import subprocess
import sys
import tempfile
from pathlib import Path

arg = argparse.ArgumentParser()
arg.add_argument("method", choices=("P0-R", "P2-R", "P7", "P8"))
arg.add_argument("--tasks", type=int, choices=range(1, 31), default=30)
arg.add_argument("--stage-only", action="store_true", help="仅验证入口和任务装载")
args = arg.parse_args()
kit = Path(os.environ["NL_KIT"]).resolve()
repo = kit / "experiment_result"
fresh = repo / "20261127-CTDP-p6-fresh-state"
p7 = repo / "20261127-CTDP-p7-per-profile"
p8 = repo / "20261127-CTDP-p8-one-pass"
inputs = fresh / "input"
tasks = json.loads((inputs / "task_order.json").read_text())[:args.tasks]
uses_ws = any("websockets__ws." in t["profile_id"] for t in tasks)
lock_status = json.loads((kit / "lock-fixture/LOCK_STATUS.json").read_text())
if args.method != "P7" and uses_ws and not lock_status["historical_match"]:
    if os.environ.get("NL_ALLOW_NEW_LOCK") != "1":
        raise SystemExit("请提供相同哈希的 ws 锁，或显式 NL_ALLOW_NEW_LOCK=1 运行新的对照组。")
cases = kit / "cases"
cases.mkdir(exist_ok=True)
case = Path(tempfile.mkdtemp(prefix=args.method + "-", dir=cases))
print("CASE", case, flush=True)
code = case / "rg_cdb/code"
state = case / "rg_cdb/state"
for directory in (code, state, case/"ctdp_only/tools", case/"pilot", case/"process-home", case/"tmp"):
    directory.mkdir(parents=True)
for target, origin in {
    case/"CTDP": kit/"CTDP",
    case/"ctdp_only/sources": kit/"sources",
    case/"ctdp_only/ctdp-out": kit/"lock-fixture",
    case/"ctdp_only/tools/pm": kit/"pm",
    case/"pilot/toolchain": kit/"node",
}.items():
    target.symlink_to(origin, target_is_directory=True)
shutil.copyfile(inputs/"profile_manifest.jsonl", case/"rg_cdb/profile_manifest.jsonl")
for name in ("selected_tasks.json", "precheck.json", "task_order.json"):
    shutil.copyfile(inputs/name, state/name)
profiles = [json.loads(l) for l in (inputs/"profile_manifest.jsonl").read_text().splitlines()]
(case/"ctdp_p6_prep8_ids.txt").write_text("".join(p["profile_id"]+"\n" for p in profiles))
scripts = {name: fresh/"code"/name for name in ("run_clean.py","run_reuse.py","view_lib.py")}
for name in ("rg_lib.py","task_runner.py"):
    scripts[name] = repo/"20261126-components-speedup-test/code"/name
published = repo/"20261126-CTDP-ablation-speedup-test/v2/code/pip_lib.py"
host = Path(os.environ.get("NL_HIST_ROOT", "/mnt/Data/xingkun/node-lite"))
original = host/"CTDP/experiments/ctdp_pipelined/pip_lib.py"
explicit = os.environ.get("NL_PIP_LIB")
pm_source = Path(explicit) if explicit else original
if explicit and not pm_source.is_file():
    raise SystemExit("NL_PIP_LIB 文件不存在")
use_host = pm_source.is_file() and "canon_out" in pm_source.read_text().split("def install(",1)[-1].split("):",1)[0]
if explicit and not use_host:
    raise SystemExit("NL_PIP_LIB 缺少 canon_out 接口")
scripts["pip_lib.py"] = pm_source if use_host else published
if args.method == "P7":
    scripts["run_p7.py"] = p7/"code/run_p7.py"
if args.method == "P8":
    for name in ("run_p8.py","proxy_registry.py"):
        scripts[name] = p8/"code"/name
info = {"method":args.method, "tasks":args.tasks, "ws_fixture":lock_status,
        "pm_adapter":"historical-helper" if use_host else "public-v2-adapted",
        "scripts":{}}
for name, origin in scripts.items():
    raw = origin.read_text()
    src = raw.replace("/mnt/Data/xingkun/node-lite", str(case))
    src = src.replace("/home/xingkun/.local/lib/python3.12/site-packages", str(case/"empty-site"))
    if name == "pip_lib.py" and not use_host:
        old = "def install(profile, ws, cache_root, registry, bin_dir):"
        assert src.count(old) == 1
        src = src.replace(old, old.replace("bin_dir):", "bin_dir, canon_out=None):"))
        old = '    canon_out = L.CDP / "ctdp-out"'
        assert src.count(old) == 1
        src = src.replace(old, '    canon_out = Path(canon_out) if canon_out else L.CDP / "ctdp-out"')
        start = src.index("    if registry:\n        for root", src.index("def install("))
        end = src.index("        registry.rewrite(ws)", start)
        src = src[:start] + "    if registry is not None:\n" + src[end:]
    if name == "rg_lib.py":
        src = src.replace("['sh','-lc',cmd]", "['sh','-c',cmd]")  # 保留注入的 Node/PM PATH
        old = "    return subprocess.run(['sh','-c',cmd],cwd=str(cwd),env=env,capture_output=True,text=True,timeout=timeout)"
        assert src.count(old)==1
        replacement = """    import time
    logdir=BASE/'install-logs'
    logdir.mkdir(exist_ok=True)
    t=time.monotonic_ns()
    try:
        p=subprocess.run(['sh','-c',cmd],cwd=str(cwd),env=env,capture_output=True,text=True,timeout=timeout)
    except subprocess.TimeoutExpired as error:
        (logdir/f'{t}.json').write_text(json.dumps({'cwd':str(cwd),'command':cmd,'timeout_s':timeout,'error':str(error)}))
        raise
    (logdir/f'{t}.json').write_text(json.dumps({'cwd':str(cwd),'command':cmd,'rc':p.returncode,'stderr':p.stderr[-16384:] if p.returncode else ''}))
    return p"""
        src = src.replace(old,replacement)
    if name in ("run_reuse.py","run_p7.py","run_p8.py"):
        src = src.replace("'failures':fails[:20]", "'failures':fails,'passed_tests':passes if ready else None")
    (code/name).write_text(src)
    info["scripts"][name] = {"source":str(origin), "original_sha256":hashlib.sha256(origin.read_bytes()).hexdigest(),
                             "run_sha256":hashlib.sha256((code/name).read_bytes()).hexdigest()}
(case/"provenance.json").write_text(json.dumps(info, indent=2))
which = {"P0-R":("run_clean.py",["--methods","P0-R"],"pip_reuse_clean"),
         "P2-R":("run_clean.py",["--methods","P2-R"],"pip_reuse_clean"),
         "P7":("run_p7.py",[],"pip_reuse_p7"),"P8":("run_p8.py",[],"pip_reuse_p8")}
script, opts, output = which[args.method]
env = dict(os.environ)
for k in ("YARN_NPM_REGISTRY_SERVER","NPM_CONFIG_REGISTRY","npm_config_registry","NODE_PATH","PYTHONPATH"):
    env.pop(k, None)
homedir = case/"process-home"
env.update({"HOME":str(homedir), "XDG_CACHE_HOME":str(homedir/"cache"), "XDG_DATA_HOME":str(homedir/"data"),
            "TMPDIR":str(case/"tmp"), "npm_config_cache":str(homedir/"npm"), "npm_config_userconfig":"/dev/null",
            "YARN_CACHE_FOLDER":str(homedir/"yarn"), "YARN_ENABLE_GLOBAL_CACHE":"false",
            "PATH":":".join(map(str,[kit/"py/bin",kit/"pm/resolver/node_modules/.bin",
                                      os.environ.get("NL_RESOLVER_NODE_BIN",kit/"node/node-v18.20.8-linux-x64/bin"),
                                      kit/"node/node-v18.20.8-linux-x64/bin",
                                      kit/"pm/yarn-classic/node_modules/.bin",os.environ["PATH"]]))})
with (case/"runner.log").open("w") as log:
    command = [str(kit/"py/bin/python"),str(code/script),*opts,"--tasks",str(args.tasks)]
    if args.stage_only:
        check = ("import importlib,inspect,view_lib,pip_lib; importlib.import_module(" + repr(script[:-3]) +
                 "); assert len(view_lib.tasks()) == 30; assert 'canon_out' in inspect.signature(pip_lib.install).parameters")
        command = [str(kit/"py/bin/python"),"-c",check]
    proc = subprocess.run(command,
                          cwd=code if args.stage_only else case, env=env, stdout=log, stderr=subprocess.STDOUT)
if proc.returncode:
    raise SystemExit(f"运行失败，查看 {case/'runner.log'}")
if args.stage_only:
    print("STAGED", args.method, case)
    sys.exit(0)
runroot = case/output/args.method
raw_output = runroot/"results"/(args.method+".json")
if not raw_output.is_file():
    raise SystemExit(f"缺少运行结果 {raw_output}")
if args.method == "P7":
    resolution = json.loads((runroot/"ctdp-base/resolution.json").read_text())
    ws = next(r for r in resolution["profiles"] if "websockets__ws." in r["profile_id"])
    wsfile = runroot/"ctdp-base/projects"/ws["profile_id"].split("/")[-1]/ws["resolved_lockfile"]
    info["p7_resolved_ws_sha256"] = hashlib.sha256(wsfile.read_bytes()).hexdigest()
    if info["p7_resolved_ws_sha256"] != lock_status["actual"]:
        print("INPUT_DRIFT: P7 现场生成的 ws 锁不同于本组其他方法，不能作同依赖图比较。")
    (case/"provenance.json").write_text(json.dumps(info, indent=2))
digest = info.get("p7_resolved_ws_sha256", lock_status["actual"])
if uses_ws and digest != lock_status["expected"]:
    print("历史 ws 锁不匹配，本轮仅作机制复现或新基线。")
print("RAW", raw_output, flush=True)
subprocess.run([sys.executable,str(kit/"audit.py"),args.method,str(raw_output),"--tasks",str(args.tasks)],check=True)
```

</details>

<details>
<summary>audit.py · 重放与逐任务验收</summary>

<!-- nodelite-file: audit.py -->

```python
import argparse
import hashlib
import json
import os
from pathlib import Path

def lines(p):
    return [json.loads(s) for s in p.read_text().splitlines() if s.strip()]

def sha(p):
    return hashlib.sha256(p.read_bytes()).hexdigest()

def require(condition, description):
    if not condition:
        raise SystemExit("FAIL: " + description)

ap = argparse.ArgumentParser()
ap.add_argument("method",choices=("P0-R","P2-R","P7","P8"))
ap.add_argument("raw",nargs="?",type=Path)
ap.add_argument("--tasks",type=int,default=30)
a = ap.parse_args()
repo = Path(os.environ["NL_KIT"])/"experiment_result"
dirs = {"P0-R":"20261127-CTDP-p6-fresh-state","P2-R":"20261127-CTDP-p6-fresh-state",
        "P7":"20261127-CTDP-p7-per-profile","P8":"20261127-CTDP-p8-one-pass"}
folder = repo/dirs[a.method]
sums = dict((name, digest) for digest,name in
            (line.split("  ",1) for line in (folder/"SHA256SUMS").read_text().splitlines() if line))
for f in ("input/task_order.json","input/selected_tasks.json","input/precheck.json",
          "input/profile_manifest.jsonl","input/task_manifest.jsonl","raw/"+a.method+".json"):
    require(sha(folder/f)==sums[f], "归档文件 SHA256 "+f)
inputs = folder/"input"
order = json.loads((inputs/"task_order.json").read_text())
manifest = lines(inputs/"task_manifest.jsonl")
selected = json.loads((inputs/"selected_tasks.json").read_text())
pre = json.loads((inputs/"precheck.json").read_text())
profiles = {p["profile_id"]:p for p in lines(inputs/"profile_manifest.jsonl")}
require(len(order)==len(manifest)==30 and len(profiles)==8,"冻结样本")
require(sha(inputs/"task_order.json")=="10bbb0cacc7fedc4801bbb4e8031891fd48a0b4b4cee5e889d7e4864d1292529","FIFO 次序")
path = a.raw or folder/"raw"/(a.method+".json")
run = json.loads(path.read_text())
records = run["records"]
n = a.tasks
require(run["run_id"]==a.method and len(records)==n and run["attempted"]==run["valid"]==n,"方法/任务数/valid")
partial = 0
for i,(row,task,ref) in enumerate(zip(records,order,manifest)):
    pid = ref["profile_id"]
    require(row["index"]==i and row["task_id"]==task["instance_id"]==ref["task_id"],"任务 ID 与顺序")
    require(row["profile_id"]==task["profile_id"]==pid and profiles[pid]["commit"]==ref["repo_commit"],"profile/commit")
    k,entry = next((j,t) for j,t in enumerate(selected[pid]) if t["instance_id"]==row["task_id"])
    expected = set(ref["reference_failures"])
    require(task["files"]==ref["test_files"] and pre[f"{pid}|{k}"]["expected_ok"] and ref["reference_ok"],"测试文件/预检")
    require(hashlib.sha256(entry["patch"].encode()).hexdigest()==ref["patch_sha256"],"补丁哈希")
    require(expected==set(pre[f"{pid}|{k}"]["fails_all"]), "冻结失败集合")
    require(row["ready"] and row["valid"] and row["attach_ms"]>0 and row["test_ms"]>0,"挂接、补丁或测试未执行")
    got = set(row["failures"])
    if a.raw is None and len(expected)>20:
        require(len(row["failures"])==20 and got<=expected, "归档失败列表前 20 项")
        partial+=1
    else:
        require(got==expected, "实际失败名称不匹配 "+row["task_id"])
    if a.raw is not None:
        require(isinstance(row.get("passed_tests"),int) and row["passed_tests"]==pre[f"{pid}|{k}"]["passes"],
                "通过用例数与预检不一致 "+row["task_id"])
events=run["events"]
ended=[e for e in events if e["event"].endswith("prepare_end")]
used={profiles[t["profile_id"]]["safe_profile_id"] for t in order[:n]}
require(len(ended)==len(used) and {e["profile"] for e in ended}==used and all(e["ok"] for e in ended),"每环境只成功准备一次")
require(sum(bool(e["bg"]) for e in ended)==(0 if a.method=="P0-R" else len(used)-1),"后台准备策略")
for label in ("exec_start","exec_end"):
    require([e["idx"] for e in events if e["event"]==label]==list(range(n)),"测试事件顺序 "+label)
if a.raw is not None:
    viewroot=path.parent.parent/"views"
    for e in ended:
        view=viewroot/e["key"]; m=json.loads((view/"manifest.json").read_text())
        required={r["dependency_root"] for r in profiles[m["profile_id"]]["roots"]}
        require({r["root"] for r in m["roots"]}==required, "依赖根清单")
        for r in m["roots"]:
            root="root" if r["root"]=="." else r["root"].replace("/","__")
            require(r["node_modules_bytes"]>0 and (view/"roots"/root/"node_modules").is_dir(),"缺失依赖根 "+root)
wait=sum(e["wait_ms"] for e in events if e["event"]=="wait_end")/1000
require(abs(run["full_cost_s"]-run.get("prep_s",0)-run["full_s"])<0.001, "full 计时口径")
if a.method=="P7":
    require([x["stage"] for x in run["base_stages"]]==["discover","resolve","normalize","aggregate"]
            and all(x["rc"]==0 for x in run["base_stages"]),"P7 全局阶段")
    require(all(e["prefetch_ms"]>0 and e["view_ms"]>0 for e in ended),"P7 两个阶段")
if a.method=="P8":
    require(run["prep_s"]==0 and run["proxy"]["tarballs"]>0 and run["cas_bytes"]>0,"P8 代理和冷 CAS")
print(f"{a.method} | {n} tasks | {len(used)} views | full {run['full_cost_s']:.3f}s | "
      f"online TTFE {run['ttfe_s']:.3f}s | cold TTFE {run.get('prep_s',0)+run['ttfe_s']:.3f}s | "
      f"foreground future wait {wait:.3f}s | archive-truncated rows {partial}")
```

</details>
