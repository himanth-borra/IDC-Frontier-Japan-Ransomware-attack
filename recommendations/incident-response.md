# Incident response playbook: cloud control-plane ransomware

This playbook is a general defensive template, not a reconstruction of undisclosed IDC Frontier procedures.

## 1. Prepare

- Maintain current service, identity, network, storage, and virtualization dependency maps.
- Predefine emergency contacts for cloud providers and affected customers.
- Ensure logs are centrally collected and protected from administrative deletion.
- Maintain independent backup credentials and tested recovery procedures.

## 2. Detect and triage

- Validate suspicious authentication, privilege, and management-console activity.
- Identify affected accounts, sessions, projects, regions, clusters, storage pools, and VMs.
- Determine whether the event involves availability disruption, encryption, unauthorized access, or suspected exfiltration.
- Preserve relevant logs and timestamps.

## 3. Contain

- Isolate affected management interfaces and workloads based on incident command decisions.
- Revoke suspicious sessions, tokens, and credentials.
- Disable compromised integrations and service principals where appropriate.
- Restrict cross-region management access if there is a credible risk of lateral movement.
- Avoid destructive cleanup before evidence preservation.

## 4. Eradicate

- Identify and remediate the exploited software vulnerability.
- Rebuild compromised authentication or management components from trusted sources.
- Rotate credentials and signing secrets that may have been exposed.
- Validate configurations and privileged access paths before reconnecting services.

## 5. Recover

- Restore from verified clean backups in an isolated environment.
- Validate VM images, storage, identity, network policies, and application integrity.
- Restore services in prioritized order based on business impact.
- Monitor for recurring unauthorized access and suspicious administrative operations.

## 6. Communicate

- Maintain a single incident status source.
- Distinguish confirmed facts, working hypotheses, and unknowns.
- Notify customers and regulators according to applicable contractual and legal requirements.
- Explain service impact and data findings precisely; do not equate absence of exfiltration evidence with absence of unauthorized access.

## 7. Lessons learned

Conduct a post-incident review covering initial access, privilege boundaries, blast radius, logging gaps, backup independence, recovery time, and customer communication.
