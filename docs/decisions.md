# Architecture decisions

[Bulkhead](../README.md) / Decisions

The starting point was a retired laptop, one Ethernet interface, 16 GB of RAM and one mechanical disk. Each decision below identifies the compromise and the evidence available from the build.

## ADR 01 · Virtualise the firewall

**Choice.** Run OPNsense on Proxmox VE and leave the household router upstream. A separate firewall appliance would have given the lab an independent routing host at additional hardware cost.

**Consequence.** A hypervisor restart takes lab routing, gateway DNS and WireGuard down together. The household has an independent gateway. The build notes report testing the outage during maintenance.

**Revisit if** lab routing must remain available during host upgrades.

## ADR 02 · Carry the lab on a single tagged trunk

**Choice.** Use the built-in Ethernet interface and a managed switch. A USB Ethernet adapter would have separated the uplink physically but introduced another adapter and driver to maintain.

**Consequence.** Internal and upstream traffic share link capacity and a failure domain. An incorrect switch or bridge configuration can affect multiple zones. During commissioning, the bridge needed VLAN awareness enabled before the trunk behaved reliably.

**Evidence.** Bidirectional tag checks and the subsequent connection tests are recorded. There is no measured throughput ceiling. [Trunk incident](failure-modes.md#intermittent-vlan-traffic)

## ADR 03 · Use ext4 and LVM-thin

**Choice.** Keep storage simple on the single 1 TB HDD. The build prioritised a predictable memory budget and avoiding extra write overhead over the checksum and snapshot features considered with ZFS.

**Consequence.** Guest activity still competed for the same disk. Heavy writes were scheduled outside test windows. No controlled filesystem comparison was recorded, so the observed I/O delay cannot establish a performance difference between filesystems.

**First upgrade.** Replace the mechanical disk with an SSD and compare I/O delay under the same workload. Independent recovery copies would still be needed.

## ADR 04 · Preserve two gigabytes of headroom

The four guests received 12 GB in total, with 2 GB planned for Proxmox and 2 GB spare. Fixed allocations made contention easier to reason about than memory overcommit. All four guests ran during testing. The spare allocation is a planning margin, not a measured minimum. [Allocation table](architecture.md#memory-allocation)

## ADR 05 · Observe traffic without inline prevention

| Consideration | PCAP alert-only, selected | Inline IPS, considered |
|---|---|---|
| Response | Log the signature for investigation | Can drop matching traffic |
| Forwarding | Detection outside the forwarding decision | Inspection participates in forwarding |
| Main compromise | No automatic signature-based blocking | Additional dependency in the virtual forwarding path |

The build avoided potential inline compatibility issues with VirtIO and VLAN handling. The recorded signature test confirmed alert generation while traffic passed. No inline stall was reproduced.

## ADR 06 · Restrict switch administration explicitly

A dedicated management path replaced reliance on default switch behavior. During commissioning, management was reachable from unintended zones. The corrective check targeted the switch itself because an inter-zone service test would not establish management-plane isolation. [Switch incident](failure-modes.md#switch-management-reachable-from-other-zones)

## ADR 07 · Run Unbound on the firewall

Hosting DNS on OPNsense avoided another guest inside the memory budget. The trade-off is that DNS shares the firewall’s outage window. DHCP and name resolution were checked separately on each internal VLAN.

## ADR 08 · Test the policy from the source zones

Manual inspection alone missed a rule-ordering error. The private path suite exercised real listeners and correlated denials with firewall logs. The cost is maintaining probes and expectations as the network changes. [How a denial was confirmed](verification.md#when-a-denial-counts)
