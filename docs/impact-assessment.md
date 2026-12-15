# Impact assessment

## Impact dimensions

| Dimension | Finding | Assessment |
|---|---|---|
| Availability | Some VMs in four East Japan Region 1 zones stopped and could not be restarted normally. | High operational impact for affected customers |
| Integrity | Virtual servers were encrypted; unauthorized password changes were reported for up to four customer accounts. | Confirmed integrity / control-plane impact |
| Confidentiality — customer VM data | IDC Frontier reported no evidence of data exfiltration from customer VMs. | No evidence found in the provider's investigation |
| Confidentiality — portal records | Registration information for up to 71 companies was queried without authorization. | Confirmed unauthorized access/query |
| Downstream dependency | Customers and organizations relying on hosted systems experienced service interruption. | Third-party / concentration risk |

## Quantitative facts disclosed by IDC Frontier

- 495 corporate and local-government customers affected.
- Four affected zones: tesla, henry, pascal and joule.
- Up to 71 companies' portal registration records queried.
- Up to 31 records included personal names or potentially identifying email addresses.
- Up to four customer login passwords changed without authorization.
- Backup data for 206 customers was reported as retrievable by 20 October.

## Interpretation

The incident is primarily a major availability and control-plane security event. The public investigation did not find evidence that customer VM data was exfiltrated, but portal registration data was queried without authorization. These distinct data sets and findings should be reported separately.

## Customer-side considerations

Customers using a cloud provider should assess:
- Whether their service had a dependency on the affected region or zones.
- Whether they maintained independent backups outside the provider's affected control plane.
- Whether their own identity credentials, API keys, and integrations require rotation.
- Whether downstream applications, email systems, websites, or public services experienced outages.
- Whether their contractual notification and business-continuity obligations were triggered.
