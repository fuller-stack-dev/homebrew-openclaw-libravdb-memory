# Changelog

## v1.9.37-beta.6 — 2026-12-17

[Release and downloads](https://github.com/xDarkicex/homebrew-openclaw-libravdb-memory/releases/tag/v1.9.37-beta.6)

### Added

- **Memory queries with source evidence.** Trusted single-tenant deployments can opt in to queries over explicitly allowed collections. Clients can ask when something happened, compare events, calculate durations, or inspect earlier versions of a record.
- **Next-turn recall.** The daemon uses recent conversation turns and graph relationships to suggest relevant passages. It checks those suggestions against the next query and current source records before using them.
- **Compaction coverage.** Clients can see which source turns a compacted session summary covers.

### Fixed

- **Session recovery.** Retries and restarts now preserve the last confirmed message position, including tool messages, skipped diary entries, and duplicates. This prevents replay from losing track of where ingestion stopped.
- **Compaction retries.** Preserve source evidence, guidance, and the session’s token count when compaction is retried. A pass that makes no progress no longer counts as successful compaction.
- **Recall accuracy.** Exclude legacy dream prompts from conversation recall and query evidence. Keep questions out of extracted statements and prevent session excerpts from becoming standing instructions.
- **Tenant isolation.** Separate graph state across tenants and serialize access to shared classifier workspaces to prevent concurrent requests from interfering with one another.
- **Large catalogs.** Recover column names when stored offsets wrap past 64 KiB during a catalog rebuild. This fix comes from [LibraVDB #50](https://github.com/xDarkicex/libravdb/pull/50).
- **Windows builds.** Verify the ONNX Runtime and llama.cpp downloads and extract them with PowerShell so release builds work without a separate `unzip` executable.

### Performance and resource use

- Limit memory used by binary reranking and recall caches. Skip unnecessary graph and recall-index rebuilds when the underlying data has not changed.
- Release idle tenant engines and their causal memory pools. Bound background work so maintenance competes less with foreground requests.

### Dependencies

- LibraVDB v1.6.50
- Cognitive Engine v0.2.44
- LibraVDB contracts v2.0.31
