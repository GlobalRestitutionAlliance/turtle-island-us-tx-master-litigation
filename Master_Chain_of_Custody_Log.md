# Master Chain of Custody Log

> **Custodian:** Global Restitution Alliance Maintainer Council
> **Repository:** `GlobalRestitutionAlliance/turtle-island-us-tx-master-litigation`
> **Hash Standard:** SHA-256 (NIST FIPS 180-4)
> **Line Endings:** Strict Unix LF

---

## 1. Authentication Protocol

All files are hashed into `VERIFICATION_KEYS/sha256_manifest.txt` and CI-verified.
**Note:** `SCAFFOLD_LOGGED` below records build events, NOT evidentiary
authentication. Authentication of any vector or citation requires capture,
hashing of the primary artifact, and human/legal sign-off (playbook Phase H).

## 2. Build Ledger

| Date | Action | Scope | Authorized Actor | Audit Status |
| :--- | :--- | :--- | :--- | :--- |
| 2026-12-22 | Initial scaffold (v1.0.0) | Canonical dirs; 1 PBS-sourced state vector(s); sources CSV; manifest | Maintainer Council (build script) | `SCAFFOLD_LOGGED` |
| 2026-12-22 | Report-derived leads ingestion (v1.1.0) | Additive vectors from KQED/NYT/ASM/Ch.19 search excerpts; existing entries untouched | Maintainer Council (ingest script) | `SCAFFOLD_LOGGED` |
| 2026-12-22 | Cuba-template alignment + audit remediation (v1.2.0) | Root doc set; .github suite; registries; .gitkeep; fixes m-1, m-2, L-1, L-2, M-1, N-1..N-5; CI count check | Maintainer Council (align script) | `SCAFFOLD_LOGGED` |

*(Evidentiary authentication entries will be appended only after human
custodial sign-off.)*
