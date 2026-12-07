# Holocron — Secure Hybrid Multicloud Reference Architecture

A cost-aware, automated reference architecture for on-premises infrastructure and public cloud services. The project demonstrates infrastructure as code, Zero Trust networking, DevSecOps, observability, FinOps and disaster recovery.

**Status:** Design and foundation engineering. No infrastructure deployed. Target recurring cloud spend: $0, subject to verified eligibility and usage.

| Platform | Proposed role |
|---|---|
| Proxmox | On-premises compute |
| Microsoft Azure | Management, identity and serverless applications |
| AWS | Recovery automation |
| Google Cloud | Independent monitoring |
| Oracle Cloud | Standby compute |
| Cloudflare | Edge services and encrypted backup storage |

OpenTofu provisions independent stacks; cloud-init and Ansible configure guests; Docker Compose runs services. Tailscale provides restricted private access. GitHub Actions validates and orchestrates reviewed changes. Prometheus, Grafana and Restic support monitoring and recovery.

## Design priorities
- Assume breach; deny lateral movement between providers and into the home network.
- Protect home management, personal devices and backups using independent local controls.
- Rebuild explicitly owned disposable infrastructure from code and restore data separately.
- Verify ongoing free allowances and block unknown costs.
- Document architectural decisions, threat models, operational runbooks, test evidence, cost trade-offs and enterprise scaling considerations.
- Use professional, descriptive service names and neutral diagrams.

## Documentation
- [Architecture](docs/ARCHITECTURE.md)
- [Security model](docs/SECURITY.md)
- [Recovery and rebuild](docs/RECOVERY.md)
- [Roadmap](docs/ROADMAP.md)
- [Contributor and agent instructions](AGENTS.md)

This public repository contains illustrative configuration only. Real inventory, credentials, network topology and infrastructure state belong in protected storage.
