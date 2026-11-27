# NodeLite 的 P2 主线与复现手册

给接手 JS/TS 实验的 Agent。本文件中的 **P2 指归档方法 `P2-R`**。交付一个可重跑的实现和一组新的原始结果。在后续 NodeLite 系统中，优先使用原生包管理器构建可复用环境，并在前台执行任务期间准备队列里的后续环境。`20261126` 旧版 `P2` 只预热包缓存，任务还要重新安装，方法名与结果要分开记录。

**参考点。** 2026-11-27 冷启动 pilot，8 个环境、30 个有固定顺序的 SWE-smith 任务。P2-R 完整用时 **246.920 秒**，按需构建并同样复用环境的 P0-R 为 **358.758 秒**。提前准备使本批次时间减少 **111.84 秒、31.17%，即 1.45×**。这项比较只改变准备时机。用于论文的判断还需要独立重复、隔离正确性和更大工作量。[原始 P2-R](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/raw/P2-R.json) · [原始 P0-R](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/raw/P0-R.json)

## 1. P2 的运行规则

| 项目 | 实际执行方式 |
|---|---|
| 输入 | 整个 FIFO 列表在批次开始时已知。profile 用仓库、提交、Node、包管理器和安装根描述环境。task 是一个具体补丁和一组目标测试。同一 profile 可以对应多个 task。 |
| 资源 | 1 个前台任务执行者、最多 2 个后台环境准备 worker。8 个不同 profile 能同时保留，pilot 没有驱逐。 |
| 首任务 | 在前台同步准备第一个 profile。它就绪后，按后续 profile 首次出现的顺序提交后台作业，再挂接第一个任务并开始测试。 |
| 后台 | 一个 profile 只在途一次。调用该项目的 npm/Yarn 原始安装命令，拿到 `node_modules` 和安装或构建生成的文件后发布视图。允许本轮共享原生包缓存，从空缓存开始。 |
| 前台 | 严格保持任务顺序。取到现成视图立即挂接，视图在构建就等对应 future。每个任务从干净源码建工作区，挂接、打补丁、跑指定测试、清理。 |
| 归属 | npm/Yarn 负责取包、安装和自带缓存。NodeLite 负责环境识别、提前构建、视图捕获和任务间复用。P2-R 不需要自建 tarball CAS、registry proxy、CostDB 或 Resource Graph 的任务排序。 |

以 `dayjs → axios → redux-saga → emotion` 为例，先准备 dayjs，再让两个后台 worker 开始准备 axios 和 redux-saga。dayjs 的测试可以立刻运行。如果轮到 axios 时它尚未就绪，前台会等待，也不能跳过它先运行别的任务。后台排序的是准备作业，前台任务保持 FIFO。[调度代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/code/run_reuse.py#L27-L88) · [视图代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/code/view_lib.py#L33-L91)

## 2. 固定工作量

8 个 profile 都使用 Node 18。运行器指向 v18.20.8。旧机器该 Node 自带 npm 10.8.2，历史 `ws` 锁元数据记录的解析器版本是 npm 10.9.8。保存两个版本。表中列短提交便于核对，真正 checkout 取 `profile_manifest.jsonl` 的完整 SHA。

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

`selected_tasks.json` 提供候选补丁，包含多于 30 条候选。`task_order.json` 决定最终 30 条及其顺序，`task_manifest.jsonl` 固定补丁 SHA-256、测试文件与期望失败用例。按 task ID 关联，`precheck.json` 使用 `profile_id|候选索引`。不要重新抽样或打乱顺序。种子记录为 `20261126`，仅修改种子参数不会改变归档顺序。[冻结输入](https://github.com/node-lite/experiment_result/tree/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/input) · [工具版本记录](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-CTDP-ablation-speedup-test/v1-notpipelined/hardware.json)

## 3. 从 Markdown 开始运行

在 Linux x86-64 的一个工作目录放好本文件。同一 Bash 会话依次执行下列命令。`NL_KIT` 指向本次新建的工作区，各轮实跑还会获得独立子目录。需要 Python ≥3.11（含 venv）、Git、curl、GNU coreutils、tar/xz，以及访问 GitHub、Node 和包注册表的网络。原实验在 5090 主机上运行，这条流水线主要使用 CPU、磁盘和网络。

### 3.1 固定代码版本，先复算仓库归档的原始记录

```bash
set -euo pipefail
export NL_GUIDE="$PWD/NodeLite-P2-Mainline-Reproduction.md"
export NL_KIT
NL_KIT=$(mktemp -d "$PWD/nodelite-kit.XXXXXXXX")
git clone --filter=blob:none --no-checkout https://github.com/node-lite/experiment_result.git "$NL_KIT/experiment_result"
git -C "$NL_KIT/experiment_result" sparse-checkout set 20261127-CTDP-p6-fresh-state \
  20261126-components-speedup-test/code \
  20261126-CTDP-ablation-speedup-test/v2/code \
  20261126-CTDP-p6-view-reuse/input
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
python3 "$NL_KIT/audit.py" P2-R
```

`audit.py` 对冻结输入和归档 raw 做 SHA-256 检查，逐项核对补丁、顺序、预检与阶段事件。到这里得到的是**历史数据重放**，还没有进行新安装。预期输出 `30 tasks | 8 views | full 246.920s`。归档有一行只保存了 102 个期望失败名中的 20 个，程序会明确标记该行，新实跑会保留完整列表。

### 3.2 准备工具链、干净源码和锁文件

```bash
set -euo pipefail
# 可选：在 setup.py 运行前设置 NL_WS_LOCK / NL_HIST_ROOT，见正文。
python3 -m venv "$NL_KIT/py"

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

原 5090 已有 `/mnt/Data/xingkun/node-lite` 时，附录优先复用该处的干净源码和 `ctdp_only/ctdp-out` 中的 `ws` 锁文件，其余情况按 manifest 的完整提交从上游取源码。允许作为输入的只有源码、工具链和锁元数据，依赖包、预装 `node_modules`、已构建视图须从空开始。请保留 `source-manifest.json` 与 `toolchain.txt`。

**`ws` 是精确复现的关键。** 源仓库没有 package-lock。旧 5090 的锁应为 `3cfce1d3360d443b2bb3078f7b3eda107b7749b98d2dba3271c1253b7d484e51`。已有副本可在运行 `setup.py` 前设置 `export NL_WS_LOCK=/实际路径/package-lock.json`。公开仓库 `phase1` 的同名锁为 `1473dbc1…`，对应较早的 npm 9.2.0。附录找不到旧锁时会重新解析并记录哈希。不同哈希仍可跑前三任务 smoke，也可用 `NL_ALLOW_NEW_LOCK=1` 单独建立新基线，与其他方法比较时必须使用同一个实际锁。[锁文件来源表](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-CTDP-p6-view-reuse/input/lockfile_provenance.jsonl#L1-L5) · [早期 ws 元数据](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/phase1/ctdp/projects/websockets__ws.726c3732/resolution.json)

### 3.3 真正做安装和测试

```bash
python3 "$NL_KIT/run.py" P2-R --stage-only --tasks 3
python3 "$NL_KIT/run.py" P2-R --tasks 3
python3 "$NL_KIT/run.py" P2-R
```

第一条验证归档入口、安装辅助函数和任务装载。第二条实跑 dayjs、axios、redux-saga，要求 3 个环境各成功准备一次、3 个任务各运行一次。第三条实跑 30 个任务，完成后自动验收。每次命令都会打印 `CASE`，实跑还会打印 `RAW`。中断后重新运行会创建新目录，失败日志保留在原目录。

已有原机运行树时，原始入口是 `python3 run_clean.py --methods P2-R --tasks 30`。原入口会重建固定名称的结果目录，本文的启动器在每轮私有目录中调用它。11 月 27 日的归档入口接受 `canon_out`，公开旧版 `pip_lib.py` 却缺这个参数。附录优先使用原机相符版本，新机器只补齐锁文件传递及 registry 接口，另记录所用文件哈希、固定子进程 PATH、记录安装返回码和失败 stderr、保留未截断的测试结果。迁移运行应标为“公开脚本适配实跑”。[历史入口](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261127-CTDP-p6-fresh-state/code/run_clean.py#L51-L77) · [公开安装辅助代码](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-CTDP-ablation-speedup-test/v2/code/pip_lib.py#L38-L80)

## 4. 复现时每一步需要产出什么

1. **建立视图。** 复制干净源码，记录构建前文件哈希，执行所有 root 的安装命令。保存每个 root 的 `node_modules`，把安装前后新增或改变的普通文件作为 overlay 保存，并写 `manifest.json`。工具版本、commit、每个 root 的 lock 哈希、安装命令、返回码均进入本轮证据。比如 audiobookshelf 必须同时存在 `roots/root/node_modules` 和 `roots/client/node_modules`，并执行 client 的 `npm run generate`。
2. **发布后再挂接。** 正常路径只发布成功、完整的视图。历史视图名是 profile、commit、Node、PM 与版本拼接后取 SHA-256 的前 16 个十六进制字符，pilot 的内存查找按 profile ID。历史 attach 对依赖目录用 `cp -al`，overlay 普通文件复制到相对路径。要复现表中数值，记下此挂接方式。
3. **补丁与验证。** `git apply --whitespace=nowarn` 后运行 `task_order.json` 指定的测试文件。Mocha 使用 JSON reporter，Jest 使用 `--runInBand --json --outputFile`，子进程超时 300 秒。故意破坏代码的任务预期出现失败，验收以失败用例名集合与冻结参考一致为准，同时核对通过用例数。[实际测试命令](https://github.com/node-lite/experiment_result/blob/d717e5ed1e121b0e7ff84fa6e195a999a5e2fc22/20261126-components-speedup-test/code/task_runner.py#L132-L153)
4. **清理与记录。** 删除当前任务工作区，保留批次内视图及原生包缓存供后续任务使用。归档计时在创建运行目录、选好输入后开始，记录第一项测试真正开始、每项结束、前台等待和所有 worker 结束。不要把并行 worker 的秒数相加当作整批时间。

## 5. 验收与论文口径

| 项目 | 历史参考或新运行的判据 |
|---|---|
| 功能硬指标 | 按冻结顺序执行 30 个 task，8 个 profile 恰好各成功准备一次（1 个同步、7 个后台），30 次挂接、30 次目标测试。所有依赖根实际存在，新运行的完整失败集合与预检匹配。 |
| 时间 | 完整成本 246.920 秒，首个测试 22.783 秒，前台等后台 92.151 秒，测试累计 69.637 秒。8 个环境准备时长之和 264.086 秒，其中并发部分重复覆盖同一墙钟区间。 |
| 命中 | 归档写 `29/30 hits`，包含等 future 的任务。事件显示当次为 26 个立即就绪、3 个等后台、1 个同步构建。复测报告分别计数，调度波动允许计数变化。 |
| 空间 | 归档 `storage_bytes=3,009,293,598` 只统计视图。另报原生包缓存与整批磁盘峰值，比较方法时采用相同口径。 |
| 打包交付 | 交付 `provenance.json`、`runner.log`、`rg_cdb/install-logs/`、`results/P2-R.json`、8 个视图 manifest、工具链、输入哈希、输出验收行。失败时一并提交 task ID、root、安装命令与 stderr。 |
| 论文实验 | 对 P0-R / P2-R 在同一机器用独立冷目录交替重复，建议至少 3 对，保留逐轮值、配对差和中位数。历史秒数作定位指纹，换网络或机器不要求逐秒相等。测复用本身时另加同调度、每个 task 都重装的对照。 |

**接入可写 rollout 的主线要求。** 历史硬链接可能把一个任务原地修改的依赖传给下一个。新系统用支持写时复制的 reflink、只读下层配私有写层，或独立复制。对视图身份加入各 root 的实际锁哈希、Node/PM 精确版本、平台/ABI 和影响安装构建的输入。验收用两个连续任务验证改动隔离，再变更子项目锁或构建输入验证失效和重建。失败或依赖根缺失时停止该任务。把这个版本的结果单列，重新测 attach 和整批成本后再用于系统主表。

## 可执行附录

本文件可单独交给 Agent。第 3.1 节会从以下三个代码块原样提取脚本。准备过程不改结果仓库，所有新运行都写入 `NL_KIT/cases`。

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
inputs = fresh / "input"
tasks = json.loads((inputs / "task_order.json").read_text())[:args.tasks]
uses_ws = any("websockets__ws." in t["profile_id"] for t in tasks)
lock_status = json.loads((kit / "lock-fixture/LOCK_STATUS.json").read_text())
if uses_ws and not lock_status["historical_match"]:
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
         "P2-R":("run_clean.py",["--methods","P2-R"],"pip_reuse_clean")}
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
digest = lock_status["actual"]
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
ap.add_argument("method",choices=("P2-R","P0-R"))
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
print(f"{a.method} | {n} tasks | {len(used)} views | full {run['full_cost_s']:.3f}s | "
      f"online TTFE {run['ttfe_s']:.3f}s | cold TTFE {run.get('prep_s',0)+run['ttfe_s']:.3f}s | "
      f"foreground future wait {wait:.3f}s | archive-truncated rows {partial}")
```

</details>
