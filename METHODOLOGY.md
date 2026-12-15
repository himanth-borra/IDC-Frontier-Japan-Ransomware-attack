# Research methodology

## Approach

This project uses a source-led method:

1. Prefer IDC Frontier's own incident notices for incident facts.
2. Use secondary reporting only for context, and label it as such.
3. Separate what the provider says it observed from what this project infers.
4. Avoid attributing the activity to a ransomware group without credible evidence.
5. Do not infer a CVE, product name, exploit primitive, malware family, infrastructure, or attacker identity when the primary disclosure does not identify it.
6. Keep detection content generic unless a public source supplies an incident-specific indicator or artifact.

## Confidence model

| Label | Meaning |
|---|---|
| High | Explicitly stated in an official incident disclosure |
| Medium | Corroborated by multiple credible secondary sources |
| Low | Single-source reporting or interpretation requiring validation |
| Unknown | Not disclosed or not established |

## Limitations

The public final report identifies a vulnerability in open-source software used by the portal authentication system but does not identify the software component, affected version, CVE, exploit payload, malware family, attacker infrastructure, or threat actor. Publicly available material reviewed for this repository does not provide a verified incident-specific IOC set.

## Responsible use

All detection examples are intended for systems an organization owns or is authorized to monitor. They are starting points and require adaptation, testing, tuning, and validation against local telemetry.
