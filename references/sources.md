# Sources and evidence register

The official IDC Frontier disclosures are the primary sources for incident facts. Secondary reporting is provided for context only.

## Primary sources — IDC Frontier

1. **7 October 2026 — Initial notice of unauthorized access**  
   https://www.idcf.jp/news/topics/20261007001/  
   Establishes the initial service disruption and affected East Japan Region 1 scope.

2. **7 October 2026 — Second report; ransomware confirmed**  
   https://www.idcf.jp/news/topics/20261007002/  
   Confirms that the disruption was caused by a third-party ransomware attack.

3. **14 October 2026 — Fifth report; investigation progress**  
   https://www.idcf.jp/news/topics/20261014001/  
   Reports investigation findings concerning customer VM data, backup recovery, and unauthorized portal-record queries.

4. **27 October 2026 — Seventh report; investigation findings and future actions**  
   https://www.idcf.jp/news/topics/20261027001/  
   Primary source for the disclosed root cause, attack path, customer scope, data findings, and remediation plans.

## Secondary sources

5. **BleepingComputer — Ransomware attack disrupts Japan's IDCF Cloud used by government clients**  
   https://www.bleepingcomputer.com/news/security/ransomware-attack-disrupts-japans-idcf-cloud-used-by-govt-clients/  
   Contemporary reporting published 8 October 2026. Use for context; defer to official notices for final figures and conclusions.

6. **Skillthropic — IDC Frontier breach tracker**  
   https://www.skillthropic.com/breach-tracker/idc-frontier-2026-10  
   Secondary incident summary that points to the provider's final report.

## Technical references

7. **MITRE ATT&CK — Exploit Public-Facing Application (T1190)**  
   https://attack.mitre.org/techniques/T1190/

8. **MITRE ATT&CK — Data Encrypted for Impact (T1486)**  
   https://attack.mitre.org/techniques/T1486/

## Source-handling notes

- The official final report is in Japanese. The English summaries in this repository are paraphrases, not official translations.
- The official report identifies a vulnerability in open-source software used by the portal authentication system, but the reviewed report does not name the component or CVE.
- The company reported no evidence of customer VM data exfiltration, while separately confirming unauthorized queries of portal registration information.
- No incident-specific IOCs or threat actor attribution are asserted here.
- Verify links and check for later company updates before reusing this research.
