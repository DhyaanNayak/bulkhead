# Threat model

[Bulkhead](../README.md) / Threat model

The lab hosts experimental services beside a management network. The design aims to limit which new connections a compromised device can initiate and keep household internet independent of lab maintenance.

## Assets and trust boundaries

The highest-impact assets are the hypervisor, firewall administration, switch management, control node credentials and remote access keys. The five internal zones meet at OPNsense. The hypervisor and switch sit underneath that separation. The upstream household LAN is a separate boundary with incomplete test coverage.

| Scenario | What could go wrong | Recorded design control | Remaining risk |
|---|---|---|---|
| Compromised IoT device | Reach a workstation or management service | IOT initiation denied to all four other internal zones | Internet egress and communication inside IOT remain possible |
| Untrusted visitor | Reach private devices or administrative interfaces | GUEST denied to other internal zones, switch access restricted | Household LAN, router administration and guest-to-guest isolation require separate checks |
| Compromised service | Initiate a connection to the control node | SERVERS denied toward MGMT, monitoring initiated from MGMT | A permitted session or shared hypervisor remains a dependency |
| Lost VPN client | Reach management resources remotely | VPN limited to MGMT, SERVERS and internet in the matrix | A valid peer retains significant access until revoked. Revocation testing is undocumented |
| Compromised management host | Change infrastructure or reach workloads | Dedicated management zone and restricted switch management | Multiple privileged systems share one zone |
| Firewall or host outage | Lose routing and DNS | Household clients stay on the upstream router | Lab services have no documented failover |
| Disk failure | Lose guest storage or local configuration | Guest configuration was automated and a VM rebuild was exercised | Availability of independent backups and full restoration remains unknown |

## What the matrix cannot establish

**Upstream access.** Public internet reachability tells us nothing conclusive about access to household devices or router administration. Both are outside the 31-path record. The intended boundary is to exclude both from guest and IoT access. The [separate verification checklist](network-policy.md#upstream-boundaries) identifies what still needs evidence.

**Same-zone access.** There is no recorded demonstration of client isolation within a VLAN. Wireless client isolation and lateral movement within MGMT require separate assessment.

**Shared infrastructure.** A host compromise, switch misconfiguration or physical access to the laptop can undermine several zones at once. No claim of physical tamper resistance or hypervisor containment is made.

**Coverage.** The records do not specify a complete protocol, port or IPv6 test matrix. A tested listener establishes reachability for that probe only. Passive alerts provide visibility without preventing a connection.

[Failure impact and recovery](operations-and-recovery.md) · [Verification evidence](verification.md)
