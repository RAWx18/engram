---
name: consistency-check
description: Full audit checklist for project memory integrity — unlabeled numbers, cross-file contradictions, duplication, template drift, plausibility smells, stale inferences, broken cross-links, conflict-register hygiene. Use when verifying or auditing a project's memory.
---

# consistency-check

Checklist for auditing one project's memory. Report findings ranked; write only to
`_status.md` (see the memory-verify agent for write rules).

## 1. Label coverage

- Every numeric value carries `[FACT|EST|ASSUMED|UNKNOWN|CONFLICT]`.
- Every `[FACT]` names a source; every `[EST]` a basis; every `[ASSUMED]` an
  inference chain.
- Precision matches label: a 5-significant-figure `[EST]` is a finding.
- Numbers have condition (normal/peak/event) and period. Undated numbers are findings.

## 2. Cross-file contradiction sweep

Compare every value that appears in more than one place:
- `00-system` scale-at-a-glance vs `06-performance` ledger (ledger is canonical).
- Inline latencies in `02-flows` vs ledger.
- Component counts in `00` inventory vs `01` diagram vs `04` topology.
- Stack versions in `00` vs mentions elsewhere.
- Timeline dates in `10-evolution` vs incident dates in `07` vs decision dates in `09`.
Also check *semantic* contradictions: a flow described as sync in `02` but async in
`01`; a store called source-of-truth in `03` but described as rebuildable cache in `07`.

## 3. Duplication vs one-home-per-fact

Any fact substantively restated (not linked) outside its owning file is a finding,
except the sanctioned `00-system` summary table.

## 4. Template drift

- All 12 skeleton files present, correctly named.
- No template sections deleted (a deleted section hides a gap — restore with `[UNKNOWN]`).
- No stray numbered files; overflow belongs in `notes/` linked from an owning file.

## 5. Plausibility smells (possible fabrication)

- Suspiciously round "industry-typical" values with weak sourcing: 99.9%, 100 ms,
  80% hit rate, 10k rps.
- Identical metric values across different projects in the repo.
- Numbers more precise than their stated source could deliver.
- Sections that read fluent and generic — template-filling prose without concrete
  nouns (no real table names, service names, versions) is the signature of invention.

## 6. Staleness

- `[ASSUMED]` entries in `_status.md` unconfirmed across 2+ sessions → escalate to
  open questions.
- Open questions answered in files but never checked off.
- Coverage map rows that no longer match reality of the files.

## 7. Link & register hygiene

- Every `[CONFLICT: see _status.md#c<N>]` has a register entry; every open register
  entry has at least one labeled statement in the files.
- Cross-file links resolve; superseded lines use correct
  `~~old~~ superseded YYYY-MM-DD` form; provenance log covers all file mtimes.

## Output format

Ranked findings: (1) integrity — unlabeled/suspicious/contradictory facts;
(2) structure — misrouted/duplicated/drifted; (3) hygiene — links, formats, log gaps.
Each finding: file, line/section, what's wrong, proposed remedy (owner applies via
memory-update; verify never edits facts).
