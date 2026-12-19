# Bulkhead

**A segmented home lab on one retired laptop**

How do you run a firewall, application services and monitoring on a laptop with one Ethernet port without taking the household offline every time you reboot?

Bulkhead keeps household devices on the existing router. A single tagged trunk carries the lab’s uplink and five internal networks to a virtual OPNsense firewall on Proxmox VE.

| Physical host | Virtual machines | Internal VLANs | Recorded policy checks |
|---|---:|---:|---:|
| 16 GB RAM · 1 TB HDD · 1 NIC | 4 | 5 | **31/31 passed** |

This is a **documentation-only case study**. The results come from the original build notes. Live configurations, Ansible inventory, playbooks, test scripts and raw logs stay outside this repository.

## One cable, two routing domains

```mermaid
flowchart TB
  Net((Internet)) --- R[Home router]
  R --- H[Household devices]
  R ---|Lab uplink| S[Managed switch]
  S --- AP[OpenWrt access point]
  subgraph Host [Retired laptop running Proxmox VE]
    B[VLAN-aware bridge] --- F[OPNsense VM]
    B --- App[Services VM]
    B --- M[Monitoring VM]
    B --- C[Control node]
  end
  S ---|Single tagged trunk| B
```

The switch carries the uplink and internal networks on distinct VLANs. The bridge preserves the tags. OPNsense routes between zones and applies policy. A lab outage interrupts lab routing, DNS and remote access. Household clients still have their own path to the router.

## How do you prove a firewall blocked a connection?

A timeout could mean the destination service was down. For a denial to count, the test also checked that the target was listening and that OPNsense logged the matching block. An early run caught a rule-ordering error.

The build notes record **13 allowed and 18 denied** directions across five internal zones and WireGuard. These are representative connection tests. They leave some questions open, including whether guest devices could reach the upstream router’s admin interface.

[Read the policy matrix](docs/network-policy.md) · [Inspect the test method](docs/verification.md)

## Three decisions worth examining

- **One NIC or a second adapter?** A tagged trunk avoided a USB adapter, at the cost of sharing a physical link and making bridge configuration critical. [Hardware decisions](docs/decisions.md)
- **Why did the VPN work for ping but stall on downloads?** The tunnel handshake succeeded. Large transfers exposed a packet-size problem that the initial check missed. [WireGuard incident](docs/failure-modes.md#wireguard-transfers-stalled)
- **What happens when the firewall host fails?** The household stays upstream, but the lab has a single point of failure. A VM rebuild was tested. Full disk-loss recovery remains unverified. [Recovery sequence](docs/operations-and-recovery.md)

## Documentation

| Document | Question it answers |
|---|---|
| [Architecture](docs/architecture.md) | Where do traffic and workloads run within 16 GB? |
| [Network policy](docs/network-policy.md) | Which zones can initiate connections? |
| [Threat model](docs/threat-model.md) | What can cross a trust boundary, and what remains unknown? |
| [Decisions](docs/decisions.md) | Which alternatives were considered and why? |
| [Build sequence](docs/build-and-test-plan.md) | What had to work before each phase could start? |
| [Verification](docs/verification.md) | What counted as a pass, a failure or an inconclusive result? |
| [Incident reports](docs/failure-modes.md) | What broke and how was each fix checked? |
| [Operations and recovery](docs/operations-and-recovery.md) | Which services fail together and how should they come back? |
