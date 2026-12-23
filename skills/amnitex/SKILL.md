---
name: amnitex
description: Lossless local byte-page memory in native Gold/Helium. Call atex_where, atex_search, and atex_recall before reading full files. If those tools are not in this session, use atex where, atex search, atex recall, and atex remember in the shell.
---

# AmniTex (Native Gold/Helium Memory)

## Mandatory Retrieval Order

Sphere helps rank related lines automatically. Verify facts against the cited source. For direct callers use `atex_where(query="callers NAME", path="repo/file.gold")` with the exact indexed Gold or Helium path. Caller line numbers use the generated .amni file. Check approximate matches before editing.

1. **At the start of a turn or when resuming context:** Read the restored atex card if one was injected. Otherwise call `atex_recall` on `conv::<project>::latest_state`. Full turns, including tool output, are `conv::<project>::turn_<n>`. Recall a turn before reading a whole file.
2. **Before reading full files:** Call `atex_where(query="...")` to find the file, then `atex_recall(key, query="...")` for just its matching lines. Use `atex_search(query="...")` or `atex_list_keys(prefix="...")` to locate exact documentation sections, architecture maps, build rules, and prior turn facts through the native Helium nonce texture LUT.
3. **When the user teaches a persistent project fact:** Call `atex_remember(key="manual::<topic>", text="...")` so it is stored losslessly in `.atex` across sessions and AI tools.
4. **When a Bash result ends in a note with a saved path:** The full output is on disk. Search that file with rg or print a range with sed -n instead of running the command again.
5. **When `atex_search` is not a tool in this session:** The MCP server loads at session start. Use the shell; the output matches the tools.

```bash
atex search "<words>"
atex where "<words>"
atex where "callers NAME" --path repo/file.gold
atex recall <key> --query "<words>"
atex recall <key> --lines a-b
atex remember <key> --text "<fact>"
atex stream [id] --sink "<rules>" --text "<chunk>" --query "<words>" --budget 257
atex keys --prefix <prefix>
```

`atex doctor` prints this list.

## Reading Results Without Loss

- Each snippet header is `--- key La-b`; `also: L.. (+n)` lists other matching lines in that entry. Fetch any of them with `atex_recall(key, lines="a-b")` instead of reading the file.
- Follow `[+N more; page=X]` with `atex_search(query, page=X)`. Set `full=true` for wider snippets, duplicate keys and the next key previews. Use `atex_where` first when locating a file and `atex_recall(key, query)` if the preview lacks the answer.
- For a literal string (identifier, error text, path), call `atex_search(query="...", exact=true)`; it returns every matching `key:Ln: line` across all stored text, paged.
- A truncated `atex_recall` ends with `rest: lines="a-b"`; pass that range to continue.

## Installing the Native Helium Binary

If the `atex` native Helium binary is not yet on `PATH`, install it in one line:

```bash
curl -fsSL https://amni-scient.com/atex-install.sh | sh
```
