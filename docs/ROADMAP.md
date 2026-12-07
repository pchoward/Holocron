# Roadmap

- [ ] v0.1 Foundation: ADRs, threat model, free-tier research, offline CI, policy tests, example inventory, bootstrap and recovery documentation.
- [ ] v0.2 On-premises compute: isolated Proxmox test guest and local provisioning.
- [ ] v0.3 Azure: sandbox management and limited private connectivity.
- [ ] v0.4 Oracle Cloud: eligible standby compute.
- [ ] v0.5 Google Cloud: independent monitoring.
- [ ] v0.6 AWS: scoped serverless recovery automation.
- [ ] v0.7 Cloudflare: edge and independent encrypted backups.
- [ ] v0.8 Observability: Grafana, Prometheus, restricted Arc on supported guests.
- [ ] v0.9 Security and resilience: boundary tests, cost audits, backup restores, failover and rebuild drills.
- [ ] v1.0 Infrastructure management portal: authenticated read-only inventory, metrics, costs and test evidence.
- [ ] v2.0 Self-service: provisioning requests through reviewed GitHub PRs.

Every phase requires documented acceptance tests, security and cost review, rollback, and explicit approval before live deployment. No automatic applies or paid resources without authorization.
