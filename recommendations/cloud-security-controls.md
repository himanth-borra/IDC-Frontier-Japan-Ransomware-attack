# Cloud security control recommendations

## Priority 1 — Identity and authentication

- Patch and continuously assess internet-facing authentication components.
- Maintain an accurate SBOM for authentication and management-plane software.
- Enforce phishing-resistant MFA for privileged users.
- Use short-lived credentials and just-in-time privilege elevation.
- Separate customer identities from provider operations identities.
- Monitor anomalous authentication, session creation, role assignment, and token use.

## Priority 2 — Management-plane isolation

- Place virtualization and orchestration management interfaces on restricted networks.
- Require privileged access workstations or hardened jump hosts.
- Enforce explicit authorization between portal, orchestration, storage, and hypervisor layers.
- Prevent a portal compromise from automatically granting broad infrastructure administrator access.
- Record administrative actions in tamper-resistant centralized logs.

## Priority 3 — Resilience and recovery

- Keep immutable or offline backups under separate administrative credentials.
- Ensure backup control planes are isolated from production identity and management systems.
- Test recovery from loss of the primary provider portal and management plane.
- Document customer-owned backup responsibilities and recovery time objectives.
- Run regular restore exercises and record measured recovery times.

## Priority 4 — Detection and response

- Alert on unusual privilege elevation and management-console access.
- Detect bulk VM stop, disk, snapshot, and backup-policy operations.
- Monitor unexpected changes to authentication software and configuration.
- Retain identity, portal, API, hypervisor, storage, and backup logs centrally.
- Establish a cloud-provider incident communication path and customer escalation process.

## Example control objectives

| Objective | Example implementation | Validation |
|---|---|---|
| Prevent single-account takeover from becoming platform-wide compromise | Phishing-resistant MFA + JIT admin | Simulate unauthorized privilege request |
| Limit blast radius | Separate management network and roles | Verify portal identity cannot directly administer hypervisors |
| Preserve recoverability | Immutable backup in separate security boundary | Restore in isolated recovery environment |
| Detect destructive control-plane activity | Central audit logs + behavioral alerts | Run approved VM/snapshot test actions |
