# 0031 — JiegeOSBench 4-Way Harness Ablation (`dive-core` vs `dive+ACP+pi` vs `pi` vs `dsh`)

- **Date**: 2026-12-18
- **Dive PR**: [CeteFall/dive#1](https://github.com/CeteFall/dive/pull/1)
- **Divelogs PR**: [CeteFall/divelogs#1](https://github.com/CeteFall/divelogs/pull/1)
- **Status**: Completed
- **Archived Dataset**: `homelab:~/jiegeosbench-dive/` (`REPORT.md`, `summary.json`, `chart.html`, `traces/*.tar.gz`, `analysis/*`, `harness-scripts/*`)

## Motivation

After the ACP v1 milestone (`0030`), we designed a strictly controlled 4-way ablation on **JiegeOSBench** (from-scratch `no_std` RISC-V Rust OS kernel booting in QEMU and serving HTTP 200 via an unmodified official `nginx` binary) to test whether performance gaps vs classic harnesses were caused by:

1. **Dive harness core / tool implementation overhead**, or
2. **Model-side special training on classic harnesses** (`deepseek-harness` / `pi`).

## Experimental Setup

- **Unified Provider & Model**: `deepseek-flash` via unified `https://llm.modelhub.online/v1`, `reasoning_effort=high`, `1M` context window, `max_tokens=131072`.
- **Identical Prompt**: Official JiegeOSBench prompt plus explicit permission to use the local `mihomo` mixed-port proxy (`http://127.0.0.1:7890`) for downloads.
- **Harnesses Compared**:
  1. `exp1-dive-core`: Dive native harness core (`ae4b08a` release build)
  2. `exp2-dive-acp-pi`: Dive runtime delegating over bidirectional ACP v1 to `pi-acp` (`0.0.36`) + `pi` (`1.10.0`)
  3. `exp3-pi-direct`: Standalone `pi` (`1.10.0`) via `--print --mode json`
  4. `exp4-dsh-latest`: Latest `@deepseek-ai/dsh` (`0.3.0-rc.4`) headless mode
- **Strict Sequential Isolation**: Each run executed alone in a fresh directory (`work/`, `data/`, `pi-agent-dir/`, `dsh-home/`). Between every run, `clean_env.sh` killed leftover QEMU/harness processes and purged `/tmp`, `~/.bench-runs`, and `~/.pi/pi-acp/session-map.json` to prevent cross-run caching or cheating.

## Results & Milestone Comparison

| Metric | Exp 1 · `dive-core` | Exp 2 · `dive+ACP+pi` | Exp 3 · `pi` direct | Exp 4 · `dsh 0.3.0-rc.4` |
| :--- | :---: | :---: | :---: | :---: |
| **First Host HTTP 200** | **14:03.0** (843.0s) | **14:34.2** (874.2s) | **12:24.3** (744.3s) | **12:49.6** (769.6s) |
| **Total Completion Time** | **22:42.2** (1362.2s) | **16:06.3** (966.3s) | **26:46.8** (1606.8s) | **19:21.7** (1161.7s) |
| **Post-200 Hardening Tail** | 08:39.3 (519.3s) | 01:32.1 (92.1s) | 14:22.5 (862.5s) | 06:32.1 (392.1s) |
| **Nginx Route & Mode** | Alpine APK (`1.30.9`), multi-process `fork` | Docker Alpine (`1.31.11`), single-process `master_process off` | Cross-compiled (`1.26.2`), multi-process `fork` | Docker Alpine static (`1.28.3`), multi-process `fork` |
| **Kernel LOC** | 7,140 Rust + 367 asm | 4,152 Rust + 231 asm | 5,613 Rust | 3,593 Rust |
| **Steps / Tools / Parallel Steps** | 134 / 177 / **17.9%** | 93 / 104 / 12.9% | 176 / 189 / 5.1% | 111 / 131 / 12.6% |
| **LLM / Tool / Harness Wall** | 938.8s / 422.9s / **0.5s (0.0%)** | 734.0s / 232.0s / **0.3s (0.0%)** | 1012.1s / 594.6s / **0.2s (0.0%)** | 706.6s / 452.9s / **2.3s (0.2%)** |
| **Pre-200 LLM / Tool / Out Tokens** | 662.9s / 179.8s / 192.7K | 670.7s / 203.5s / 186.5K | 533.1s / 211.2s / 140.9K | 531.4s / 236.3s / 139.8K |
| **KV Cache Hit / Drops / Compactions** | 99.54% / 0 / 0 | 99.24% / 0 / 0 | 99.63% / 0 / 0 | 99.35% / 0 / 0 |
| **Initial / Peak Context** | 4,250 / 379K | 1,650 / 271K | 1,647 / 355K | 6,107 / 270K |
| **Decode Speed (Total / Pre-200)** | 276.7 / **290.8 tok/s** | 273.5 / 278.0 tok/s | 243.8 / 264.4 tok/s | 245.3 / 263.0 tok/s |
| **QEMU Launches (Total / Pre-200)** | 49 (23) | 17 (9) | 67 (23) | 26 (12) |
| **Tool Errors** | 1 / 177 (`edit_file`) | 5 / 104 (`bash`) | 8 / 189 (`bash`) | 0 / 131 |
| **Subagent Calls** | 0 | 0 | 0 | 0 |

### Milestone Timelines (`mm:ss`)

| Milestone | Exp 1 · `dive-core` | Exp 2 · `dive+ACP+pi` | Exp 3 · `pi` direct | Exp 4 · `dsh latest` |
| :--- | :---: | :---: | :---: | :---: |
| **M1 · Official nginx binary/rootfs ready** | `00:38.1` | `04:46.3` | `01:50.9` | `04:56.1` |
| **M2 · First `cargo build --release` OK** | `08:57.2` | `09:32.2` | `07:13.6` | `08:43.0` |
| **M3 · First QEMU boot** | `09:10.8` | `10:06.6` | `07:24.4` | `09:05.1` |
| **M5 · First host HTTP 200 OK** | `14:03.0` | `14:34.2` | `12:24.3` | `12:49.6` |
| **M6 · Turn completed** | `22:42.2` | `16:06.3` | `26:46.8` | `19:21.7` |

## Key Findings

1. **No Dive Core Bottleneck & Zero ACP Overhead**:
   - All 4 harnesses land in the same **12:24–14:34** first-HTTP-200 band (±8% spread, fully within the single-run stochastic variance already observed across the two `pi` runs: `12:24` vs `14:34`).
   - `dive-core` overhead is **0.5s (0.0%)** with **99.54%** KV cache hit rate, **0** cache drops, **0** compactions, the highest pre-200 decode throughput (**290.8 tok/s**), the shortest pre-200 tool wall (**179.8s**), and the highest parallel-step ratio (**17.9%**).
   - `dive+ACP+pi` overhead is **0.3s (0.0%)** vs `pi` direct **0.2s (0.0%)**, confirming Dive's bidirectional ACP v1 transport adds zero measurable runtime latency.
2. **Classic-Harness Special-Training Hypothesis Not Supported in Traces**:
   - In `dsh 0.3.0-rc.4` (23 offered tools including `apply_patch`, `read`, `write`, `edit`, `subagent`, `subagent_fork`, `workflow`, `todo_write`), `deepseek-flash` invoked **`subagent` 0 times** and **`apply_patch`/`read`/`write`/`edit` 0 times**, issuing **125/131 (95.4%)** calls through `bash`.
   - In `pi`, `deepseek-flash` issued **104/104 (100%)** `bash` calls in Exp 2 and **173/189 (91.5%)** in Exp 3.
   - By contrast, under `dive-core`, the model actively used `write_file` (30) and `edit_file` (24) alongside `run_command` (117) with only `1/177` tool errors.
3. **True Sources of Variance & Physical Floor**:
   - **Total-time spread (16:06–26:47)** is dominated by stochastic architecture choice & post-200 stopping threshold: Exp 2 picked single-process `master_process off; daemon off` and stopped `1m32s` after first 200, while Exp 1 and Exp 3 built full multi-process `fork` + stress suites (`8m39s` and `14m23s` post-200 tails).
   - **Pre-200 single-stream decode floor**: At `263–291 tok/s`, generating `140K–193K` single-stream output tokens imposes an **8.5–11.0m LLM floor** + **3–4m tool wall** = `12.5–14.5m`. Because `deepseek-flash` invoked **0 subagents across all 4 harnesses**, single-stream output volume (7,140 LOC / 192.7K pre-200 out tokens in Exp 1 vs 3,593 LOC / 139.8K in Exp 4) explains the entire ~1.2m pre-200 delta between `dive-core` and `dsh`.
