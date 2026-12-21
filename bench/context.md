# Comparing retrieval tokens

Work from one frozen source tree. Use a separate empty working directory outside the indexed project for the knowledge base and intermediate files. The files contain source excerpts. Keep them private.

Use Gold to build `bench/measure.gold` and compile its generated Helium with the same compiler used for AmniTex. Set `M` to that executable, `W` to the working directory and `MODEL` to a local Qwen3.5 GGUF. Run the following commands from the root of the source snapshot.

```text
atex init . --atex-dir "$W/kb"
cat bench/lookup_questions.tsv bench/lookup_heldout.tsv > "$W/questions"
ATEX_BENCH_TEXT=1 atex bench "$W/questions" --atex-dir "$W/kb" > "$W/results"
"$M" "$W/results" - requests "$W/requests"
atex serve --atex-dir "$W/kb" < "$W/requests" > "$W/replies"
"$M" "$W/results" "$W/replies" emit "$W/inputs"
llama-tokenize --offline --no-bos --ids -m "$MODEL" -f "$W/inputs" > "$W/ids"
"$M" "$W/results" "$W/replies" report "$W/ids" > "$W/counts.tsv"
```

Use trusted local inputs. The helper verifies each answer appears in its source window and that the returned lines match it up to the terminal newline. It separates response bodies with the tokenizer's single end-of-text token and excludes the separators. It rejects ambiguous boundaries. The unique file column counts each full source only once.

Sum each numeric column. Direct reads use up to 20 lines on each side of the first answer. The grep baseline uses the benchmark's rarest matching term. The tiered route starts with `where` and adds one query recall if needed. Each complete route adds the direct window for any remaining miss. The stop check knows the expected substring, so this measures a controlled retrieval scenario. It excludes request wrappers, model responses and subsequent conversations. The raw token counts and the replay estimates answer different questions.
