# Incremental refresh on v4.26.1

Base the local work on upstream/main (fa4556ad), with origin pointing to TheOneAdonis/tokscale. Track future releases through upstream and rebase the topic branch after reviewing cache changes.

## Scope and decisions

- Keep compatible snapshots visible during background loading. Show the existing loading view on cold start and let Ratatui diff normal updates. Preserve explicit redraw and terminal recovery.
- Reuse Codex JSONL parser checkpoints. Avoid repeating sample reads for stable Linux files within a process. Combine old-prefix validation and new SHA-256 computation in one pass when a file grows. Preserve exact prefix checks because unsampled rewrites followed by appends are covered by upstream correctness tests.
- Retain file discovery, parser generations, archive behavior and persisted cache format. A changed, truncated or incomplete source must remain recoverable. Leave deployment and remote publication separate.

## Verification and progress

- [x] Compare fork and release, trace TUI reload and source cache paths.
- [x] Test loading, error and refresh behavior and check terminal output.
- [x] Test unchanged, appended, rewritten and truncated files, compare warm and cold totals, measure reads.
- [x] Run workspace and frontend checks, record limitations.

Main risks are races with concurrent writes and trusting stale file metadata. Validate snapshots around reads and fall back to the existing parser when uncertain.

## Follow-up from the full local scan

Seven historical JSONL files with invalid rows caused about 226 MB of full reads per refresh. Reuse complete reads with malformed rows only in the Linux TUI process, subject to a memory budget and file identity checks. Never persist these results or resume parsing from them. Retry short reads and errors. Verify with an isolated malformed file, repair and append, then compare actual terminal refresh I/O.

## Results

- On Linux, a traced 30-second TUI cycle read JSONL content from 2 of 1,639 files on refresh (30.29 MB). The first scan read 286.54 MB. File discovery, cache decoding and aggregation still run. There were two completed loads with zero full-screen clears.
- For a 20.22 MB rollout with five appended lines, read volume dropped from 60.71 MB to 20.26 MB. The incremental and clean reports agreed after excluding processing time. An unchanged file dropped from 20 KiB of samples per refresh to zero after validation.
- Rust workspace tests with all features, formatting and strict Clippy passed. Frontend tests and type checking, version coherence, release scripts and launcher tests passed. ESLint reported 11 errors and 19 warnings in unchanged frontend files.
- Run tests with an isolated home and config directory. Some upstream TUI tests persist settings. Restored the original local settings after the first run and verified byte equality.
