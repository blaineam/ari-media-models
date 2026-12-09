# Security Audit

- **Last audit:** 2026-12-09 (AI-assisted, Claude, iterative loop)
- **Audited commit:** 4714f027210610225d47961fef21bccf8e82039d
- **Result:** owner action pending
- **Method:** see AUDIT-PROMPT.md template (checklist + fix-until-clean loop)

Secrets history (gitleaks, 2 commits): clean. No CI workflows and no dependency manifests (Dependabot not applicable).

## Findings fixed
| # | Severity | Area | Summary | Fix commit |
|---|----------|------|---------|------------|
| 1 | Medium | Deserialization | convert.py loaded checkpoints with torch.load(weights_only=False), so a tampered .pth would run arbitrary code during conversion; now weights_only=True | 1b1de15 |
| 2 | Info | Repo hygiene | No SECURITY.md; added one | 1b1de15 |

## Accepted risks (do not re-raise)
- None.

## Owner action required
- The Core ML models are served from this repo's release assets and downloaded by Ari Helper. Ensure the app pins a SHA-256 for each asset and verifies it before loading (not checked here; app repo). I did not download the release assets to compute hashes.

## History
| Date | Commit | Passes | Result |
|------|--------|--------|--------|
| 2026-12-09 | 4714f02 | 2 | owner action pending |
