# CONTRIBUTION PROTOCOL

## Who May Participate
- Civil rights and impact litigation counsel
- Archival researchers and historians
- Cryptographers, data engineers, and security specialists
- Affected-community representatives and descendants of exposed populations
- International and domestic law scholars

## Contribution Rules
1. **Mandatory GPG Signing:** all external commits SHOULD be cryptographically signed.
2. **Primary Source Evidentiary Standard:** evidentiary submissions MUST cite
   primary sources (NARA, DoD/Army holdings, congressional hearing records,
   certified judicial dockets). Search-excerpt or secondary-source material may
   only enter as `RESEARCH_QUEUE` leads, never as verified vectors.
3. **Continuous Hash Integrity:** all pull requests MUST pass CI verification
   against `VERIFICATION_KEYS/sha256_manifest.txt`.
4. **CODEOWNERS Review:** changes to domain directories require maintainer sign-off.
5. **No modification of existing entries** without explicit owner authorization
   and a logged remediation release.

## Submitting an Evidentiary Vector
1. Fork `https://github.com/GlobalRestitutionAlliance/turtle-island-us-tx-master-litigation`.
2. Branch: `git checkout -b vector/submission-XXXX`.
3. Add the vector to a new range file under `.antigravity/knowledge/vector-index/`
   (additive; do not edit existing entries).
4. Update `VERIFICATION_KEYS/sha256_manifest.txt`.
5. Sign: `git commit -S -m "feat: submit vector XXXX - [Description]"`.
6. Open a pull request using the `vector-submission` template.

## Security Reporting
Follow [`SECURITY.md`](SECURITY.md) immediately for any integrity breach.
