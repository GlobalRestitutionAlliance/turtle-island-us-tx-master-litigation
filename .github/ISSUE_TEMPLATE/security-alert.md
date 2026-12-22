---
name: Security & Integrity Alert
about: Report repository tampering, compromised credentials, or pipeline anomalies
title: "[SECURITY-ALERT]: <Compromised Commit / Vulnerability / Anomaly>"
labels: [security, critical]
assignees: ''
---

### Incident Summary
Observed anomaly, unauthorized commit attempt, or credential compromise:

### Affected Components
- **Commit SHA / Branch:**
- **Modified Files:**
- **Observed Integrity Failure:**

### Proposed Mitigation
- [ ] Hard reset to last verified signed release tag (e.g., `v1.2.0`).
- [ ] Revoke compromised keys.
- [ ] Trigger Reversion Protocol across configured mirrors.
- [ ] Append incident notice to `Expansion_and_Audit_Log.md`.
