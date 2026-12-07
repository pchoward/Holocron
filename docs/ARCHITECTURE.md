# Architecture (proposed)

```mermaid
flowchart TD
  GitHub --> CI[GitHub Actions: validate / plan / approve]
  CI --> Tofu[OpenTofu]
  CI --> Ansible
  Tofu --> Home[HOTH / Proxmox]
  Tofu --> Azure
  Tofu --> AWS
  Tofu --> GCP
  Tofu --> OCI[Oracle Cloud]
  Tofu --> CF[Cloudflare]
  Ansible --> Home
  Ansible --> GCP
  Ansible --> OCI
  Home --- Mesh[Tailscale private mesh]
  GCP --- Mesh
  OCI --- Mesh
  Azure -. eligible node or supported integration .- Mesh
  AWS -. authenticated APIs .- Mesh
  CF -. authenticated origins / APIs .- Mesh
  Home --> Arc[Azure Arc: supported guests]
  Mesh --> Obs[Prometheus / Grafana]
  Obs --> Portal[Holocron dashboard]
```

## Network and recovery
Illustrative reserved ranges: Azure 10.80.0.0/16, AWS 10.81.0.0/16, GCP 10.82.0.0/16, OCI 10.83.0.0/16. Verify actual home and cloud addressing before selecting routes. Start with node-to-node connectivity, then narrowly scoped subnet routing with return routes and DNS. Serverless services are not automatically mesh members.

Start with a stateless test app on home and standby locations. Independent health checks, authenticated origins, bounded retries and manual recovery override. Test failover and failback before introducing stateful workloads. Encrypted Restic backups to independent destinations with restore tests; keep recovery keys and state recovery independent of HOTH. Free-tier storage is for small critical datasets, not entire VM images.

## Cost and security
Maintain a dated, sourced catalog of approved resource profiles, region/account eligibility, metered usage and ancillary costs. Block unknown or disallowed plans with policy checks. Monitor quotas, egress, storage and API use. Never assume a budget alert stops billing. Keep separate state and least-privilege identities per stack. Use isolated trusted runners or an approved private network connection for Proxmox. No cloud account or workload is authorized for deployment by this document.
