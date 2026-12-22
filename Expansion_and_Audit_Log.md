# Expansion and Audit Log

> **Repository:** `GlobalRestitutionAlliance/turtle-island-us-tx-master-litigation`
> **Theater:** US Domestic - Domestic BW-Testing Victims
> **State:** Texas (TX)
> **Release:** v1.2.0
> **Status:** SCAFFOLD - `PENDING_LEGAL_REVIEW`

**Guardrails:** No fabricated citations, docket numbers, archival IDs, amounts,
or authenticated-evidence claims. Web/secondary material remains
`SEARCH_EXCERPT` / `PUBLIC_WEB_UNVERIFIED` until captured and hashed. No
citation is marked `VERIFIED` without a local hashed source artifact and
human/legal sign-off.

## v1.2.0 - Cuba-template alignment + audit remediation
- **Date:** 2026-12-22
- **Added:** root doc set (MANIFESTO, GOVERNANCE, Master_Armory_Manifest,
  Master_Chain_of_Custody_Log, CONTRIBUTING, SECURITY, LICENSE), .github suite
  (CODEOWNERS, PR template, 3 issue templates, integrity-verification with
  computed vector-count check, secrets-gated mirror-sync), empty agent/skill
  registries, .gitkeep for canonical dirs.
- **Remediated (owner-authorized):** m-1 CA-VEC-0003 pseudo-caption removed;
  m-2 schema-parity wording corrected; L-1 gloss/quote fixes (VA, SD, MO, MN);
  L-2 Baldwin role drift fixed; M-1 cross-repo links qualified via
  `linked_vector_repos` maps + reciprocal MN/SD link; N-1 unused source removed
  (CA-VEC-0004); N-2 blank-line normalization; N-3 count reconciliation notes;
  N-4 CA-VEC-0008 <-> VA-VEC-0002 cross-link; N-5 YAML anchors eliminated;
  L-3 .gitkeep so the dir skeleton survives clones.
- **Integrity:** manifest regenerated (4-entry index; counts computed).
- **Publication:** remote `GlobalRestitutionAlliance/turtle-island-us-tx-master-litigation` created and pushed
  on 2026-12-22 per owner direction ("replicate and follow the example the cuban
  repo sets").

## v1.1.0 - Report-derived leads ingestion
- **Date:** 2026-12-22
- **Added:** additive vectors from KQED Operation Sea-Spray feature (2025), NYT
  1977-03-09, ASM Clin. Microbiol. Rev. 2011 (Mahlen), Borden Inst. Ch. 19 -
  all via web-search excerpts (full texts not captured). 3 `PROG-CTX` entries
  added to every state repo (tagged `PROGRAM_CONTEXT`).
- **Invariant:** existing entries untouched; additive files only.

## v1.0.0 - Scaffold inception
- **Date:** 2026-12-22
- **Added:** canonical dirs; 1 PBS-sourced state vector(s);
  README; PRIMARY_PUBLIC_SOURCES; intake log; legal-accuracy checklist; CI;
  manifest. All entries `RESEARCH_QUEUE` / `PENDING_PRIMARY_SOURCE`.
