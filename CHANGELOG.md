# Changelog

## Unreleased

## [0.5.2] — 2026-12-23

### Added

- `atex_stream` (MCP) and `atex stream` (CLI): fixed-budget `[SINK] + [EVENTS] + [TAIL]` active context ring backed by lossless `ATEXKB01` byte-pages with binary-searched chunk counts (zero `TexGrid` rebuilds across multi-million-token streams) and ephemeral-key isolation from project search.
- `atex replay` now models `compact at 145K (half 290K)` and `compact at 290K` directly alongside baseline, `atex full`, `atex full + 290K`, and `atex full + /clear +80K`.

### Changed

- Streamlined `README.md` (`366 -> 174` lines) with exact SVG charts (`docs/merc-atex-memory.svg`, `docs/session-replay.svg`), Merc-ATEX architecture diagram (`docs/merc-atex-stream.jpg`), and updated benchmark tables in `bench/results.md`.

## [0.5.1] — 2026-12-22

### Fixed

- The `PreCompact` hook now asks Claude Code's summarizer to stay under 28,000 characters and to rewrite the previous summary instead of copying it forward. In one session the summary had grown from 15K to 195K characters over 107 compactions, which led to "Autocompact is thrashing".

## [0.5.0] — 2026-12-20

### Changed

- `atex init --repo /path/to/project` registers a project by folder name. Missing roots no longer consume automatic project slots. Incomplete scans keep unvisited entries.

- Default lookup uses Sphere to rank additional evidence within the existing reply budget. Exact repeat queries check the current source before using cached excerpts. Set `ATEX_HYBRID=0` to disable hybrid lookup.
- Use `atex where "callers NAME" --path file.gold` or the same query and path in `atex_where` for compact same-file Helium caller lists. A local scanner supplies labeled estimates when the compiler is unavailable.
- Search folds redundant entries by default. Use `--full` or `full=true` to restore wider excerpts and duplicate keys.
- Failed writes no longer publish broken page offsets. Compaction stages replacement pages before publishing the new index. Newer and older Helium builds can read both grid formats.

### Fixed

- When clients start together on a new knowledge base, each writer rechecks the index under the write lock. A client can read the index created by another writer during startup.

- `atex serve` memory stays bounded. Knowledge-base pages live in a 77-page cache (`ATEX_PAGE_CACHE` sets the count), a full index rebuild releases its posting buffer when it ends, `index.json` reloads reuse one buffer, and postings are stored as 32-bit ids. On a 1.2 GB knowledge base a long-running server now holds about 360 MB through repeated reloads. It used to reach 2 GB and add about 29 MB for every write by another session.

### Added

- `atex search`, `atex where`, `atex recall`, `atex remember`, and `atex keys` run the knowledge-base tools from the shell. A session that installed atex in the middle of a run can search, recall, and save before the next session loads the MCP server. The text matches the MCP tools. `atex doctor` and `atex install` print the commands.

## [0.4.9] — 2026-12-03

### Added

- 5 progressive context gears (`ctx_gear`): incrementally reads live transcript usage and tightens `Bash`, `Read`, `Grep`, `Glob`, `Agent`, `WebFetch`, `WebSearch` and third-party `mcp__*` caps as context climbs (`1400 -> 800 -> 450 -> 280 -> 190` bytes; whole-file `Read` sliced with symbol outline and exact line numbers from Gear 0 while preserving `Edit` state).
- JIT multi-repo indexing (`jit_repo` / `@<repo>` roots): automatically indexes active git repos on `SessionStart` and high-context reads/searches under `project::<repo>/<path>` without collisions. At Gear 3+, plain `Grep` and exploratory `rg`/`grep` calls are answered directly from TexGrid with code snippets (bypass anytime with `offset=1` or `| cat`).
- Cross-tool read deduplication and shell slicing: `Read` and compound shell reads (`cd dir && cat`, `head`, `sed -n`) share one content-hashed `atex-seen.tsv` table; unchanged re-reads are denied immediately, unsliced `cat` is rewritten to `sed -n` with a symbol outline, and oversized `Read` limits are clamped.
- `atex install --lean-startup`: disables cloud-synced cowork skills/plugins (`syncClaudeAiSkills=false`, `syncClaudeAiPlugins=false`, `skillListingMaxDescChars=250`) to trim ~15K startup tokens per call while keeping local skills intact, and tunes the 1M-model default compact window to `290000`.
- `atex compact [--prune-sessions]` and automatic dead-page compaction, plus opt-in hybrid ranking (`ATEX_RANK=hybrid`).
- Standing rules. Store them once with `atex_remember` key `rules` (line 1 a one-line digest). Every session then starts with the full text, and the new `UserPromptSubmit` hook, `atex hook prompt`, adds the digest to every prompt, so tone, persona and house-language rules survive long sessions and compaction. `atex install`, `atex doctor`, `atex uninstall` and the plugin's `hooks/hooks.json` know the new hook; without the entry it adds nothing.

### Fixed

- After `/clear` or compaction a session gets its own saved state back (with touched file line counts) even when it changed folders, and never another session's state from a shared folder.
- Turns are saved per session (`sess::<session>::`), not per folder, so several sessions in one folder no longer overwrite each other's state. A new session gets an index of the folder's recent sessions instead of nothing.
- A `PreCompact` hook (`atex hook compact`) saves the turn in progress before compaction, and the compaction summary is never saved as a prompt.
- `/clear` restores the session that ran before it in the same window.
- Installs that update themselves gain new hooks on their next session start, without touching the compact windows or other settings.

## [0.4.8] — 2026-11-16

### Added

- Windows runs natively. `irm https://github.com/Amnibro/amnitex/releases/latest/download/install.ps1 | iex` installs `atex.exe` in `%USERPROFILE%\.local\bin`, adds it to your PATH and wires your AI apps, with no WSL, compiler or administrator rights. The MCP server, the Claude Code hooks and Claude Desktop (`%APPDATA%\Claude`) work on Windows. Cursor gets its MCP server and rule there but not its hooks, which run a shell script.
- macOS gets one prebuilt universal binary for Apple Silicon (macOS 11 and newer) and Intel (macOS 10.15 and newer), so the installer and the Claude Desktop extension no longer need Apple's command line tools.
- The Claude Desktop extension runs the native Helium binary directly on Windows, macOS and Linux. The Node.js wrapper, `mcpb-entry.mjs`, is gone, and so is the extension's need for Node.js.
- atex keeps itself current. Once a day, when the MCP server starts, it checks the latest release in the background and installs it only if the release's `SHA256SUMS` is signed with the AmniTeX release key built into atex (Ed25519), the binary matches its checksum, and the new binary passes `atex --selftest` on your machine. The new version runs from the next start. `atex update` installs it now, `atex update --check` reports it, and `atex update --off` or `ATEX_NO_UPDATE=1` turns the daily check off. Releases now also carry the bare `atex-linux-x64` and `atex-macos` binaries, `VERSION` and `SHA256SUMS.sig`.
- `atex release-key` and `atex release-sign` make the release signing key and sign a release on the machine that builds it; `build.sh` signs `SHA256SUMS` when the key is there.
- `helium.sync` lets `gold sync` rebuild atex and its tests with the newest Helium, repair what the new compiler rejects, and commit the result to the `helium-sync` branch only when the test suite passes.
- The installer adds `~/.local/bin` to your PATH when it is missing, which is the default on macOS. Set `ATEX_NO_MODIFY_PATH=1` to skip this.

### Changed

- On Windows, commands atex runs, such as `atex run` and the self-test's check with several processes, use Git Bash, which Claude Code on Windows already requires. Without it, `atex run` stops with a message and the self-test skips that check.
- Descriptions in every manifest now say what atex does for you: it saves context and tokens.

### Fixed

- `scripts/build-native.sh` runs Helium's bootstrap with bash, so it builds on Debian and Ubuntu, where `sh` is dash.
- A folder path such as `C:/work/project` counts as absolute, so `atex init` on Windows indexes the folder you name.

## [0.4.7] — 2026-11-09

### Added

- `atex install` gives Claude Haiku 5.5 its own compact window of 100,000 tokens in Claude Code, so it compacts at about 67K tokens. Claude Code's price table charges a Claude Haiku 5.5 request five times the base rate once its prompt passes 100,000 tokens. On a 40-module bug-fix task, three runs with the smaller window had no request above that line and cost 70% less than three runs with the 283,000 window ($0.085 against $0.284 a run), and every run passed the same 360 hidden checks. The window also applies when Claude Haiku 5.5 runs as a subagent of another model. A window you set for that model yourself is kept.
- `atex install` and `atex doctor` list every compact window in force. `atex doctor` also notes a window set in the shell it runs from.

### Changed

- The 283,000 window now lives in `autoCompactWindow` in `~/.claude/settings.json`. `CLAUDE_CODE_AUTO_COMPACT_WINDOW` overrides the windows in settings, including the ones set per model, so `atex install` removes the copy it wrote. A per-model window you set with `/autocompact` therefore applies again. A value of your own in that variable stays, and atex then leaves the windows alone. Claude Code older than 2.1.288 has no window per model and keeps the variable.
- Run `atex install` again to get this. Claude Code sessions that are already open keep the old window until you restart them.

## [0.4.6] — 2026-11-09

### Added

- The SessionStart hook now asks the assistant to group its tool calls, in every Claude Code session. Each reply re-reads the whole context, so edits, the command that checks them and the next reads go in one reply. A step that must not follow a failure, such as a commit or a push, stays behind `&&` or waits for a later reply. Set `ATEX_TIP=0` to turn this off. Run `atex install` again to get it; the plugin's `hooks/hooks.json` already has it.
- `atex run` gives its agent the same instruction.
- `atex run --check "<command>"` takes a command that exits 0 when the work is right. atex runs it after every reply that edits a file and shows the agent the result. When the agent reports the task done and the check fails, the agent gets up to two more rounds to fix it, and after that the run stops with exit code 4. `ATEX_CHECK_SECS` sets the time limit (270 seconds by default).
- `atex replay` prints `one_call_replies` and `one_call_input`: of the requests that follow tool calls, the share that follow just one, counted in requests and in input tokens.

### Changed

- `atex doctor` reports when the SessionStart hook still runs only after `/clear` and compaction, and asks for `atex install`.

### Fixed

- `atex run` now rounds its API price to the nearest cent. It used to round down.

## [0.4.5] — 2026-11-09

### Changed

- `atex run` uses the 5-minute prompt cache, so its cache writes cost 1.25× input instead of 2×. A run calls the model back to back, so the longer cache is not needed. To choose another lifetime, set `CLAUDE_CODE_PROMPT_CACHE_TTL`.

## [0.4.4] — 2026-11-09

### Added

- `atex run "<task>"` runs a task in Claude Code in small parts. It starts `claude -p` with few tools and no MCP servers, plugins or skills. Once context has grown by `--cut` tokens (40,000 by default) it asks for short notes, then starts the next part with only the task and those notes. Notes, raw logs and the result are kept on disk and in the knowledge base.

## [0.4.3] — 2026-11-09

### Added

- `atex replay` now shows what fills your context, and models cutting context during a turn and starting smaller.

### Fixed

- An unknown command now reports an error. It used to start the server and wait.

## [0.4.2] — 2026-11-09

### Changed

- `atex_where` now tells assistants to call it before reading whole files.
- The README now focuses on what ships today, and result files from removed code are gone.

## [0.4.1] — 2026-11-09

### Fixed

- The MCP server and `atex bench` reported an old version number. Tests now check both.
- The README no longer points at commands and files that were removed in v0.4.0.

## [0.4.0] — 2026-11-09

### Added

- `atex replay` reads the usage Claude Code logged in your own sessions and models what each setting would have saved, with prompt-cache prices included. It makes no model calls.
- `atex install` now sets Claude Code to compact at about 250K tokens, so context stays bounded. A value you already set is kept, and `atex install --no-compact-window` turns it off.
- A new Bash hook keeps long output on disk. The assistant sees the start, the end, and any error lines, plus the path to the full output.
- `atex uninstall` and `atex doctor` are now native commands, and `atex install` wires Cursor directly.

### Changed

- `atex install` now merges into an existing `~/.claude/settings.json`, replacing old atex hooks and keeping everything else. It used to stop and ask you to edit the file by hand when a `hooks` block existed.
- `atex doctor` reports when hooks and search use different knowledge bases. Saved turns can only be searched when they share one.
- Lookup benchmark questions now cover the native code, so lookup numbers are not comparable with v0.3.6.
- The README now shows input and cost saved separately, with prompt-cache prices included.

### Removed

- The Python engine, CLI, clients and tests. Everything runs on the native binary, and tests are now a Gold program in `tests/`.
- `atex demo` and `atex bench-cursor`, which only existed in Python.

## [0.3.6] — 2026-11-09

### Added

- `atex_where` finds which files hold something, returning file keys, line numbers, and one best line each, with a per-folder count when more files match.
- `atex_recall(key, query="...")` returns only the matching lines in one entry.
- Folders registered with `atex init <folder>` stay current: edited, new, and deleted files are picked up on each lookup without re-indexing. The check backs off on large trees, and your home folder is never registered.
- `atex bench` now reports the new route and a modeled grep route.
- More file types are indexed, including `.tsx`, `.jsx`, `.mjs`, `.cpp`, `.html`, `.css`, and `.sql`.

### Changed

- Searching for an identifier now matches the whole identifier instead of its parts. If it exists nowhere, `atex_where` says so before listing partial matches.
- Re-running `atex init` only stores files that changed.
- Deleted files no longer appear in `atex_recall` or `atex_list_keys`.

## [0.3.5] — 2026-11-09

### Fixed

- Lost writes: sessions sharing one knowledge base could silently overwrite each other. Writes now take a lock that works across processes and across the native and Python engines.
- Missed updates: changes made within the same second went unnoticed by other servers. Servers now compare the index contents.
- Stale search: after an entry was replaced, a running server could still match its old words.
- `atex_remember` no longer reports success when the write failed.
- `atex --selftest` and load failures now exit non-zero, so installers can catch them.
- The Python server now searches facts remembered in the same session, accepts every key the native server accepts, and no longer stores `manual::manual::`.
- `curl | sh` install works again; the installer no longer needs a repository checkout.

### Changed

- Native start time on a 1,276-entry knowledge base drops from about 13 ms to 2 ms.
- `atex --selftest` now checks replaced entries and 8 concurrent writers.
- Python package and server versions now match the native release.

## [0.2.1] — 2026-05-01

- Docs correction: README and `corpus_scale_results.json` now reflect the auto-sized tex-grid measurements. The 1M-token recall@1 is **100%** (was reported as 80% from the pre-auto-sizing baseline); speedup vs keyword-scan at 1M is **6075×** (was 3320×). No code changes — `auto_grid_dim()` was already in 0.2.0.

## [0.2.0] — 2026-05-01

### Added — texture-map retrieval backend

- `atex.tex_grid.TexGrid` — texture-shaped inverted index. CPU-only, numpy-optional, no extra runtime deps.
- `atex.tex_retriever.TexRetriever` — drop-in replacement for `KBRetriever` with **O(num_query_tokens)** retrieval (independent of corpus size).
- `auto_grid_dim()` — heuristic auto-sizing so the grid scales with KB size and keeps recall@1 above 95%.
- `atex demo --scenario long-session` — degradation test at rounds 2 / 5 / 50 / 500 / 2000.
- `atex demo --scenario corpus-scale` — KB-size test at 2 / 500 / 50K / 1M tokens.
- 6 new tex-grid tests covering insert, query, overflow, retriever round-trip, lazy build, dynamic add.

### Validated

- Long-session: **100% recall (3/3) at every round count**; round-1 fact recallable at round 2000 in 23 µs with tex-grid.
- Corpus-scale: tex-grid is **425× to 3320× faster** than KB-scan at 1–20K-entry scale; recall@1 95-100% with auto-sized grid.
- 37/37 tests pass on Win/Mac/Linux × py3.10/3.11/3.12.

## [0.1.1] — 2026-05-01

- Fix `pyproject.toml` URLs to point at `Amnibro/amnitex` (the actual GitHub repo); `Amnibro/atex` was a stale placeholder.
- Add `Changelog` URL to project metadata.

## [0.1.0] — 2026-05-01 (initial public release)

### Added

- `atex.kb.KnowledgeBase` — lossless byte-page key-value store with mmap reads, JSON address index, configurable page geometry (default 4096×64×4 = 1 MiB)
- `atex.retriever.KBRetriever` — keyword-overlap retrieval with additive key + text scoring
- `atex.serve` — MCP JSON-RPC 2.0 server exposing 5 tools (`atex_search`, `atex_recall`, `atex_remember`, `atex_list_keys`, `atex_stats`)
- `atex.init` — project-root walker that ingests source files into a `.atex/` directory with auto-generated `.gitignore` rules
- `atex.bootstrap` — auto-detects 6 MCP-capable clients (Claude Desktop, Claude Code, Cursor, Cline, Continue, Zed) and wires them with `[y/N]` consent + automatic backup
- `atex.seed` — 4 self-recall starter entries (`atex_overview`, `atex_faq`, `install_guide`, `clients`) auto-ingested by `atex demo`
- `atex.clients.AtexRagClient` — model-agnostic RAG client wrapping a chat callable
- `atex.clients.ollama` — stdlib-only adapter for local ollama servers with graceful HTTP/connection error wrapping
- `atex.clients.validate` — 4-step validation loop (pre-clear, remember-then-recall, rag-search-finds-fact, rag-answer-quotes-fact)
- `atex.bench` — 20-doc fixed corpus with ground-truth queries, plus `naive-substring-scan` baseline backend
- CLI: `atex {init,serve,stats,demo,bench}` subcommands
- `atex demo --model <ollama-model-name>` runs the live RAG validation loop
- 31-test pytest suite covering KB round-trip, retriever scoring, MCP 7-call round-trip, Sentinel input validation, bootstrap detect/wire/backup/dry-run, seed-ingest, paradigm audit, RAG client, validation loop, ollama probe
- GitHub Actions CI: matrix Win/Mac/Linux × py3.10/3.11/3.12, runs pytest + grep-gate + bench smoke

### Validated

- 7-call MCP JSON-RPC round-trip (initialize → tools/list → atex_stats → atex_search → atex_remember → atex_recall → atex_list_keys → shutdown)
- Sentinel input validation rejects path-traversal keys, regex-violating keys, oversize text payloads
- 4/4 live RAG validation steps pass with `qwen2.5:0.5b-instruct` (5.54 s wall time on commodity hardware)
- Bench numbers: 95% recall@1, 100% recall@3, 100% recall@5 on 20-query benchmark (beats naive substring-scan baseline at 90%/95%/95%)

### Security

- All write-surface inputs validated server-side before reaching `KnowledgeBase.add()`
- Bootstrap config writers require explicit consent and back up the prior config to `<config>.atex-backup-<unix-timestamp>` before any modification
