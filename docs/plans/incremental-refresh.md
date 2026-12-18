# Incremental refresh on v4.26.1

Base the local work on upstream/main (fa4556ad), with origin pointing to TheOneAdonis/tokscale. Track future releases through upstream and rebase the topic branch after reviewing cache changes.

## Scope and decisions

- Keep compatible snapshots visible during background loading. Show the existing loading view on cold start and let Ratatui diff normal updates. Preserve explicit redraw and terminal recovery.
- Reuse Codex JSONL parser checkpoints. Avoid repeating sample reads for stable Linux files within a process. Combine old-prefix validation and new SHA-256 computation in one pass when a file grows. Preserve exact prefix checks because unsampled rewrites followed by appends are covered by upstream correctness tests.
- Retain file discovery, parser generations, archive behavior and persisted cache format. A changed, truncated or incomplete source must remain recoverable. Leave deployment and remote publication separate.

## Verification and progress

- [x] Compare fork and release, trace TUI reload and source cache paths.
- [ ] Test loading, error and refresh behavior and check terminal output.
- [ ] Test unchanged, appended, rewritten and truncated files, compare warm and cold totals, measure reads.
- [ ] Run workspace and frontend checks, record limitations.

Main risks are races with concurrent writes and trusting stale file metadata. Validate snapshots around reads and fall back to the existing parser when uncertain.
