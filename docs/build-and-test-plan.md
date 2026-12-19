# Build sequence

[Bulkhead](../README.md) / Build and test plan

The order separated transport problems from policy problems. A missing VLAN tag could make a connection fail before the firewall saw it. The first checks therefore established connectivity and management access before testing denials.

| Phase | Work completed | Recorded checkpoint |
|---:|---|---|
| 0 | Checked laptop Ethernet, disk, switch capabilities and upstream connectivity | Tagged frames passed in both directions and the upstream WAN address matched the observed public address |
| 1 | Installed Proxmox VE with ext4 and LVM-thin | Closing the lid left the host reachable after correcting power settings. Heavy writes exposed storage contention |
| 2 | Configured the tagged trunk, VLAN-aware bridge and management restrictions | Checked tag handling and switch administration from each zone |
| 3 | Attached OPNsense interfaces and applied gateway and firewall policy | Checked DHCP, Unbound DNS and household connectivity |
| 4 | Established source probes and live target listeners | Corrected mismatches and recorded 25 passing paths before VPN |
| 5 | Added services and monitoring workloads | Checked memory allocation with guests active and repeated the path tests |
| 6 | Enabled passive Suricata monitoring | A test signature generated an alert while traffic passed |
| 7 | Established remote access and corrected tunnel packet sizing | External transfer succeeded, six VPN directions passed and all 31 paths were checked together |
| 8 | Exercised private Ansible automation | Second run reported zero changes. One VM was rebuilt and the path suite repeated |

## Automation boundary

Initial Proxmox and OPNsense setup and switch VLAN tables were separate from guest automation. Ansible covered guest configuration, baseline hardening and repeatable service deployment. The path suite checked behavior after configuration changes.

A second run with zero changes addresses repeatability for that state. It does not demonstrate recovery from loss of the physical disk, control node or credentials.

[Hardware decisions](decisions.md) · [Incident reports](failure-modes.md) · [Verification method](verification.md) · [Recovery sequence](operations-and-recovery.md)
