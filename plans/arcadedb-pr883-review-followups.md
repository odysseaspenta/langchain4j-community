# ArcadeDB store: follow-ups to the review of #883

Status: **PR opened** (2026-11-02): langchain4j/langchain4j-community#895 from `odysseaspenta:arcadedb-review-followups` (4 commits on `main` `0f4622ea`); description in `plans/arcadedb-pr883-followups-description.md`.

langchain4j/langchain4j-community#883 was approved and merged by the maintainer (Martin7-1) on 2026-11-01
(`0b7ee502ec`) with four non-blocking comments, all verified against the merged code. A fifth note (remote ITs) was
withdrawn by the maintainer: CI ran them green.

## Shape

- One follow-up PR against `main`, from a fork branch (proposed `arcadedb-review-followups`) created from current
  `upstream/main` (`0f4622ea`, which contains the merge). One commit per comment, so each maps to a review point.
- Title (proposed): `fix(arcadedb): address review comments from #883`. No attribution.
- Only `embedding-stores/langchain4j-community-arcadedb`. The fix worktree's stack branches are obsolete (#883 was
  squash-merged).

## 1. Metadata/filter keys are not escaped in SQL identifiers (security)

- **Where:** `ArcadeDBMetadataFilterMapper.formatKey()` (`:122`) wraps `metadataPrefix + key` in backticks without
  escaping; remote `appendRemoteInsert()` (`ArcadeDBEmbeddingStore.java:409`) does the same. Embedded inserts use the
  Java API (`:639`) and are not affected.
- **Impact (reproduced on 26.10.2):** a key such as ``tenant` = 'a' OR 1 = 1 OR `tenant`` turns the filter into an
  always-true condition — all records returned; through `removeAll(Filter)` it deletes everything.
- **Fix — escape, don't reject:** ArcadeDB accepts backslash escapes inside backtick-quoted names (verified:
  ``​`x\`y`​`` matches a property named ``x`y``; `` `p\\q` `` matches `p\q`; doubling ``` `` ``` is a syntax error). One
  helper `quoteIdentifier(String)` that escapes `\` → `\\` and `` ` `` → ``\` `` and wraps in backticks, used by
  `formatKey` and the remote insert. Keys with these characters keep working instead of failing.
- **Tests:** unit test of the quoting; ITs in both modes: the maintainer's reproduction returns only the matching
  record (remote `ADAPTIVE`, embedded `PRE_FILTER` and `ADAPTIVE`), `removeAll(Filter)` with that key deletes nothing,
  and a key containing a backtick and a backslash round-trips through add, filter and remove.

## 2. Hybrid search with `minScore` can drop matching results (correctness)

- **Where:** `buildHybridSearchQuery` (`:1068`): `fusedResults = filtered ? maxResults * 10 : maxResults`.
  `vector.fuse` orders by the fused score; the store then skips rows whose vector similarity is below `minScore` and
  does not backfill. With only `maxResults` fused rows, a row that passes `minScore` but ranks below one that does
  not is lost (maintainer's 2-vector reproduction: nothing returned although one record passes).
- **Options:**
  - **A — maintainer's suggestion:** fuse `maxResults * 2` when unfiltered (as before #883). Fixes the reproduction,
    but a larger `maxResults` or more rejected rows can still lose results.
  - **B — recommended:** when `minScore > 0`, fuse every candidate (`denseCandidates + fullTextCandidates`), so every
    candidate that passes `minScore` is considered; keep `maxResults` when `minScore` is 0 (the default and the
    measured fast path). Exact for the candidates the search sees; extra cost only when `minScore` is set (remote:
    more rows over HTTP).
  - Same reasoning for the filtered post-filter case (`maxResults * 10`): with `minScore > 0`, fuse all candidates.
- **Tests:** the maintainer's reproduction as an IT in both modes (2-dim vectors, `maxResults` 1, `minScore` 0.6),
  plus a variant with a larger `maxResults`.

## 3. Minor: `continue` instead of `break` once `maxResults` is reached

- **Where:** embedded dense loop (`:687`). The `continue` existed so the loop would visit every neighbour and collect
  the RIDs for the full-scan supplement, which S5 removed; nothing else needs the remaining neighbours (the ADAPTIVE
  fallback only fires when fewer than `maxResults` matched).
- **Fix:** `break`. Covered by the existing suite.

## 4. Minor (pre-existing): remote `removeAll(Filter)` runs two full scans for logging

- **Where:** `:303-313`, `log.info` of `findAllRemote(1000).size()` before and after the delete — two extra queries
  returning up to 1000 records with embeddings, and counts capped at 1000.
- **Fix:** drop both; log the number of deleted records at debug level from the `DELETE` command's result.
- **Tests:** existing removal suites.

## Verification

- Module `verify` on 26.10.2 (default) and 26.9.1; `spotless:check`; javadoc without errors.
- No benchmark re-run: the default paths are unchanged (`minScore` 0; `break` only skips work); fix 1 changes only
  the SQL text of keys.

## After the PR

- Optionally a short reply on #883 linking the follow-up PR (the owner's decision).
- The docs page (`docs/arcadedb-store-options` in the langchain4j fork) needs no change: keys are escaped, not
  restricted.

## Implementation (2026-11-02) — branch `arcadedb-review-followups` (local, not pushed)

On upstream `main` `0f4622ea`, one commit per comment, no attribution:

| # | Commit | |
|---|---|---|
| 1 | `54df0f1b` | fix(arcadedb): escape metadata keys in SQL identifiers |
| 2 | `e9c253e3` | fix(arcadedb): do not drop hybrid matches when minScore is set (option B) |
| 3 | `846826e4` | perf(arcadedb): stop visiting neighbours once maxResults is reached |
| 4 | `a0e95747` | perf(arcadedb): drop the logging scans in remote removeAll(Filter) |

- New tests: `ArcadeDBMetadataFilterMapperTest`; key escaping (every filter strategy, both modes); hybrid `minScore`
  (the maintainer's reproduction, and a case `maxResults × 2` would also fail), both modes. Both new IT sets failed
  before their fix.
- Verified: `spotless:check` on each commit; full suite on 26.10.2 — 513 tests, 0 failures; javadoc 0 errors.

**Known, not fixed (owner's decision: only 26.10.2 must pass):** on ArcadeDB 26.9.1, `vector.neighbors` ignores an
empty `filter` allow-list and returns unfiltered neighbours (26.10.2 returns none). With 26.9.1, a remote filtered
search — and a filtered hybrid search in either mode — whose filter matches no record returns unfiltered results;
the new key-escaping IT fails there for that reason (2 remote cases). Fix if needed later: re-apply the filter's WHERE
to the returned rows.

## After the merge of #895 (2026-11-17/18)

- **`typeName` escaping** (the optional follow-up raised when #895 was merged): branch `arcadedb-typename-escaping`,
  commit `24909d01`, opened as #928, closing the summary issue #927. The type name goes through `quoteIdentifier`;
  index names are passed as string literals escaped by the new `quoteString`; the embedded builder rejects a blank
  type name. Six new ITs (both modes, every filter strategy) failed before the fix; full suite on 26.10.2: 529 tests,
  0 failures, 4 skipped.
- **ArcadeDB 26.11.1 evaluated, not adopted.** Same store code, smoke and filtered profiles on both versions
  (`results/2026-11-17-arcadedb-26.1x.x-{smoke,filtered}`): same quality, embedded dense ~27 % and hybrid ~17 % faster,
  but every remote filtered search ~20 ms slower. Probe (`results/2026-11-17-arcadedb-26.11.1-filter-subquery-regression`):
  a server-side regression; the `vector.neighbors` `filter` subquery no longer gets the `/api/v1/query` fast scan.
  Reported as ArcadeData/arcadedb#12537. The module stays on 26.10.2 until it is resolved.
- Possible store-side workaround, not done: fetch the allow-list first and pass it as a parameter (fast on both
  versions; ~12 ms + 3.5 ms at 1 % vs 32 ms).

## 26.11.1 adopted with a LET workaround (2026-11-19)

- Cause of ArcadeData/arcadedb#12537 found on the ArcadeDB side: a subquery in the projection of a `SELECT` without
  `FROM` scans on one thread since 26.11.1; a statement-level `LET` is not affected.
- #928 updated (owner's go-ahead): commits `5d1dff5f` (allow-list selected in `LET $allowed`, passed as
  `filter: $allowed.@rid`, in remote filtered dense and filtered hybrid search) and `065d3dbf` (ArcadeDB 26.11.1).
  Full suite on 26.11.1: 529 tests, 0 failures, 4 skipped. #927 updated to list the upgrade as its second open item.
- Filtered profile on 26.11.1 with `LET` (`results/2026-11-19-arcadedb-26.11.1-filtered-let`): remote filtered dense
  1/10/50 % 25.8/34.8/47.2 ms (26.10.2: 27.2/36.5/48.7; 26.11.1 inline: 48.5/57.7/71.3), remote filtered hybrid
  41.2/49.9/61.4 ms, embedded filtered hybrid 50.0/44.3/24.3 ms (26.10.2: 61.4/56.3/34.1); recall unchanged, no failed
  or empty queries. The earlier "possible store-side workaround" (rid list as a parameter) is not needed.

## ArcadeDB 26.12.1 released with the fix (2026-12-09)

- ArcadeData/arcadedb#12566 (fix for #12537) is in 26.12.1. Probe on `/api/v1/query` (appended to
  `results/2026-11-17-arcadedb-26.11.1-filter-subquery-regression/report.md`): store query 1/10/50 % inline
  19.9/27.2/38.8 ms, `LET` 19.4/27.0/38.6 ms (26.11.1: inline 40.7/49.5/65.1, `LET` 19.1/26.6/39.6). The store's
  `LET` form costs nothing on 26.12.1; no store change needed.
- Filtered profile on 26.12.1 with the #928 store (`results/2026-12-09-arcadedb-26.12.1-filtered-let`) vs 26.11.1
  `LET`, p50 ms: remote filtered dense 1/10/50 % 28.2/36.2/47.7 (25.8/34.8/47.2), remote filtered hybrid
  31.5/40.0/50.6 (41.2/49.9/61.4), embedded filtered hybrid 27.5/33.9/13.2 (50.0/44.3/24.3), embedded filtered dense
  and unfiltered dense unchanged. Recall unchanged, no failed or empty queries. The hybrid gain comes from other
  26.12.1 changes (not investigated); remote filtered dense is 0.5–2.4 ms slower.
