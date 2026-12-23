# How much context did AmniTex save?

AmniTex returned **all 63 direct calls in 608 tokens**, down from 2,097 tokens for matching lines. That 71% saving applies to finding callers. The broader project lookup test saved 4.4% with local Sphere concepts.

Both tests used [AmniTex v0.5.0](https://github.com/Amnibro/amnitex/releases/tag/v0.5.0) and a local Qwen3.5 tokenizer. The unit is the token count of the returned text. Requests, tool definitions, model responses and later turns are outside these totals. Different tokenizers and projects will give different results.

## Finding callers

| Generated Helium file | Functions | Direct calls | Matching lines, tokens | Caller list, tokens |
| --- | ---: | ---: | ---: | ---: |
| [AmniTex](v0.5.0/amnitex-callers.txt) | 10 | 50 | 1,543 | 450 |
| [Gold](v0.5.0/gold-callers.txt) | 10 | 13 | 554 | 158 |
| **Total** | **20** | **63** | **2,097** | **608** |

For each file we ran one combined search for the ten names and one batch caller lookup. The search returned numbered source lines including definitions. AmniTex used the Helium compiler and returned each definition line plus the names and line numbers of its callers.

```text
translate L777 <- build@942 build@943
repair L795 <- build@1000
```

We checked each target and source line, counting two calls on one line twice. A Gold help string appeared in the search but contained no call. The caller list skipped it. This measures direct calls in the same file with the opening parenthesis on the same line. Inspecting arguments or surrounding expressions takes an additional read.

### Repeat the comparison

Use the [AmniTex release source](https://github.com/Amnibro/amnitex/tree/647794707e12a2ce8d446828aa0c7beea579f5d8) with the generated `atex_serve.amni` beside its Gold source. Index it in an isolated knowledge base. Check that `atex stats` reports `callers=hc` using the [compiler setup](../README.md#hybrid-lookup). With bare file names in the index, run these queries from the source folder.

```text
rg -n --no-heading '\b(snippet|scan_lines|query_terms|matching_lines|weigh_term|kb_refresh|kb_begin|save_kb_entry|search_text|file_query_text)\s*\(' atex_serve.amni
atex where "callers snippet scan_lines query_terms matching_lines weigh_term kb_refresh kb_begin save_kb_entry search_text file_query_text" --path atex_serve.gold
```

For the Gold sample we used a local development checkout. Its [captured caller list](v0.5.0/gold-callers.txt) records the exact locations in that build. A different checkout can change both counts and locations.

```text
rg -n --no-heading '\b(translate|repair|fit_local|ask_local|lock_load|lock_save|build|check|assemble|sync_fix)\s*\(' gold.amni
atex where "callers translate repair fit_local ask_local lock_load lock_save build check assemble sync_fix" --path gold.gold
```

Count each output separately with the same tokenizer and no beginning-of-sequence token. Sum the two files for each method. The difference is 1,489 tokens out of 2,097.

## Answering project questions

| Lookup mode | Hits before fallback | Reply tokens including fallback | Saved vs. hybrid off |
| --- | ---: | ---: | ---: |
| [Hybrid off](v0.5.0/hybrid-off.tsv) | 20/32 | 18,594 | Baseline |
| [Sphere with a local concept archive](v0.5.0/with-concepts.tsv) | 21/32 | 17,771 | 4.4% |
| [Sphere with the built-in projection](v0.5.0/built-in.tsv) | 21/32 | 17,720 | 4.7% |

Sphere found the Windsurf configuration path and kept the previous hits. The built-in projection used 51 fewer tokens than the optional concept archive on this set. A single extra hit accounts for much of the improvement.

Use [the measurement procedure](context.md) with [the frozen project](https://github.com/Amnibro/amnitex/tree/5ceb924255a17fa482092dfda376c0020c6f3abe) and the v0.5.0 [first set](lookup_questions.tsv) and [held-out set](lookup_heldout.tsv) in that order. Use `ATEX_HYBRID=0` for the baseline. The built-in projection works with no concept archive. The optional archive was local to the test machine.

Each test starts with `where`, then adds a targeted recall if needed. If both miss, the total includes a direct read of up to 41 lines around the answer. The test knows the expected substring when it decides to stop. To check the table, sum `tier_complete` and count true values in `tier_hit` in each linked file.

## Long sessions

A separate [replay of 26,009 requests in 20 Claude Code sessions](../README.md#what-it-saves-in-real-sessions) (`6,060M` logged input tokens, `median_start=93,006`, `median_after_compact=138,087`) compared baseline (`0.0%`), half autocompact at `145K` (`+26.6%` input saved, `−131.0%` cost saved at `2×` cache, `5,781` resets), tighter `200K` (`+2.7%` cost saved, `615` resets), just AmniTex (`+16.5%` cost saved, `418` resets), AmniTex default `290K` (`+17.7%` cost saved, `389` resets), and AmniTex plus `/clear +80K` handoff (`+53.0%` input saved, `+42.5%` cost saved, `818` resets). Run `atex replay` on your own Claude Code logs to see how your mix of tasks changes the estimate.

## Merc-ATEX constant-KV endurance stream

Tested on a Radeon RX 7800 XT with `Ternary-Bonsai-2-9B-Q2_0.gguf` (`qwen35`, 32 layers) using a fixed 257-slot Vulkan KV ring (`16.06 MB`) paired with AmniTex `ATEXKB01` byte-pages (`atex stream` / `atex_stream`):

| Milestone | Full-KV Req | Merc-ATEX KV | KV Comp | GPU tok/s | ATEX tok/s | Shifts | NaN | Base Pass | ATEX Pass |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 64k (`65,536`) | 4.00 GB | 16.06 MB | 255× | 124/s | 17.6M/s | 4 | 0 | 50.0% | 100.0% |
| 256k (`262,144`) | 16.00 GB | 16.06 MB | 1,020× | 118/s | 20.5M/s | 9 | 0 | 50.0% | 100.0% |
| 512k (`524,288`) | 32.00 GB | 16.06 MB | 2,040× | 129/s | 14.1M/s | 14 | 0 | 50.0% | 100.0% |
| 1M (`1,048,576`) | 64.00 GB | 16.06 MB | 4,080× | 127/s | 15.4M/s | 20 | 0 | 50.0% | 100.0% |
| 2M (`2,097,152`) | 128.00 GB | 16.06 MB | 8,160× | 130/s | 49.2M/s | 25 | 0 | 50.0% | 100.0% |
| 4M (`4,194,304`) | 256.00 GB | 16.06 MB | 16,320× | 129/s | 40.1M/s | 30 | 0 | 50.0% | 100.0% |

Totals: **347 planted events** (past the 257-slot ceiling), **Base 12/24 (50.0%)**, **Merc-ATEX 24/24 (100.0%)**, **0 NaNs** across 48 live generations.

**Methodology:** The full 4,194,304-token text stream (347 planted events) was ingested into lossless AmniTex byte-pages (zero `TexGrid` rebuilds). On the RX 7800 XT GPU, 512 tokens per milestone streamed through the 257-slot ring (triggering 30 live SO(2) RoPE compactions), followed by 48 live model generations (24 bare ring vs 24 Merc-ATEX recalling buried events on demand).

