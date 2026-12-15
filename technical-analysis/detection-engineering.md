# Detection engineering

These are generic defensive detection ideas derived from the publicly described attack path. They are not incident-specific rules and were not confirmed to have detected the IDC Frontier activity. Adapt field names and thresholds to local telemetry.

## 1. Authentication anomaly followed by privileged console activity

**Objective:** identify a suspicious authentication event followed by a high-privilege management action from the same identity, source, or session.

### Generic Splunk SPL starting point

```spl
(index=identity OR index=cloud_audit)
| eval actor=coalesce(user, username, principal), src=coalesce(src_ip, source_ip, ip)
| stats earliest(_time) as first_seen latest(_time) as last_seen
        values(action) as actions values(event_type) as event_types
        values(src) as source_ips by actor
| where mvcount(actions) > 1
```

This is a hunting scaffold, not a production alert. Normalize your audit schema and correlate events within a bounded time window before deployment.

## 2. Unexpected privilege assignment

**Objective:** detect role or privilege changes affecting cloud, virtualization, identity, or management-plane administrators.

### Generic Microsoft Sentinel KQL starting point

```kusto
CloudAuditEvents
| where TimeGenerated > ago(24h)
| where Action has_any ("Add role", "Assign role", "Grant admin", "Privilege")
| project TimeGenerated, Account, Action, TargetResource, IPAddress, Result
| order by TimeGenerated desc
```

Replace the illustrative table and field names with those available in your connected data sources. Confirm event semantics before alerting.

## 3. Mass virtual-machine disruption

**Objective:** identify unusual bursts of VM stop, delete, disk modification, encryption-related, or snapshot operations.

### Generic Sigma-style logic (pseudocode)

```yaml
title: Unusual Burst Of Virtual Machine Destructive Actions
status: experimental
description: Hunt for a burst of destructive VM or storage administration events.
logsource:
  category: cloud
detection:
  selection:
    action:
      - virtual_machine.stop
      - virtual_machine.delete
      - snapshot.delete
      - disk.modify
  condition: selection
falsepositives:
  - Approved maintenance
  - Disaster recovery exercises
level: high
```

This is intentionally vendor-neutral pseudocode. Map action names to the actual provider audit schema before using it as a Sigma rule.

## 4. Backup tampering

Monitor for:
- Backup policy deletion or modification.
- Snapshot deletion at unusual volume.
- Retention reduction.
- Backup job failures across multiple workloads.
- Changes to backup credentials or vault access policies.

## Validation checklist

- Confirm audit logs are enabled and retained outside the production control plane.
- Test with benign simulations in a lab.
- Add allowlists for approved maintenance windows and automation identities.
- Correlate identity, control-plane, hypervisor, storage, and backup telemetry.
- Measure alert precision and document expected false positives.
- Ensure alerts route to an actively monitored incident queue.
