# Proposed architecture

```mermaid
flowchart TD
  Repo[GitHub: desired configuration] --> CI[Reviewed cloud deployment pipelines]
  CI --> Azure[Azure]
  CI --> AWS[AWS]
  CI --> GCP[Google Cloud]
  CI --> OCI[Oracle Cloud]
  CI --> Edge[Cloudflare]
  Admin[Trusted administration device] --> Access[Default-deny private access]
  Access --> Azure
  Access --> GCP
  Access --> OCI
  Admin --> Local[Locally initiated deployment]
  Local --> Lab[Isolated Proxmox lab guests]
  Lab --> Telemetry[Outbound scoped telemetry]
  Azure --> Telemetry
  GCP --> Telemetry
  OCI --> Telemetry
  Telemetry --> Portal[Read-only infrastructure portal]
  subgraph Protected home zones
    Mgmt[Hypervisor and IPMI]
    LAN[Personal LAN]
    Backup[Recovery storage]
  end
  Local --> Mgmt
```

Arrows describe intended control or data flows, not unrestricted network routes. Cloud environments are independent security zones. Serverless workloads are not automatically private mesh members. No cloud workload has a home route by default.

## Implementation
OpenTofu creates resources; cloud-init and Ansible configure guests; Docker Compose deploys workloads. Independent state and identities per provider and responsibility. Separate home provisioning from cloud CI. Start with individual test nodes, not site-wide subnet routing. Validate address overlap, firewall and VLAN capabilities before any networking changes.

## Resilience and cost
Start with stateless failover and authenticated health checks, then independently protected encrypted data backups. Use approved free-tier profiles backed by dated official sources, usage monitoring and deny-by-default cost policy. No guarantees of zero billing. Dashboard access is read-only initially.

## Professional evidence
Maintain architecture decision records, threat model, cost catalog, deployment and incident runbooks, test results and enterprise scaling trade-offs. Distinguish proposed designs from validated capabilities.
