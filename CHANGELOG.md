# Changelog

## 2026-12-25 - Public release preparation

### Fixes

- `enabled: false` still stored conversation excerpts. The root cause was that
  only `pre_llm_call` and `maybe_reflect` read the switch; `post_llm_call` never
  did. It now returns before capture.
- `state.db` was created with the process umask, commonly readable by every local
  account, although it holds conversation text. The state directory is now 0700
  and the database and its WAL sidecars 0600. Existing installs are tightened at
  the next session start.

- The test runner now also stages PyYAML. Hermes 1.0.6 no longer installs it, so
  the suite failed at collection there.

### Documentation

- Added third-party notices for code adapted from Icarus and memory-os and prompt
  phrases adapted from Hexis.
- Rewrote the README's status, compatibility and privacy sections, including the
  shared-profile limitation.
- Withheld three planning notes that described a private machine and its accounts.

### Learnings

- A kill switch has to be tested at every hook that has an effect, not only at the
  hook that injects.

## 2026-09-24 - Goal momentum follows linked Git worktrees

### Fixes

- Goal momentum inside a linked Git worktree read the enclosing checkout's
  reflog, or nothing. The root cause was that the repository walk-up accepted
  only a `.git` directory and `_last_commit_epoch` hardcoded `<root>/.git`, so
  a worktree's `.git` file was skipped. A shared `store._git_dir()` helper now
  follows the `gitdir:` line (absolute or relative) to the worktree's own
  `HEAD` and `logs/HEAD`, using read-mode `open()` only. Malformed `.git`
  files and missing targets still degrade to unknown momentum.
- The never-omit full-hook test
  `test_persisted_flagged_priorities_survive_empty_signal_full_hook` now pins
  `store._repo_root`, so its result no longer depends on how old the ambient
  checkout's reflog is. Its assertions are unchanged.

### Learnings

- A test that reads ambient git state is a time bomb: it passed or failed on
  the age of whichever checkout ran it. Hook-level tests should pin repository
  discovery; ground-truth parsing belongs in `tmp_path` fixtures.

## 2026-09-12 - Shared worker backlog repair (unreleased)

### Fixes

- Appraisal and reflection now share an atomic worker reservation. Busy calls
  return `skipped:worker_busy` or `reflect_skipped:worker_busy`, with no fresh
  injection or queued model request. Previously, timed-out callers left their
  work in the executor, allowing later requests to accumulate behind it.
- Timeout handling cancels pending work. A deadline check at worker entry also
  prevents an expired wrapper from calling the model when cancellation loses
  the race with executor startup. Already-running requests retain the worker
  until completion; their late results are unused.
- Clarified the wait setting and cancellation limits in code comments. The
  eight-second default and ten-second ceiling are unchanged.

### Learnings

- A caller timeout is not request cancellation. Admission must track the
  future through completion, and every caller sharing an executor must use
  the same gate. Event-controlled regression tests cover contention, pending
  cancellation, startup races, recovery, telemetry and reflection watermarks.
- Verification: all 14 new worker cases pass. The full suite reports 212 passed
  and one pre-existing priority-rendering failure (198 passed and the same
  failure before this repair). Nested worktree discovery selects the parent
  checkout's Git history; that separate defect still prevents a clean release
  gate. No further live-provider trial was run.

## 2026-09-11 - README aligned with the merged Phase 8 release

### Fixes

- Replaced the README's September 9 branch snapshot with the verified Phase 8
  integration baseline. Documented the repaired priority, pressure, migration and
  configuration behavior, the recorded 199-test result, and GSD's remaining
  phases. The README had retained pre-merge limitations and unmerged-work claims
  after those repairs reached main.

### Learnings

- Release documentation needs its own evidence check after integration. Keep
  tested implementation, unresolved limitations and unrun live verification
  distinct when updating a dated snapshot.

## 2026-09-11 - Non-finite integer configuration boundary

### Fixes

- Kept all five integer configuration keys fail-open for native positive and
  negative infinity. The root cause was that `int()` raises `OverflowError` for
  native infinity before configuration degradation descriptors and session
  telemetry can be created.

### Learnings

- Defensive integer coercion must catch `OverflowError` alongside `TypeError`
  and `ValueError`; doing so preserves documented defaults and finite bounds
  without retaining a rejected non-finite literal or claiming live-provider
  evidence.

## 2026-09-11 - Phase 8 review repairs

### Fixes

- Preserved persisted v5 drive authorization when legacy-shaped goal updates
  omit the newer pressure fields. The root cause was an unconditional update
  that treated absent fields as explicit clearing values.
- Normalized malformed priorities at persistence, snapshot, containment,
  rendering and retention boundaries. The root cause was inconsistent truthy
  checks that could exempt ordinary off-domain goals and bypass their cap.
- Preserved known fresh momentum as zero-day evidence through snapshot and the
  hook. The root cause was using the unknown sentinel for an observed fresh age.
- Classified non-finite legacy priorities as ordinary values at every
  coercion boundary. The root cause was omitting `OverflowError`, which let an
  infinite SQLite value suppress the complete persisted snapshot and trigger a
  containment-filter fallback.

### Learnings

- Additive schema fields need presence-aware updates, because a caller using an
  older payload shape cannot distinguish its omission from consent withdrawal.
- Priority values are a domain contract: only positive integers carry the
  never-omit exemption, including when a malformed legacy row is encountered.
- Unknown timing means the store could not establish evidence; a known moving
  goal needs explicit zero-day timing so rendering can remain grounded.
- Numeric coercion must account for non-finite values, since `int(infinity)`
  raises a distinct `OverflowError` rather than a `ValueError`.

## 2026-09-11 - Phase 8 evidence boundary and regression closure

### Features

- Added an offline regression for the established live-drive smoke command. It
  forces unavailable network preflight, verifies exit `2` with an
  `INCONCLUSIVE` result, and fails if the provider import seam is reached.
- Added the Phase 8 technical live-smoke record. It begins `UNRUN`, names the
  sole established command and preserves `0` PASS, `1` FAIL and `2`
  INCONCLUSIVE as distinct evidence states.

### Fixes

- Classified a locked schema migration as unavailable without partial mutation
  or quarantine. The root cause was treating an unavailable store as a repair
  opportunity rather than a fail-open condition.
- Kept configuration-degradation telemetry shape-only, so rejected values do
  not become a second secret-bearing data path.
- Carried persisted flagged priorities through storage, filtering and rendering
  without treating a bounded unflagged list as permission to erase them.
- Made read-time persisted timing authoritative, preventing model-supplied or
  stale reflection timing from changing fresh-versus-stalled drive output.

### Learnings

- An offline check can prove that the live lane stops before a provider import;
  it cannot establish a provider-backed PASS. Only separately authorized
  exit-0 evidence can do that.
- Fail-open handling needs consistent classification across migration, config,
  persistence and rendering. A harmless-looking fallback becomes an integrity
  bug when it silently changes or hides user state.

## 2026-09-10 - Retired planning workflow removal

### Fixes

- Removed the retired framework directories and command references. The binding
  constitution now lives at `.planning/reference/CONSTITUTION.md`; 17 engineering reference
  documents live under `.planning/reference/`. Principles I-VII are unchanged.
- Updated GSD plans, manifest, extracted content, historical classification paths,
  synchronized repository instructions and the README backlog link. Historical
  reference task lists remain evidence only; GSD phase plans govern execution.
- Kept the existing four Phase 8 plans and all imported requirements. Original
  source and classifier bytes remain in Git history; normalized copies are
  explicitly identified. Plugin source and test code are unchanged.

### Learnings

- Changing the active workflow leaves stale source paths and commands in imported
  documents, plans and receipts. Removal must update those consumers together
  while preserving engineering rules and distinguishing historical test claims.

### Verification

- Scanned all 186 tracked and task-owned files present in this worktree: no retired
  framework paths, names or commands remain. All 18 manifest documents are present
  and fully represented in extracted intel; 46 requirements and seven acceptance
  contracts remain. Principles I-VII and platform constraints are byte-identical.
- Verified 93 existing plan references. Three future summary references have
  explicit producers in the four unexecuted Phase 8 plans.
- `./scripts/test.sh`: 165 passed in 4.31s. Plugin and test source are unchanged.
  GSD recognizes seven active phases and four unexecuted Phase 8 plans. Health has
  zero errors and the same five pre-existing advisories; no new advisory remains.

## 2026-09-10 - Phase 8 planning status repair

### Fixes

- Added GSD's documented Progress table for active phases 8-14 and canonical plan-position fields. The migrated heading-only roadmap produced an empty cache phase list, while custom status prose survived the planning transition.
- Regenerated `.planning/state.json` through the official `state.planned-phase` command. Phase 8 now has four recognized, unexecuted plans and the next-step route resumes that phase. Synchronized repository status notes.

### Learnings

- A successful state setter does not necessarily publish a new cache. Verify the persisted cache against the phase inventory after the workflow transition.
- GSD 1.13.0 can report "no recognized labels" on an already-correct no-op transition. The replay preserved the correct cache; that warning alone does not prove missing labels.
- The cache's `executing` category includes `Ready to execute`; it is not proof of execution. Its "Phase 8 of 7" display combines a retained phase identifier with an active-phase count. The authoritative ledger remains zero completed plans and seven active phases.

### Verification

- Reproduced the original missing-phase/wrong-next-step cache from the pre-repair records in an isolated replay.
- Verified the canonical transition, a stable repeat transition, seven active phase entries, and four plans with zero summaries for Phase 8.
- Planning health reports zero errors. Existing filename advisories and an idle-main-worktree advisory remain; they do not authorize deleting provenance or the canonical checkout.
- Verified 54 source and phase-artifact hashes unchanged. No plugin runtime or installed GSD code changed.

## 2026-09-10 - GSD migration and legacy planning ingestion

### Features

- Prepared active GSD planning files and seven source-mapped future phases from
  18 tracked legacy planning documents. Preserved 46 functional requirements, 29 success
  criteria, 25 user stories and complete attributed source blocks.
- Preserved the previous planning state and repository instructions in a dated
  historical snapshot. Original inputs were unchanged at intake; the cleanup entry above normalizes their paths and workflow text.

### Fixes

- Reconciled phase headings/state and project configuration with the maintained
  GSD runtime. Repository instructions now agree on the active workflow.
- The external Codex GSD installation was updated from the retired package
  lineage to `@opengsd/gsd-core@1.13.0`. A separately retained local prompt repair
  distinguishes document navigation from explicit dependency cycles. It is not
  a change to Anansi runtime code or an upstream release fix.

### Learnings

- A no-update result only establishes currency for the package queried.
- A plan listing itself or its future task ledger does not create a prerequisite
  cycle. Actual dependency and locked-decision conflicts must still block.
- Schema-valid summaries can omit acceptance criteria and concrete contracts.
  Complete source-content coverage was verified before active planning changed.
- Source branch checkmarks and test counts are historical evidence, not proof
  that the integration branch implements or correctly verifies those changes.
