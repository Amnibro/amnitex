[![AmniTex — Keep the context. Cut the tokens. 2,097 to 608 reply tokens across 63 call sites and 20 functions.](docs/lookup-v05.png)](https://amni-scient.com/amnitex)

# AmniTex

**Local lossless memory for AI coding assistants.** Zero embeddings, zero cloud, pure [Gold](https://github.com/Amnibro/gold) / [Helium](https://github.com/Amnibro/helium). MIT licensed.

[Install](#install) · [Merc-ATEX 4M Stream](#merc-atex) · [Benchmarks](#benchmarks) · [Tools](#tools-exposed-over-mcp) · [Data](bench/results.md)

| Caller tokens | Just AmniTex bill | `/clear +80K` bill | 4M GPU KV (Merc-ATEX) | Recall |
| :---: | :---: | :---: | :---: | :---: |
| **−71%** | **−16.5%** *(0 extra resets)* | **−42.5%** *(−53.0% input)* | **16.06 MB** *(vs 256 GB)* | **24/24 (100%)** |

Works with Claude Code, Codex, Cursor, Gemini CLI, Grok Build, Windsurf, and Claude Desktop on macOS, Linux, and Windows.

---

## Install

**macOS / Linux**
```bash
curl -fsSL https://github.com/Amnibro/amnitex/releases/latest/download/install.sh | sh
```

**Windows PowerShell**
```powershell
irm https://github.com/Amnibro/amnitex/releases/latest/download/install.ps1 | iex
```

Restart your assistant and run `atex doctor`. Upgrade with `atex update` · disconnect with `atex uninstall`.

<details>
<summary>Marketplaces, flags & auto-update details</summary>

- **Claude Code:** `/plugin marketplace add Amnibro/amnitex` → `/plugin install amnitex@amnitex-marketplace`
- **Claude Desktop:** open [`amnitex.mcpb`](https://github.com/Amnibro/amnitex/releases/latest/download/amnitex.mcpb)
- **Grok Build:** `grok plugin install Amnibro/amnitex --trust && grok plugin enable amnitex`
- **Gemini CLI / Antigravity:** `gemini extensions install https://github.com/Amnibro/amnitex`
- **Codex / Cursor / Windsurf:** wired automatically by `atex install` (binary must be on `PATH`).

Flags: `atex install --lean-startup` (trims ~15K startup tokens/call) · `--no-compact-window` (keeps client defaults) · `atex compact [--prune-sessions]` (reclaims overwritten page bytes).

Daily signed updates run in the background and install only after Ed25519 signature verification, SHA-256 match, and `atex --selftest` pass. Disable with `atex update --off` or `ATEX_NO_UPDATE=1`. Log: `~/.atex/update/log`.

</details>

---

## Merc-ATEX

Keep a tiny fixed GPU KV ring (`257` slots = `16.06 MB` constant on a 9B model) and file evicted tokens losslessly into AmniTex `ATEXKB01` byte-pages instead of dropping them. Buried events page straight back into the active window on demand.

![How Merc-ATEX handles 4M tokens in 16 MB of GPU KV](docs/merc-atex-stream.jpg)

![Merc-ATEX GPU KV memory and old-fact recall](docs/merc-atex-memory.svg)

| Milestone | Full-KV Req | Merc-ATEX KV | Comp | GPU tok/s | ATEX tok/s | Shifts | NaN | Base | Merc-ATEX |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 64k (`65,536`) | 4.00 GB | 16.06 MB | 255× | 124/s | 17.6M/s | 4 | 0 | 50.0% | **100.0%** |
| 256k (`262,144`) | 16.00 GB | 16.06 MB | 1,020× | 118/s | 20.5M/s | 9 | 0 | 50.0% | **100.0%** |
| 512k (`524,288`) | 32.00 GB | 16.06 MB | 2,040× | 129/s | 14.1M/s | 14 | 0 | 50.0% | **100.0%** |
| 1M (`1,048,576`) | 64.00 GB | 16.06 MB | 4,080× | 127/s | 15.4M/s | 20 | 0 | 50.0% | **100.0%** |
| 2M (`2,097,152`) | 128.00 GB | 16.06 MB | 8,160× | 130/s | 49.2M/s | 25 | 0 | 50.0% | **100.0%** |
| 4M (`4,194,304`) | 256.00 GB | 16.06 MB | **16,320×** | 129/s | 40.1M/s | 30 | **0** | 12/24 | **24/24** |

> `Ternary-Bonsai-2-9B-Q2_0.gguf` (32L `qwen35`) on RX 7800 XT · **347 planted events** (past the 257-slot ceiling). The full 4,194,304-token text stream went into AmniTex byte-pages (zero `TexGrid` rebuilds), while 512 GPU tokens per milestone drove 30 live SO(2) RoPE compactions plus 48 live generations (24 bare ring vs 24 Merc-ATEX).

```bash
atex stream merc --sink "LAW_ZERO: never drop safety rules" --file stream.log --budget 257
atex stream merc --query "CRITICAL_ALPHA_ORIGIN" --budget 257 --k 3
```

---

## Benchmarks

### What it saves in real sessions

![Relative API bill across baseline, half autocompact, just AmniTex, and AmniTex plus rolling handoff](docs/session-replay.svg)

| Setup *(20 real sessions · 26,009 reqs · 6,060M input)* | Input saved | Cost saved (1.25×) | Cost saved (2×) | Resets |
| --- | ---: | ---: | ---: | ---: |
| **Baseline** (`today`) | 0.0% | 0.0% | 0.0% | 418 |
| **Half autocompact** (`145K`, half of `290K`) | 26.6% | −107.7% | **−131.0%** *(2.3× bill)* | **5,781** |
| **Tighter window** (`200K`, no AmniTex) | 28.2% | 7.7% | 2.7% | 615 |
| **Window only** (`290K`, no AmniTex) | 15.4% | 9.3% | 7.4% | 95 |
| **Just AmniTex** (`atex full`, no window change) | 20.2% | **17.6%** | **16.5%** | 418 |
| **AmniTex default** (`atex full + 290K`) | 24.8% | **18.2%** | **17.7%** | **389** |
| **AmniTex + rolling handoff** (`atex full + /clear +80K`) | **53.0%** | **45.5%** | **42.5%** | 818 |

> `median_start=93,006` · `median_after_compact=138,087`. Setting `145K` alone leaves ~7K headroom and loops compaction summaries; `290K` alone triggers fewer simulated resets because it ignores organic drops logged in `today`. Run `atex replay` on your own Claude Code logs (zero API calls). Full notes: [bench/results.md](bench/results.md).

### Lookup & storage numbers

| Workload | Before | With AmniTex | Result |
| --- | ---: | ---: | --- |
| Caller lookup (20 fns, 63 calls, v0.5.0) | 2,097 tok | **608 tok** | **−71%** (`translate L777 <- build@942`) |
| Project Q&A (32 qs, w/ fallback) | 18,594 tok | **17,720 tok** | **−4.7%** built-in · 21/32 pre-fallback |
| `atex_where` + recall vs whole files | 784K / 371K chars | **29K / 22K chars** | **−96% tuning / −94% held-out** |
| `index.tex` RGBA LUT (15.3 MB KB) | — | 2.9 MB (`4096×111`) | **22 ms** cold load · **133 ms** rebuild |
| Conversation store (200 turns, 20 facts) | — | `2.28 ms` ingest | **1.66 µs** lookup · **20/20** recall |

<details>
<summary>Grouped tool calls, Haiku 100K window & hybrid lookup</summary>

### Hybrid lookup

Register shared repos via `atex init --repo /path/to/app`. Local Sphere ranking runs by default (`ATEX_HYBRID=0` disables it). Caller graphs use `ATEX_HC` (or `~/.local/bin/atex-hc` / `hc`) with a labeled local scanner fallback. Optional local concept archive: `AMI_SPHERE`.

- **40-module task (360 checks):** `atex run --check` with grouped tool calls cut input **76%** on Opus 5.5 (`5.68M → 1.37M`, `$2.77 → $1.57`) and **85%** on Haiku 5.5 (`9.39M → 1.41M`, `$0.46 → $0.05`).
- **Haiku 5.5 `100K` window:** dropped requests above 100K from `19 → 0`, input **−44%** (`3.93M → 2.18M`), price **−70%** (`$0.284 → $0.085`).
- **Six Claude Code hooks:** `Stop`, `PreCompact` (28K summary cap), `SessionStart`, `UserPromptSubmit` (`manual::rules`), `PostToolUse` (output cap to disk), plus 5 progressive context gears (`1400 → 190` bytes) and cross-tool read deduplication.
- **Run in parts:** `atex run --allow-all --check "npm test" "Fix failing tests"` cuts context at `--cut` (default `40,000` tokens) and hands off notes via `run::<id>::*`.
- **Raw data:** [bench/results.md](bench/results.md) · [bench/context.md](bench/context.md) · [tuning JSON](bench/tier_tuning_results.json) · [held-out JSON](bench/tier_heldout_results.json) · [Gold callers](bench/v0.5.0/gold-callers.txt).

</details>

---

## Tools exposed over MCP

| Tool | Purpose |
| --- | --- |
| `atex_where(query, k, path)` | Rank files, matching lines, or same-file callers (`query="callers NAME"`) |
| `atex_search(query, k, max_chars, page, exact, full)` | Keyword, literal (`exact=true`), or wide (`full=true`) search |
| `atex_recall(key, max_chars, lines, query)` | Exact byte-page recall, line range (`a-b`), or matching lines only |
| `atex_stream(stream, sink, append, query, budget, k)` | Fixed-budget `[SINK] + [EVENTS] + [TAIL]` ring over lossless byte-pages |
| `atex_remember(key, text)` | Persist a fact under `manual::` (max 1 MiB, lock-safe across writers) |
| `atex_forget(key)` | Delete an entry by key |
| `atex_list_keys(prefix, max)` | List keys matching a prefix |
| `atex_stats()` | Index fill, active modes, and context tracker path |

All tools mirror directly as shell commands (`atex search`, `atex where`, `atex recall`, `atex stream`, `atex remember`, `atex keys`).

---

## Why AmniTex?

| | AmniTex | Vector DB | mem0 / basic-memory | Paste it all |
| --- | :---: | :---: | :---: | :---: |
| Local & free | yes | self-host / $$ | hybrid | yes |
| Lossless exact recall | **yes** | no | varies | yes |
| Constant-KV 4M stream | **yes (`atex_stream`)** | no | no | OOM |
| Embedding model needed | **no** | yes | usually | no |
| Multi-client MCP | **yes** | single | yes | no |

---

<details>
<summary>Storage format, build from source & reproducibility</summary>

- **Layout:** `.atex/pages/page_*.kb.page` (1 MiB `ATEXKB01` raw byte pages) · `.atex/index.json` · `.atex/manual/` · `.atex/config.json`. Multi-writer safe via `write.lock`.
- **Build & test:**
  ```bash
  git clone https://github.com/Amnibro/amnitex && cd amnitex
  sh scripts/build-native.sh ./atex-bin
  HC_LIB=.helium/hc/lib .helium/build/hc build tests/atex_test.amni -o ./atex-test
  ./atex-test ./atex-bin .
  ./atex-bin init . --atex-dir ./kb && ./atex-bin bench bench/lookup_heldout.tsv --atex-dir ./kb
  ```

</details>

**Paper:** [`paper/atex.tex`](paper/atex.tex) (arXiv draft, `cs.IR` + `cs.CL`) · [`DOGFOOD.md`](DOGFOOD.md) (19/19 search, 18/18 recall)  
**Privacy:** 100% local, zero telemetry, zero accounts. Only network call is optional daily signed update check (`ATEX_NO_UPDATE=1`). Policy: [amni-scient.com/privacy-amnitex](https://amni-scient.com/privacy-amnitex.html) · [privacy@amni-scient.com](mailto:privacy@amni-scient.com)  
**License:** [MIT](LICENSE) · Issues & PRs: [github.com/Amnibro/amnitex](https://github.com/Amnibro/amnitex)

```bibtex
@misc{atex2026,
  title  = {atex: A Lossless Byte-Page Memory Layer for MCP-Capable AI Coding Assistants},
  author = {Amni-Scient},
  year   = {2026},
  note   = {arXiv preprint forthcoming}
}
```
