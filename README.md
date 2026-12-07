# Project Holocron

**Build anywhere. Connect everything. Automate everything possible.**

A personal hybrid multicloud platform with a target of zero recurring cloud expenditure (not a guarantee). Design-stage only; no infrastructure is deployed.

| Site | Platform | Purpose |
|---|---|---|
| HOTH | Proxmox | Primary compute, containers, local storage |
| CORUSCANT | Azure | Arc management, identity, serverless applications |
| TATOOINE | AWS | Serverless recovery automation |
| NABOO | Google Cloud | Independent monitoring |
| ENDOR | Oracle Cloud | Standby compute, subject to capacity |
| BESPIN | Cloudflare | Edge routing and encrypted backup storage |

OpenTofu provisions resources; cloud-init bootstraps guests; Ansible configures them; Docker Compose runs services. Tailscale connects eligible nodes; authenticated APIs connect serverless workloads. GitHub Actions orchestrates approved changes. Prometheus and Grafana provide observability; Restic protects data; a custom Holocron dashboard integrates inventory, connectivity, costs and recovery status.

See [architecture](docs/ARCHITECTURE.md), [roadmap](docs/ROADMAP.md), and [agent instructions](AGENTS.md).

Public repository: use illustrative configuration only; keep real inventory, network details, state and secrets outside Git.
