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

## Review fixes

Limit this follow-up to regressions introduced by the local branch. Keep upstream frontend and page-loading behavior unchanged.

- [x] Revalidate recent Linux rollouts until their ctime is safely outside the filesystem timestamp tick. Cover rapid equal-length updates for sampled and malformed files.
- [x] Retry a growing checkpoint once if the file advances during validation. Verify the full prefix and recompute the suffix from the original state. Preserve the conservative fallback for rewrites, truncation and partial records.
- [x] Bound partial reads by retained bytes, discard parser-only state, remove deleted paths and avoid copying large results under the cache lock.
- [x] Repaint after background completion without clearing the screen. Simulate a lost terminal frame and compare the recovered content.
- [x] Run isolated Rust workspace tests, format and lint checks, frontend tests and a terminal smoke test. Watch for incorrect totals under concurrent writes, stale snapshots and unnecessary reads on settled logs.

### Review verification

- Linux only admits newly checked samples and partial reports after ctime has aged two seconds. The isolated comparison harness detected all 100 rapid equal-size rewrites on each of tmpfs and ext4, even with identical timestamps. The partial-report payload budget is 32 MiB across at most 128 files, excluding transient parsing memory.
- An 8.4 MB synthetic rollout with a second append 5 ms after open returned the same four messages and report as a fresh scan. Process read counts without pricing files were 8.44 MB for one append and 16.87 MB for the race. A second concurrent change can still require full parsing.
- A light-mode PTY completed cold load and automatic refresh with no erase-screen sequence. A simulated blank frame with stray text recovered fully. Full repaints increase terminal output at refresh completion.
- All-feature Rust tests, format, strict Clippy, launcher checks, frontend tests and type checking, release script tests and version checks passed in isolated homes. Unrelated upstream frontend ESLint findings remain out of scope.
