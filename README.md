[![AmniTex v0.5.0. Keep the context. Cut the tokens. In a caller lookup test across 20 functions, AmniTex returned all 63 call sites in 608 reply tokens, down from 2,097.](docs/lookup-v05.png)](https://amni-scient.com/amnitex)

# AmniTex

**Local memory for AI coding assistants.** AmniTex indexes your project, finds the lines you need and remembers where you left off. Free and open source under the MIT license.

[Install](#install) · [Explore the results](https://amni-scient.com/amnitex#benchmarks) · [Check the data](bench/results.md) · [Try a lookup](#hybrid-lookup)

Works with Claude Code, Codex, Cursor, Gemini CLI, Grok Build, Windsurf and Claude Desktop on macOS, Linux and Windows.

## Install

Run the command from your project folder. The installer indexes that folder and configures the supported apps it finds, including Claude Code hooks and context settings.

**macOS and Linux**

```bash
curl -fsSL https://github.com/Amnibro/amnitex/releases/latest/download/install.sh | sh
```

**Windows PowerShell**

```powershell
irm https://github.com/Amnibro/amnitex/releases/latest/download/install.ps1 | iex
```

Restart your assistant and run `atex doctor` to check the setup. Use `atex update` to upgrade or `atex uninstall` to disconnect your apps and keep the local index.

<details>
<summary>Installation details, settings and automatic updates</summary>

The installer puts the native `atex` binary in `~/.local/bin` (`%USERPROFILE%\.local\bin` on Windows) and adds that folder to your PATH. It then runs the self-test, indexes the current folder into `~/.atex`, and wires every AI app it finds. Nothing is compiled on your machine: Linux x64, macOS (Apple Silicon and Intel) and Windows x64 get a prebuilt binary, and Windows on ARM runs the x64 one. Other systems build it with `cc`. The same installers are also served from `https://amni-scient.com/atex-install.sh` and `https://amni-scient.com/atex-install.ps1`.

The installer also wires six hooks into Claude Code (`SessionStart`, `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `PreCompact`, `Stop`) and sets tuned compact windows (`290,000` on 1M models, `283,000` otherwise, and `100,000` on Claude Haiku 5.5). Pass `atex install --lean-startup` to disable cloud-synced cowork skill/plugin bloat (`syncClaudeAiSkills=false`, `syncClaudeAiPlugins=false`, `skillListingMaxDescChars=250`, trimming ~15K startup tokens per call while keeping local skills intact). `atex install --no-compact-window` turns the compact windows off, `atex compact [--prune-sessions]` reclaims dead page bytes, and `atex uninstall` removes all wiring.

**Updates.** Once a day, when your AI app starts the atex server, atex checks the latest release in the background. It installs a new one only when the release's `SHA256SUMS` carries a valid signature from the AmniTeX release key built into atex, the downloaded binary matches its checksum, and the new binary passes `atex --selftest` on your machine; otherwise it keeps the version you have. The new version runs from the next start. `atex update` installs it now, `atex update --check` only reports it, and `atex update --off` (or `ATEX_NO_UPDATE=1`) turns the daily check off. The log is in `~/.atex/update/log`.

On Windows, the MCP server, the Claude Code hooks and Claude Desktop all work natively. Cursor gets the MCP server and its rule but not its hooks, which run a shell script. `atex run` and the self-test's check with several processes need a POSIX shell and use Git Bash, which Claude Code on Windows already requires; without it the self-test skips that check.

Under the hood it is written in [Gold](https://github.com/Amnibro/gold) and compiled to native [Helium](https://github.com/Amnibro/helium), with exact-match lookup through an RGBA texture LUT (`index.tex`): a 15 MB knowledge base loads in 22 ms.

</details>

### Install via AI Marketplaces

- **Claude Code Marketplace:**
  ```bash
  /plugin marketplace add Amnibro/amnitex
  /plugin install amnitex@amnitex-marketplace
  ```
- **Claude Desktop (Windows, macOS and Linux `.mcpb` extension):**
  Download [`amnitex.mcpb`](https://github.com/Amnibro/amnitex/releases/latest/download/amnitex.mcpb) and open it in Claude Desktop.
- **Grok Build Marketplace:**
  ```bash
  grok plugin install Amnibro/amnitex --trust
  grok plugin enable amnitex
  ```
- **Gemini CLI / Antigravity:**
  ```bash
  gemini extensions install https://github.com/Amnibro/amnitex
  ```
- **OpenAI Codex / Cursor / Windsurf:**
  Automatically wired by `atex install` (or load `.codex-plugin/plugin.json` / `.cursor-plugin/plugin.json`).

> Marketplace plugin installs register the MCP server as `atex serve`, so the `atex` binary must be on `PATH`. Run the one-line installer first.

---

## What it does

Before changing a function, ask your assistant **“Who calls `translate`?”** In our [Gold example](bench/v0.5.0/gold-callers.txt), AmniTex answers in one line.

```text
translate L777 <- build@942 build@943
```

`translate` starts on line 777. `build` calls it on lines 942 and 943. You can open just those lines in the generated Helium file. [Caller lookup](#hybrid-lookup) covers direct calls within a file. For other languages, use project search and exact line recall.

<details>
<summary>How the index, Claude Code hooks and session memory work</summary>

1. **5 Progressive Context Gears (`ctx_gear`):** Reads live transcript usage incrementally and tightens output budgets across Gears 0–4 (`1400 -> 800 -> 450 -> 280 -> 190` bytes) for `Bash`, `Read`, `Grep`, `Glob`, `Agent`, `WebFetch`, `WebSearch` and third-party `mcp__*` tools, saving every full output to disk with a pointer.
2. **JIT Multi-Repo `TexGrid` Index + Lossless Byte-Pages:** Automatically indexes active git repositories on `SessionStart` and high-context reads/searches under `project::<repo>/<path>` in 1 MiB `ATEXKB01` byte-pages indexed by a 64-bit FNV-1a 2D spatial texture grid (`TexGrid`). At Gear 3+, plain `Grep` and exploratory `rg`/`grep` calls are answered directly from the index with definition snippets (bypass anytime with `offset=1` or `| cat`).
3. **Cross-Tool Read Slicing & Deduplication:** Whole-file `Read` calls are sliced from Gear 0 with a symbol outline and exact line numbers while keeping `Edit` state valid. `Read` and compound shell reads (`cd dir && cat`, `head`, `sed -n`) share one content-hashed `atex-seen.tsv` table so unchanged re-reads are denied immediately, unsliced `cat` is rewritten to `sed -n` + outline, and edits invalidate the hash automatically.
4. **Per-Session Turn Store (`sess::*`) & Lean Startup:** Saves every completed turn word for word, restores `latest_state` (with touched file line counts) and standing rules (`manual::rules`) across `/clear` and compaction, and optionally trims ~15K startup tokens/call via `atex install --lean-startup`.

</details>

## Benchmarks

| Task | Before | With AmniTex | Result |
| --- | ---: | ---: | --- |
| Find callers of 20 functions in two Helium files | 2,097 tokens in matching lines | 608 tokens in caller lists | **71% fewer** with all 63 call sites |
| Answer 32 project questions, including fallback reads | 18,594 tokens with hybrid ranking off | 17,771 tokens with local Sphere concepts | **4.4% fewer** and one more hit before fallback |
| Replay 20 long Claude Code sessions | 444 compactions | 264 modeled compactions | **40.5% fewer** with the 290K window |

The first two tests count tool reply text in v0.5.0. Caller lists omit source expressions. The session replay models a separate workload. [See the samples, baselines and limitations](bench/results.md).

### What it saves in real sessions

`atex replay` reads the usage Claude Code logged for each request in your own sessions, shows what fills your context, and models what each setting would have sent, with prompt-cache prices included. It makes no model calls, so it costs nothing to run. It also prints `one_call_replies`: of the requests that follow tool calls, the share that follow just one. `one_call_input` is the same share counted in input tokens. Grouped tool calls bring both down.

On 20 long Claude Code sessions (`37,242` requests, `6,606M` logged input tokens):

| Policy | Input saved | Cost saved (1.25×) | Cost saved (2×) | Compactions |
|---|---:|---:|---:|---:|
| `cap Bash 2K` (old baseline) | 0.3% | 0.3% | 0.3% | 444 |
| `atex gears v2` (hooks alone) | 9.3% | 11.4% | 12.3% | 444 |
| `atex gears v2 + lean startup` | 17.3% | 17.5% | 17.6% | 444 |
| **`atex full` (gears + JIT index + lean)** | **37.5%** | **34.3%** | **32.9%** | 444 |
| **`atex full + 290K window` (default)** | **24.5%** | **23.3%** | **24.2%** | **264 (−40.5%)** |
| **`atex full + /clear +80K` (state handoff)** | **50.5%** | **44.3%** | **41.6%** | 725 |
| `550K window` (why giant windows hurt) | −74.2% | −52.1% | −42.1% | 107 |

- **Replay estimates potential savings.** Run `atex replay` for a model based on your own logs. For retrieval measurements, compare `atex bench bench/lookup_heldout.tsv` on the same indexed snapshot. Exact search gets the answer string as input. Keyword search gets the question. The default report counts bytes, and the [token comparison](bench/context.md) includes follow-up reads.
- **Cost** counts input only and uses Anthropic prompt-cache ratios: cache reads at `0.05×`, cache writes at `1.25×` (5m) or `2×` (1h), and an `8K`-token compaction summary at `5×` per compaction. Subscription limits are not published, so your limit may move differently.
- **Why `290K` beats `550K`:** Letting dead turns accumulate to `500K+` across 24-call chains inflates cache reads (`−74.2%` input). Tuning the 1M-model default window to `290,000` (`~257K` trigger) cuts compactions `444 -> 264` (`−40.5%`) while still saving `24.5%` input and `24.2%` cost automatically.

<details>
<summary>Request counts and context window tests</summary>

### Fewer replies

Every reply from the assistant re-reads the whole context, so fewer replies means less input. Since v0.4.6 the SessionStart hook and `atex run` ask the assistant to group its tool calls: the edits, the command that checks them and the next reads go in one reply. Measured on a 40-module bug-fix task, where every run passed the same 360 hidden checks:

| Setup | Runs | Requests | Input tokens | API price |
|---|---:|---:|---:|---:|
| Claude Code session, Claude Opus 5.5 | 2 | 85 | 5.68M | $2.77 |
| Claude Code session with the SessionStart instruction, Claude Opus 5.5 | 2 | 43 | 2.74M | $2.08 |
| `atex run` v0.4.5, Claude Opus 5.5 | 3 | 100 | 2.54M | $1.73 |
| `atex run` with grouped tool calls, Claude Opus 5.5 | 4 | 53 | 1.37M | $1.57 |
| Claude Code session, Claude Haiku 5.5 | 2 | 105 | 9.39M | $0.46 |
| Claude Code session with the SessionStart instruction, Claude Haiku 5.5 | 3 | 42 | 3.75M | $0.26 |
| `atex run` v0.4.5, Claude Haiku 5.5 | 2 | 109 | 3.04M | $0.07 |
| `atex run --check` with grouped tool calls, Claude Haiku 5.5 | 3 | 48 | 1.41M | $0.05 |

Each row is the mean of its runs, and the Claude Code sessions are `claude -p` runs with no MCP servers. In each pair, requests and input fall by 46% to 60%. Price falls less, because cached input is the cheapest part of a request, and the assistant's own output and anything new it reads cost the same either way.

Against a Claude Code session without the instruction, `atex run` with grouped tool calls used 76% less input on Claude Opus 5.5 and 85% less on Claude Haiku 5.5. Claude Code 2.1.321 prices a Claude Haiku 5.5 request above 100,000 prompt tokens at five times the base rate, and `atex run` at its default `--cut` kept every request below that line.

### A smaller window for Claude Haiku 5.5

Claude Code's price table charges a Claude Haiku 5.5 request five times the base rate once its prompt passes 100,000 tokens. Since v0.4.7 `atex install` gives that model its own compact window of 100,000 tokens, the smallest Claude Code accepts. Claude Code then compacts at about 67K tokens, which leaves about 33K tokens of room under that line. Measured on the same 40-module task, with the SessionStart instruction on in both setups and every run passing the 360 hidden checks:

| Setup | Runs | Requests above 100K | Largest request | Input tokens | API price |
|---|---:|---:|---:|---:|---:|
| Window of 283,000 for every model (v0.4.6) | 3 | 19 | 165K | 3.93M | $0.284 |
| Window of 100,000 for Claude Haiku 5.5 (v0.4.7) | 3 | 0 | 70K | 2.18M | $0.085 |

Each row is the mean of its runs on Claude Code 2.1.322, except the largest request, which is the largest in any run. Compaction requests are counted. Price fell by 70% and input by 44%, with about the same number of replies. The runs with the smaller window compacted one to three times each and took 317 seconds on average, against 307.

- **The window follows the model.** It also applies when Claude Haiku 5.5 runs as a subagent of another model.
- Allow headroom for large tool replies. A single reply above roughly 33K tokens can trigger compaction.
- **A task that needs more than about 67K tokens in view at once keeps compacting.** Give that session a larger window with `/autocompact`. `atex install` keeps a window you set yourself.

</details>

### Conversation store

Reproducible via `./bench_conv_lut_bin` (`bench_conv_lut.gold`, 200 simulated turns, 20 planted facts):

- **200-turn ingest time:** `2.28 ms` total
- **Single-query `TexGrid` lookup:** `1.66 µs`
- **Exact fact recall at turn 200:** `20/20` (each query shares a keyword with its fact)

<details>
<summary>Indexing, recall tests and tuning</summary>

### Nonce texture LUT (v0.3.3)

Every unique word, symbol and compound identifier (`snake_case`, `dotted.names`, `kebab-case`, plus their parts) gets a sequential 32-bit nonce. Each nonce's entry list is packed into `index.tex`, an RGBA texture (4096 texels wide, one 32-bit value per texel): an offset table, then a postings table. Lookup is word → nonce → offset texel → postings run, with exact matches and no hash-cell collisions. On startup, atex loads the texture directly and rebuilds it only when the KB changes.

| KB | Unique nonces | Postings | `index.tex` | Cold load | Full rebuild |
|---|---:|---:|---:|---:|---:|
| 15.3 MB, 1,225 entries | 80,420 | 373,558 | 2.9 MB (4096×111 RGBA) | 22 ms | 133 ms |

### Lossless retrieval (v0.3.4)

Every stored byte stays reachable from a search result:

- **Paging.** `atex_search` shows confident results first. Follow the footer’s `page=N` even when the first page has no strong match. Use `full=true` or `atex search --full` to show duplicate keys, wider snippets and a preview of the next matches.
- **Line references.** Each snippet shows its line range. `also: L120,340 (+n)` points to other matching lines and counts additional matches. Set `ATEX_FULL_CONTEXT=1` to expand search previews, folder summaries and query recall.
- **Line-range recall.** `atex_recall(key, lines="a-b")` returns exactly those lines. Truncated recalls end with the precise remaining range (`rest: lines="58-212"`).
- **Exact mode.** `atex_search(query, exact=true)` scans all stored text for the literal string (case-exact matches first, then case-insensitive) and returns `key:Ln: line` rows, windowed around the match, paged by whole rows.
- **Phrase nonces.** Adjacent query words are joined (`key score` → `key_score`, `keyscore`) and used when that compound exists in the vocabulary.

Ranking: IDF weights over exact nonces, a passage re-rank (query terms found within ±1 line), a bonus for definition lines, plural/`-ies`/`-ed`/`-er` stemming, a code-vocabulary map (directory→dir, environment→env, python→py …), phrase nonces, confidence ordering, line-range snippets, and generated `.amni` files skipped when their `.gold` source is present.

### Hybrid lookup

For a shared knowledge base, run `atex init --repo /path/to/myapp` to register files under `project::myapp/`. Choose distinct folder names. Automatic project discovery counts available folders toward its limit and keeps offline roots registered.

AmniTex uses local Sphere ranking by default in `atex_where` and targeted `atex_recall`. It keeps the top two matching lines in order. It can promote a third line from another five-line passage using weighted term coverage and a spherical projection. Results still cite the indexed source. A related question never inherits a cached answer. Exact repeats can reuse a small in-process cache after checking the project key, query, index revision, path and current bytes.

For direct callers, use `atex_where(query="callers parse build", path="src/main.gold")` or `atex where "callers parse build" --path src/main.gold`. Use the exact indexed path, including the repo prefix when present. A result like `parse L17 <- build@42` means the function defined on line 17 is called by build on line 42. Positions refer to the generated `.amni` file. Rebuild after editing Gold. This lookup covers same-file direct calls with the opening parenthesis on the same line. It skips indirect and cross-file calls.

The built-in scanner labels approximate results. For compiler references set `ATEX_HC` to a trusted absolute path to a Helium compiler supporting `--query`. On Unix AmniTex also looks for `~/.local/bin/atex-hc` and `~/.local/bin/hc`. Missing or incompatible compilers fall back locally. Set `AMI_SPHERE` to an optional local Sphere concept archive. If unset, AmniTex looks under `~/ai/Amni-Ai/data/concepts/sphere.npz`. The default projection works offline without that file.

Check `atex stats` for the active modes. Set `ATEX_HYBRID=0` in the server environment for the previous lookup behavior. Exact search, explicit line ranges and stored entries are unchanged. Restart existing MCP connections to load a newly installed binary.

### Find files and lines (v0.3.6)

`atex_where(query)` answers "which files?" with ranked file keys, matching line numbers, and one best line from each. `atex_recall(key, query="...")` then returns only the matching lines in that file.

Results stay current. Folders registered with `atex init <folder>` are checked on each lookup, so edited, new, and deleted files are picked up without re-indexing. A search for an identifier matches the whole identifier; if it exists nowhere, the result says so before listing partial matches.

| Set | `atex_where` + one `atex_recall` | Whole files | Fewer characters |
|---|---:|---:|---:|
| Tuning set (22) | 28,887 | 783,969 | 96% |
| Held-out set (10) | 21,845 | 371,443 | 94% |

Measured with `atex bench <questions.tsv>`, which runs lookups with known answers and no live agent. Counts include a 41-line read at the right spot when the answer has not appeared yet. Results: [`bench/tier_tuning_results.json`](bench/tier_tuning_results.json), [`bench/tier_heldout_results.json`](bench/tier_heldout_results.json).

</details>

### Claude Code hooks and settings

`atex install` adds these to `~/.claude/settings.json`, keeping everything else there and saving the old file as `settings.json.atex-backup`. The Claude Code plugin's `hooks/hooks.json` adds the same hooks, but not the compact windows.

- **Stop** → `atex hook stop` saves the turn's prompt, final reply and touched files as `sess::<session>::turn_<N>`, and refreshes `sess::<session>::latest_state`, so two sessions in one folder never mix. It also lists the session in `conv::<project>::sessions`, the folder's seven most recent sessions. Input without a session id saves under `conv::<project>::` as before.
- **PreCompact** → `atex hook compact` saves the turn in progress the same way just before Claude Code compacts, so a turn cut short by compaction comes back too. It also gives Claude Code's summarizer a 28,000 character limit and tells it to rewrite the previous summary instead of copying it forward, so long sessions keep room to work after each compaction.
- **SessionStart** → `atex hook start` asks the assistant to group its tool calls. Every reply re-reads the whole context, so edits, the command that checks them and the next reads go in one reply. A step that must not follow a failure, such as a commit or a push, stays behind `&&` or waits for a later reply. Set `ATEX_TIP=0` to turn this off. When the knowledge base holds standing rules under `manual::rules`, every session starts with them. After compaction the hook also injects that session's own `latest_state`, about 1.1K tokens holding the last three turns, even when the session moved to another folder. After `/clear` it injects the state of the session that ran before it in the same Claude Code window (found through `CLAUDE_PID`). A new session, or a `/clear` it cannot link, gets a short index of the folder's recent sessions with their last prompts and keys to recall. When an older install's settings lack a hook this version adds, the first session start adds it, keeping everything else.
- **UserPromptSubmit** → `atex hook prompt` adds the first line of `manual::rules` to every prompt, so standing rules such as tone, persona and house language survive long sessions and compaction. Store them with `atex_remember` key `rules` and keep line 1 a one-line digest; without the entry the hook adds nothing.
- **PostToolUse** (Bash) → `atex hook tool` keeps a long output on disk. The assistant sees the start, the end, and any error lines, plus a note with the path to the full output. Nothing in the conversation is edited later, so the prompt cache stays valid. Set `ATEX_TOOL_CAP` to change the limit (default 4,200 characters, about 2K tokens), or to `0` to turn this off.
- **`autoCompactWindow: 283000`** → Claude Code compacts at about 250K tokens.
- **`modelSettings` → `claude-haiku-5-5` → `autoCompactWindow: 100000`** → Claude Haiku 5.5 compacts at about 67K tokens. That leaves about 33K tokens of room under the 100,000-token line, where its price goes up five times. This also applies when it runs as a subagent of another model.

A window you set yourself is kept, whether it is for every model or for one. `atex install` and `atex doctor` list the windows in force, and `atex install --no-compact-window` turns off the ones atex set. Claude Code older than 2.1.288 has no window per model, so there atex sets `CLAUDE_CODE_AUTO_COMPACT_WINDOW=283000` instead. That variable overrides the windows in settings, so on newer versions atex removes the copy it wrote. A value of your own in that variable stays, and atex then leaves the windows alone.

### Run a task in small parts

`atex run` keeps context small for one whole task, with no proxy and using your normal Claude Code sign-in:

```bash
atex run --allow-all "Fix the failing tests in src/parser"
```

1. It starts `claude -p` with six tools (`Bash`, `Read`, `Edit`, `Write`, `Grep`, `Glob`) and your `CLAUDE.md` rules, but no MCP servers, plugins, skills or settings hooks. Its instructions ask the agent to group tool calls, the same way the SessionStart hook does.
2. After each tool call it checks how much context has grown. At `--cut` tokens (40,000 by default) it stops the part cleanly.
3. It asks that same session for short notes on what is done, what is left and the next step. The session is resumed from the cache.
4. The next part starts with only the task and those notes. This repeats until the task is finished or `--parts` is reached (30 by default).

| Option | What it does |
|---|---|
| `--cut <tokens>` | Context growth allowed in each part |
| `--parts <n>` | Most parts before stopping (exit code 3) |
| `--check "<command>"` | A command that exits 0 when the work is right, for example `--check "npm test"` |
| `--allow-all` | Let the agent run any tool without asking (`--dangerously-skip-permissions`). Without it, edits and reads are allowed and everything else, including `Bash`, is refused |
| `-- <flags>` | Passed to `claude`, for example `-- --model sonnet --effort high` |

With `--check`, atex runs the command itself after every reply that edits a file and shows the agent the exit code and the end of the output, so the agent does not spend a reply on running it. When the agent reports the task done, the command runs once more. If it fails, the agent gets the output and up to two more rounds to fix it. If it still fails, the run stops with exit code 4. The command runs with `sh` from the folder where `atex run` was started and is stopped after `ATEX_CHECK_SECS` seconds (270 by default).

The final reply goes to standard output, and progress and token counts go to standard error. Each run keeps its prompts, notes and raw logs in `.atex/runs/<id>/`, and saves notes and the result as `run::<id>::part_<n>` and `run::<id>::result`, which `atex_recall` can read later.

A run uses the 5-minute prompt cache. Its cache writes cost 1.25× input instead of the 2× of the 1-hour cache, which is what Claude Code uses on a subscription. Because a run calls the model back to back, the cache stays warm. To choose another lifetime, set `CLAUDE_CODE_PROMPT_CACHE_TTL`.

While a run is going there is no interactive screen and no Remote Control, and nobody can answer the agent's questions. Follow a part with `tail -f` on its log. A cut has a cost: each new part spends calls finding its place again, so a short task costs less with no cuts at all. It needs a POSIX shell. On Windows it uses Git Bash, and without Git Bash it stops with a message.

`atex doctor` checks the wiring, and `atex uninstall` removes it. Run `/clear` between unrelated tasks. Recent state comes back automatically, and older turns stay available through `atex_recall` / `atex_search`.

## How it differs from other memory layers

|                          | atex | Vector DB (Pinecone / Chroma) | mem0 / basic-memory | "Just paste it"       |
|--------------------------|-----|-------------------------------|---------------------|-----------------------|
| Local                    | yes | no (or self-host)             | yes / hybrid        | yes                   |
| Cost                     | free | $$/mo                         | free / hybrid       | free                  |
| Lossless exact recall    | yes | no (embedding-lossy)          | varies              | yes                   |
| Multi-AI-client (MCP)    | yes | typically one client          | yes                 | every session         |
| Persists across vendors  | yes | per integration               | yes                 | no                    |
| Embedding model required | no  | yes                           | usually yes         | no                    |
| Setup time               | ~10 seconds | hours                         | minutes             | none (but never ends) |

## Tools exposed over MCP

| Tool                          | Use when |
|-------------------------------|-----|
| `atex_search(query, k, max_chars, page, exact, full)` | Use `page` for more results, `exact=true` for literal text or `full=true` for broader keyword context |
| `atex_recall(key, max_chars, lines, query)` | Exact key lookup, e.g. `project::src/auth.ts`; `lines="a-b"` returns a line range, `query` returns only the matching lines |
| `atex_remember(key, text)`    | You explicitly tell it "remember that X" |
| `atex_list_keys(prefix, max)` | Discover what is known about an area |
| `atex_stats()`                | Inspect KB size / fill |
| `atex_where(query, k, path)`  | Find which files hold something: file keys, line numbers, one best line each |

Server-side validation: `atex_remember` keys must match `^[a-zA-Z0-9_\-./:(),'—]{1,256}$`, must not contain `..`, text payload capped at 1 MiB.

The same tools are shell commands, so they work in the session that installed atex. Cursor, Claude Code, Gemini CLI, and the other clients load the MCP server when a session starts, and a session that is already running does not gain the new tools. `atex doctor` and `atex install` print the commands:

```bash
atex search "<words>" [--exact] [--page N]
atex where "<words>" [--path <prefix>]
atex where "callers parse build" --path src/main.gold
atex recall <key> [--query "<words>" | --lines a-b]
atex remember <key> [--text "<fact>" | --file <path>]
atex keys [--prefix <prefix>]
```

`atex remember` reads stdin when neither `--text` nor `--file` is set. A key without a `manual::` or `conv::` prefix is stored under `manual::`.

Several servers and hooks can share one knowledge base. Each write takes a short lock (`write.lock` in the KB folder) and picks up other writers' changes first, so facts are not lost when sessions write at the same moment. A lock left by a crashed process is cleared after 30 seconds. If a write cannot get the lock within 40 seconds, or the folder is read-only, `atex_remember` returns an error instead of reporting success.

<details>
<summary>Storage format and benchmark reproduction</summary>

## Storage format

Pages only grow for now: each changed file is stored again as a new copy, and the space used by the old copy is not reclaimed. To turn on automatic refresh for a knowledge base made before v0.3.6, run `atex init <folder>` once. Your home folder is never registered, so run it on a project folder.

Lossless byte-page key-value store. Pages are mem-mappable; the index is JSON. No proprietary formats, no embedding indices, no ML dependencies.

- `.atex/pages/page_<idx>.kb.page` — raw byte stream, default 1 MiB per page (configurable via `ATEX_PAGE_W` / `ATEX_PAGE_H`)
- `.atex/index.json` — entry index `{key: {page_idx, offset, length, meta}}`
- `.atex/manual/` — user-taught facts (kept in git for team sharing)
- `.atex/config.json` — project config (kept in git)

## Reproducibility

```bash
git clone https://github.com/Amnibro/amnitex
cd amnitex
sh scripts/build-native.sh ./atex-bin                       # build the native binary
HC_LIB=.helium/hc/lib .helium/build/hc build tests/atex_test.amni -o ./atex-test
./atex-test ./atex-bin .                                    # the Gold test suite
./atex-bin init . --atex-dir ./kb
./atex-bin bench bench/lookup_heldout.tsv --atex-dir ./kb   # lookup numbers above
./atex-bin replay                                           # your own Claude Code sessions
```

</details>

## Paper

[`paper/atex.tex`](paper/atex.tex) — arXiv preprint draft, cs.IR + cs.CL, with the full case study of using `atex` to track context while building `atex` (see [`DOGFOOD.md`](DOGFOOD.md)).


## Privacy Policy

Amnitex runs on your computer. Amniscient does not receive your project files, conversation text, or search queries.

**What it processes.** The MCP server and the `atex` CLI read the files you index (`atex init`), the facts you or the assistant store (`atex remember` / `atex_remember`), conversation turns the hooks save, and the search or recall queries the assistant sends over stdio. All of that stays on the machine that runs `atex`.

**Where it is stored.** The knowledge base is a local folder: `$ATEX_DIR` if you set it, otherwise `./.atex` when that directory already exists, otherwise `~/ai/.atex` when that directory already exists, otherwise `~/.atex` (`%USERPROFILE%\.atex` on Windows). Inside it, byte pages live in `pages/`, the key index in `index.json`, and update checks in `update/` (the daily-update log is `update/log`). User-taught facts also go under `manual/`. Clearing that folder removes the store.

**Client wiring.** `atex install` writes MCP server entries and hooks into the AI apps it finds on your account, such as `~/.claude.json`, `~/.cursor/mcp.json`, `~/.gemini/settings.json`, `~/.codex/config.toml`, `~/.grok/config.toml`, Windsurf's `mcp_config.json`, and Claude Desktop's config (`~/.config/Claude/`, macOS Application Support, or `%APPDATA%\Claude\` on Windows). `atex uninstall` removes that wiring.

**Network.** The only network use is optional self-update. About once a day, when an AI app starts `atex serve`, atex may download `SHA256SUMS`, `SHA256SUMS.sig`, `VERSION`, and the platform binary from the GitHub Releases URL (or `$ATEX_UPDATE_URL`). It installs a new binary only when the sums file is signed by the release key built into atex, the binary matches its checksum, and `atex --selftest` passes. GitHub can see that request, the same as any other release download. There is no telemetry and no account. `atex update --off` or `ATEX_NO_UPDATE=1` turns the check off.

**Contact.** [privacy@amni-scient.com](mailto:privacy@amni-scient.com). The same policy is on [amni-scient.com/privacy-amnitex](https://amni-scient.com/privacy-amnitex.html).

## License

MIT — see [LICENSE](LICENSE).

## Citation

```bibtex
@misc{atex2026,
  title  = {atex: A Lossless Byte-Page Memory Layer for MCP-Capable AI Coding Assistants},
  author = {Amni-Scient},
  year   = {2026},
  note   = {arXiv preprint forthcoming}
}
```

## Contributing

Issues and PRs welcome at [github.com/Amnibro/amnitex](https://github.com/Amnibro/amnitex). See [DOGFOOD.md](DOGFOOD.md) for the case study of using atex while building atex (19/19 search hits, 18/18 recall hits across the build).
