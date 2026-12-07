# Security architecture

## Threat model and boundaries
Assume a compromised workload, cloud administrator, CI credential, edge service or management control plane. Separate each provider, home lab/DMZ, home management, personal LAN and backup storage. A cloud compromise must not grant access to another cloud or the home network. This is a design objective, not an immunity guarantee.

## Network controls
- Default deny new connections between all zones; allow only documented source identity, destination and port exceptions.
- No cloud-initiated home access, no home LAN advertisements to the experimental mesh, no shared exit node or unrestricted subnet router. Prefer individual test nodes; evaluate a separate experimental tailnet.
- Independent home firewall/VLAN boundary, Proxmox firewall and guest firewalls; cloud-native security groups and restricted egress. Do not proceed with cloud-connected home guests until local isolation is validated.
- Trusted administrative device initiates access; separate keys, MFA and scoped identities. Management access is not workload access.
- Use outbound telemetry or narrowly scoped authenticated APIs. No cloud dashboard control of the home perimeter.

## Control-plane protection
Azure Arc enrollment only for approved isolated guests after verifying local restrictions; disable remote command, SSH and arbitrary extension paths where supported. Never enroll the hypervisor, IPMI or personal devices. Verify that local enforcement survives cloud administrator compromise.

GitHub: reviewed PRs, protected branches where supported, SHA-pinned actions, scoped federation, no secrets in untrusted PRs, no cloud CI authority over home management. Home provisioning starts locally. Terraform state and recovery keys must not be exposed to workload identities.

## Recovery and containment
Separate backup writers, retention administrators and recovery identities. Verify deletion protection/immutability where available; maintain an offline recovery copy and independent local disconnect. Emergency isolation revokes affected identities, blocks traffic, pauses automation and preserves evidence.

## Acceptance tests (planned)
| Scenario | Expected |
|---|---|
| Any cloud workload to home LAN, hypervisor or IPMI | Denied |
| Home lab to protected home zones | Denied |
| Cloud workload to unrelated cloud SSH/API | Denied |
| Approved monitoring identity to explicit health endpoint | Allowed only if reviewed |
| Workload deletes protected recovery copy | Denied |
| Untrusted PR requests deployment or home access | Denied |
| Arc attempts unauthorized remote management | Denied |
| Cloud/mesh control plane unavailable | Local boundary remains enforced |

Use controlled designated targets, no broad scanning. Record positive and negative tests, assumptions and residual risk before any live deployment. Validate provider capabilities and costs rather than assuming features are available.
