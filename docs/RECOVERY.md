# Rebuild and disaster recovery

Goal: reproduce explicitly managed disposable environments from version-controlled configuration while protecting data, existing infrastructure and administrative access.

## Ownership and state
Use dedicated projects/resource groups and ownership tags, independent encrypted locked state per stack, versioned state backups and documented bootstrap. Never include existing personal or employer resources in destructive plans. Protect identity, state, backups and management infrastructure from routine destruction.

## Rebuild procedure (planned)
1. Identify exact owned stack and dependencies; verify independent access and state backups.
2. Take encrypted data backups; verify a restore before any destructive action.
3. Generate and review a destroy plan; reject out-of-scope resources. Obtain explicit owner approval.
4. Destroy only the approved disposable stack.
5. Recreate from pinned OpenTofu configuration and configure with Ansible.
6. Restore application data and validate connectivity, isolation, monitoring and functional tests.
7. Record elapsed time, data loss, deviations and lessons learned.

Prefer stateless recovery first. Use separate backup destinations and recovery credentials; free-tier storage is intended for small critical datasets. Define RTO/RPO per workload and measure them in drills; no claimed targets until tested.

Git history is separate from infrastructure recovery. Rewriting public history does not remove forks, clones or caches; rotate exposed credentials regardless.
