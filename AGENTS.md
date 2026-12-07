# Agent instructions

- Design and validate before deploying. Never apply infrastructure, incur charges, change live networking, register hosts or delete resources without explicit owner approval.
- Keep personal infrastructure separate from employer accounts and networks. No inbound home firewall ports. Start with least-privilege Tailscale policies and test nodes only.
- Never commit secrets, state, plans containing secrets, credentials, actual tenant identifiers or private inventory. Use short-lived federation where supported. Keep deployment credentials out of untrusted PR workflows.
- Verify current official pricing, region eligibility, account eligibility and all ancillary costs. Unknown cost means blocked. Budget alerts are not hard caps. Temporary credits are not the baseline.
- Independent OpenTofu state per provider/stack; encrypted remote state with locking and independent recovery. Document bootstrap and rollback.
- Pin dependencies and verify licenses before reusing external code. No runtime AI required. Do not claim mock data is live.
- Work in small PRs, with tests, documented acceptance criteria and handoff updates. No automated apply on merge. Phase 1 is documentation and offline validation only.
