# Contributor and coding-agent instructions

- Use professional, descriptive naming. Holocron is the project name; avoid franchise-themed service names and UI.
- Follow docs/SECURITY.md and docs/RECOVERY.md. Treat every cloud as potentially compromised; no cloud-initiated home access, unrestricted subnet advertisements or shared privileged identity.
- Never apply infrastructure, register hosts, change live networking, incur charges or destroy resources without explicit owner approval. No inbound home firewall ports.
- Keep personal infrastructure separate from employer environments.
- Verify official pricing, region/account eligibility and ancillary costs; block unknown costs. Budget alerts are not hard caps. Do not rely on temporary credits.
- Never commit secrets, sensitive plans, state or real inventory. Prefer short-lived federation, scoped identities and isolated deployment jobs. Untrusted PRs receive no credentials or access to home runners.
- Separate state by stack; encrypt, lock and protect it with independent recovery. Only destroy explicitly owned disposable resources after reviewing the plan and verifying backups.
- Pin dependencies and verify licenses. No runtime AI requirement. Distinguish illustrative, tested and deployed capabilities.
- Work in reviewed PRs with acceptance tests, ADRs, limitations and HANDOFF.md. No automatic apply on merge. Phase 1 is documentation and offline validation only.
