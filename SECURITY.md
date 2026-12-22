# SECURITY POLICY & REVERSION PROTOCOL

## Threat Model & Defensive Posture
Zero-trust model protecting evidentiary integrity against unauthorized
alteration, silent corruption, or centralized takedown.

## Reporting a Security Vulnerability or Breach
1. **Do not create a public issue.**
2. Submit via GitHub Private Vulnerability Reporting / Security Advisories.
3. For CI alert notifications use the `[SECURITY-ALERT]` issue template.

## Reversion Protocol
If a malicious or corrupted commit reaches `main`:
1. Identify the last verified milestone: `git tag --list "v*" --sort=-v:refname | head -n 1`
2. Verify the tag signature where present: `git tag -v <tag>`
3. Local hard reset to the verified tag.
4. Synchronize force-reset across configured mirrors (secrets-gated `mirror-sync`).
5. Publish a public audit incident notice documenting the reverted commit hash
   and restored state, and append it to `Expansion_and_Audit_Log.md`.
