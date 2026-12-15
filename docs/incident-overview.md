# Incident overview

## Executive summary

On 7 October 2026, IDC Frontier disclosed unauthorized access affecting systems supporting its IDCF Cloud service. The company subsequently confirmed that the disruption in East Japan Region 1 was caused by a ransomware attack.

In its final investigation report dated 27 October 2026, IDC Frontier said an attacker exploited a vulnerability in open-source software used by the IDCF Cloud Portal authentication system. After entering that system, the attacker used the management console to obtain unauthorized administrator privileges in the virtualization platform, then stopped and encrypted some customer virtual servers.

## Scope

The affected infrastructure was part of East Japan Region 1, specifically the tesla, henry, pascal and joule zones. IDC Frontier reported 495 affected corporate and local-government customers.

## Data and service impact

IDC Frontier reported:
- Some customer virtual servers were stopped and encrypted.
- Its investigation found no evidence that data stored inside customer virtual servers was transferred outside.
- Unauthorized queries of portal registration information affected up to 71 customer organizations.
- Up to 31 of those records included personal names or email addresses that might contain a person's name.
- Up to four customer login passwords were changed without authorization; the company said those passwords were reset and affected customers were contacted.

These statements must not be collapsed into a blanket claim that "no data was accessed." The provider distinguished customer VM data from portal registration information.

## Attribution

The final company report describes the intruder as a third party and does not publicly name a ransomware group. This repository therefore records attribution as **unknown / not publicly established**.

## Primary reference

IDC Frontier, 27 October 2026, seventh report: https://www.idcf.jp/news/topics/20261027001/
