# Architecture

[Bulkhead](../README.md) / Architecture

The household router is upstream of the lab. This places the lab behind double NAT and lets the laptop be shut down independently. One managed switch connects the router uplink, an OpenWrt access point and a tagged trunk to the laptop.

## Physical and virtual boundaries

The trunk carries six VLANs. One carries the upstream network and five carry internal traffic. The names below replace live network identifiers. WireGuard adds a policy source after decryption. It has no VLAN tag of its own.

```mermaid
flowchart TB
  U[Upstream VLAN] --- FW[OPNsense]
  V[WireGuard peers] -. Decrypted traffic .-> FW
  FW --- M[MGMT]
  FW --- S[SERVERS]
  FW --- T[TRUSTED]
  FW --- I[IOT]
  FW --- G[GUEST]
  M --- Mon[Monitoring VM]
  M --- Control[Control node]
  S --- A[Services VM]
```

Lines show attachment. The [policy matrix](network-policy.md) determines permitted connection directions.

## Memory allocation

| Allocation | GB | Placement and responsibilities |
|---|---:|---|
| OPNsense VM | 4 | Routing, filtering, DHCP, Unbound DNS, WireGuard and Suricata |
| Services VM | 4 | Application workloads in SERVERS |
| Monitoring VM | 3 | Metrics and log collection from MGMT |
| Control node | 1 | Private Ansible runs and test coordination from MGMT |
| Proxmox VE host | 2 | Hypervisor, VLAN-aware Linux bridge and local storage |
| Spare | 2 | Unallocated headroom |
| **Total** | **16** | **12 GB assigned to guests** |

The build notes report that all four guests ran together during policy testing. This is a capacity allocation. Peak memory use and sustained throughput were not recorded.

## Following one packet

A trusted wireless client opens a connection to a service running on the same laptop as the firewall.

```mermaid
sequenceDiagram
    participant T as Trusted client
    participant A as Access point
    participant S as Switch
    participant B as Proxmox bridge
    participant F as OPNsense
    participant W as Services VM
    T->>A: Start connection
    A->>S: TRUSTED network
    S->>B: Tagged trunk
    B->>F: TRUSTED interface
    F->>F: Evaluate initiation policy
    F->>B: SERVERS network
    B->>W: Deliver locally
```

A local VM can receive the routed packet through the bridge. An external destination on the same server VLAN would require another traversal of the physical trunk. Traffic within a single zone may never traverse the firewall.

## Management and monitoring

The monitoring VM initiates read-only collection from management toward permitted zones. That direction allows SERVERS to reject new sessions toward MGMT. Suricata observes traffic on the parent interface in PCAP alert-only mode. Visibility depends on which traffic reaches that interface.

The control node coordinates probes from the relevant source networks. Its own management address cannot stand in for a guest or VPN client. The [verification record](verification.md) explains the checks and evidence limits.
