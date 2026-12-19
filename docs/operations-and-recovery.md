# Operations and recovery

[Bulkhead](../README.md) / Operations

The home router sits outside the lab. The firewall, DNS, application workloads, monitoring and the control node all share one physical host. That distinction determines what remains reachable during maintenance.

## Expected failure impact

| Failure | Lab impact | Household impact |
|---|---|---|
| OPNsense VM stops | Inter-zone routing, gateway DNS, new leases and remote access interrupted | Existing household router remains available |
| Proxmox host stops | All guests and lab routing unavailable | Household clients retain their upstream path |
| Trunk or lab switch fails | External access to lab networks interrupted even if VMs keep running | Clients directly on the upstream router retain their path |
| Services VM stops | Hosted applications unavailable | None expected |
| Monitoring VM stops | Central collection interrupted, visibility reduced | None expected |
| Control node stops | Automation and coordinated checks unavailable | None expected |
| Physical disk fails | Host and guest storage may need restoration | Household routing remains independent |
| Upstream router fails | Internet and external VPN access interrupted | Household internet unavailable |

These are dependency-based expectations. The build did not deliberately induce every failure.

## Recovery sequence

This is a proposed sequence for a major outage. The original exercise covered a single guest rebuild.

1. **Identify the affected boundary.** Check household connectivity separately from the lab. If the firewall is unavailable, plan for local console access rather than depending on WireGuard.
2. **Establish recovery material.** Locate independent configuration copies, credentials and guest data before replacing storage. If their availability is unknown, preserve the existing media and assess recoverability first.
3. **Restore the physical and virtual network.** Check switch management restrictions, uplink separation, trunk tagging and the Proxmox bridge. Verify one known-good management path before enabling workloads.
4. **Bring up OPNsense.** Check interface assignments and default-deny behavior, then DHCP, DNS and routing. Validate an expected denial against a live listener before trusting the isolation policy.
5. **Restore guest services.** Recover the control node and its private dependencies. Apply guest configuration, restore application data and bring monitoring back. Record changes from a second automation run.
6. **Verify remote access and policy.** Exercise a large transfer from an external connection and repeat the [31-path checks](verification.md). Record separate results for the [upstream boundaries](network-policy.md#upstream-boundaries).

## Recovery evidence and gaps

| Area | Available evidence | Still to establish |
|---|---|---|
| Guest configuration | One VM rebuilt, subsequent path checks reported | Which application data can be restored independently |
| Repeatability | Zero changes reported on the second Ansible run | Recovery with the control node itself missing |
| Physical host | Household routing independent during maintenance | Bare-metal restoration after disk loss |
| Backup coverage | No inventory included in the build record | Off-host copies, retention and a restore exercise |
| Recovery objectives | No timed recovery record | Acceptable downtime and data-loss limits |

The next useful exercise would be restoring a guest from an independent copy in an isolated environment and recording elapsed time, restored data and policy results. An SSD upgrade addresses contention. It does not provide redundancy.
