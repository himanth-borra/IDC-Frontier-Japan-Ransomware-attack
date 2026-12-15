# Lessons learned

## 1. Protect the cloud control plane

Authentication and management systems can provide pathways to infrastructure-wide privileges. Separate customer identity, provider administration, orchestration, and hypervisor management wherever practical.

**Examples**
- Require phishing-resistant MFA for privileged provider administration.
- Restrict management-plane access to dedicated, monitored administrative networks.

## 2. Treat open-source dependencies as production attack surface

An open-source component in an authentication path can become a high-impact entry point.

**Examples**
- Maintain an SBOM and map components to deployed versions.
- Continuously scan internet-facing services and prioritize remediation based on exploitability and privilege reach.

## 3. Limit blast radius

The ability to move from a portal authentication system to virtualization administrator privileges represents a critical trust boundary.

**Examples**
- Use just-in-time privileged access with approval and short-lived credentials.
- Separate management planes and enforce narrowly scoped service identities.

## 4. Design backups for provider compromise

Backups should not depend entirely on the same identity plane, administrative boundary, or production environment they are meant to recover.

**Examples**
- Maintain immutable or offline copies under separately controlled credentials.
- Conduct restore tests that include loss of the primary cloud control plane.

## 5. Monitor high-impact administrative actions

Authentication anomalies matter, but so do actions performed after authentication.

**Examples**
- Alert on unusual role grants, console access, and changes to hypervisor or cluster configuration.
- Alert on bulk VM stop, snapshot deletion, disk encryption, and backup-policy changes.

## 6. Communicate impact precisely

Distinguish service interruption, encryption, unauthorized viewing/querying, and confirmed exfiltration. A finding of no evidence of exfiltration is not equivalent to no unauthorized access.
