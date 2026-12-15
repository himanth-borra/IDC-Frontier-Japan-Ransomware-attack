# MITRE ATT&CK mapping

This mapping is deliberately conservative. It maps only behavior supported by public disclosures. It is not a claim that IDC Frontier or an investigator formally attributed these ATT&CK techniques.

| Technique | ID | Mapping status | Rationale |
|---|---|---|---|
| Exploit Public-Facing Application | T1190 | Candidate / conditional | The company disclosed exploitation of a vulnerability in software used by the portal authentication system. The public report does not fully describe exposure or exploit mechanics, so validate before treating this as a definitive ATT&CK mapping. |
| Data Encrypted for Impact | T1486 | Supported | IDC Frontier stated that ransomware stopped and encrypted some customer virtual servers. |

## Not mapped due to insufficient evidence

The following should not be asserted based only on the public report:
- Valid Accounts (T1078): no public confirmation that stolen or otherwise valid credentials were used.
- External Remote Services (T1133): no confirmed remote-service technique details.
- Account Manipulation (T1098): unauthorized password changes were reported, but the report does not establish who changed them or the exact mechanism sufficiently for a confident technique mapping.
- Inhibit System Recovery (T1490): no sufficient evidence of attacker deletion or disabling of backups.
- Exfiltration Over C2 Channel (T1041): the provider reported no evidence of customer VM data exfiltration; portal-record queries were separately identified, but the transport mechanism is not publicly described.

## ATT&CK references

- T1190: https://attack.mitre.org/techniques/T1190/
- T1486: https://attack.mitre.org/techniques/T1486/
- MITRE ATT&CK: https://attack.mitre.org/

## Confidence note

ATT&CK mappings should be revised if primary technical evidence becomes available. A technique should not be added merely because it is common in ransomware incidents.
