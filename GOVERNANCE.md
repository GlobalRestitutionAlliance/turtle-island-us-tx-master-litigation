# Governance & Operational Protocol - Texas Domestic BW-Testing Vectors

## Maintainer Council

This repository is maintained under the **Global Restitution Alliance Maintainer
Council** structure (see the template baseline `latam-us-cu-cuba-master-litigation`
`GOVERNANCE.md` for the full council charter). Custodial roles for this
repository: archival discovery and vector curation; evidentiary integrity
(`VERIFICATION_KEYS/`); legal-accuracy review scheduling (Phase H).

## Registry Status (honest)

- **Autonomous agents:** 0 provisioned. Scaffold registry:
  `.antigravity/agents/agent-registry.yaml` (empty list).
- **Certified skills:** 0 provisioned. Scaffold registry:
  `.antigravity/skills/skill-registry.yaml` (empty list).
- No agent, skill, tool, or instrument is represented as active in this
  repository. Registries are populated only as real capabilities are built and
  reviewed.

## Evidentiary Standards

1. **Zero fabrication:** all vectors, citations, and identifiers must map to a
   real source. Excerpt-derived material is labeled `SEARCH_EXCERPT` and
   `PUBLIC_WEB_UNVERIFIED` until full text is captured.
2. **Double-entry crosswalk:** every claim must tie to a hashed local artifact
   or remain explicitly `PENDING_PRIMARY_SOURCE`.
3. **Cryptographic chain of custody:** all files are hashed on modification and
   verified against `VERIFICATION_KEYS/sha256_manifest.txt`; divergence fails CI.
4. **Immutability of existing entries:** base vector entries are modified only
   with explicit owner authorization and a logged remediation release.

## Branch & Review Policy (applies upon remote publication)

- Protected `main`; changes via pull request with CODEOWNERS review.
- `integrity-verification` CI must pass (manifest parity + computed vector count)
  before merge.
- Commits signed where contributor keys permit; contributor GPG signing is
  required by `CONTRIBUTING.md` for external submissions.
