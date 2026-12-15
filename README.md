# IDC Frontier (Japan) — Ransomware Incident Analysis

> Independent, source-led cybersecurity case study of the October 2026 ransomware incident affecting IDC Frontier's IDCF Cloud service.

[![Incident](https://img.shields.io/badge/incident-ransomware-critical)](#incident-summary)
[![Status](https://img.shields.io/badge/research-open--source-blue)](references/sources.md)
[![Scope](https://img.shields.io/badge/scope-defensive%20research-green)](#scope-and-ethics)

## Incident summary

IDC Frontier reported that a third party exploited a vulnerability in open-source software used by the authentication system of the IDCF Cloud Portal. The attacker then used the management console to obtain unauthorized administrator privileges in the virtualization platform. Some customer virtual servers in four zones of East Japan Region 1 were stopped and encrypted.

The company's final report (27 October 2026) states that 495 corporate and local-government customers were affected. IDC Frontier reported no evidence that data stored inside customer virtual servers was exfiltrated. Separately, unauthorized queries of portal registration information affected up to 71 customer organizations; up to 31 records included personal names or potentially identifying email addresses, and up to four customer login passwords were changed without authorization.

**Important:** This repository distinguishes the provider's confirmed findings, third-party reporting, and this project's defensive analysis. It does not attribute the incident to a named threat actor.

## Key facts

| Item | Publicly reported finding |
|---|---|
| Organization | IDC Frontier Inc. (Japan) |
| Service | IDCF Cloud |
| First disclosed | 7 October 2026 |
| Incident | Ransomware and unauthorized access |
| Affected area | East Japan Region 1: tesla, henry, pascal and joule zones |
| Customer organizations affected | 495 |
| Initial access | Vulnerability in open-source software used by portal authentication |
| Subsequent access | Unauthorized administrator privileges in virtualization platform via management console |
| Customer VM data exfiltration | Company reported no evidence found |
| Portal registration data | Unauthorized queries affecting up to 71 companies |
| Attribution | Not publicly established in the cited primary report |

## Research objectives

1. Reconstruct the incident timeline from primary disclosures.
2. Describe the publicly disclosed intrusion path without inventing missing technical details.
3. Assess availability, confidentiality and integrity impacts separately.
4. Map only supported behaviors to MITRE ATT&CK.
5. Provide defensive detection ideas and response recommendations for cloud operators and customers.
6. Maintain a traceable source list and explicit confidence labels.

## Repository map

- [Incident overview](docs/incident-overview.md)
- [Timeline](docs/timeline.md)
- [Attack-chain analysis and flow diagram](docs/attack-chain.md)
- [Impact assessment](docs/impact-assessment.md)
- [MITRE ATT&CK mapping](threat-intelligence/mitre-attack-mapping.md)
- [Threat intelligence and attribution](threat-intelligence/attribution-and-iocs.md)
- [Detection engineering overview](technical-analysis/detection-engineering.md)
- [Practical Sigma, Splunk SPL and Sentinel KQL detection pack](technical-analysis/detection-pack.md)
- [Cloud control recommendations](recommendations/cloud-security-controls.md)
- [Incident response playbook](recommendations/incident-response.md)
- [Lessons learned](docs/lessons-learned.md)
- [Sources and evidence notes](references/sources.md)
- [Research methodology](METHODOLOGY.md)

## Scope and ethics

This is defensive, educational research based on public information. No systems were scanned, accessed, or tested. No exploit code, credentials, private customer data, or unverified indicators are included. Detection examples are generic defensive hypotheses, not rules confirmed to have detected this incident.

## Evidence labels

- **Confirmed (primary):** stated in an official IDC Frontier disclosure.
- **Reported (secondary):** stated by a reputable secondary source.
- **Assessment:** reasoned defensive interpretation based on disclosed facts.
- **Unknown:** not established by the sources reviewed.

## Disclaimer

This repository is not affiliated with IDC Frontier or SoftBank. It is not a forensic report and does not claim access to victim telemetry. Facts may change if additional primary disclosures are published. Refer to [sources.md](references/sources.md) before relying on individual claims.
