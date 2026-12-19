# Incident reports

[Bulkhead](../README.md) / Incident reports

Five problems were observed during the build. Two additional checks at the end describe risks addressed before a failure occurred. The order highlights diagnostic value rather than chronology.

## WireGuard transfers stalled

**Symptom.** An external peer completed the handshake. Pings and small control messages worked. Large HTTPS downloads stalled mid-transfer.

**Diagnosis.** The difference between small and large transfers narrowed attention to packet size. The build attributed the stalls to an MTU mismatch on the encapsulated path. The original packet captures and exact threshold are unavailable here.

**Change.** OPNsense applied TCP MSS clamping sized for the tunnel.

**Verification.** Large HTTPS transfers completed from an external network without the earlier stalls. The remote policy checks were also run.

**Lesson.** Check tunnel establishment, allowed destinations and sustained application traffic separately. A successful handshake answered only the first question.

## Intermittent VLAN traffic

**Symptom.** Tagged traffic intermittently failed to reach the OPNsense guest during trunk bring-up.

**Diagnosis and change.** The physical NIC passed bidirectional tag checks. The Proxmox Linux bridge required VLAN awareness to preserve the intended separation across guest interfaces.

**Verification.** After enabling VLAN awareness, the recorded frame check reported no dropped test frames across the five internal tags and the uplink. The notes give no sample size or duration. This was a commissioning check, not a packet-loss benchmark.

## Switch management reachable from other zones

**Symptom.** Clients outside the management zone could reach the switch administration interface.

**Change.** The switch management settings were restricted and default untagged VLAN handling was reviewed.

**Verification.** The management address was checked from each VLAN. The build notes record access only from the intended management path. [Upstream router access](network-policy.md#upstream-boundaries) is a separate open question.

## Closing the laptop lid interrupted service

**Symptom.** SSH and the Proxmox web interface disappeared after the lid closed.

**Diagnosis and change.** The host’s default systemd-logind lid behavior suspended the laptop. Both normal and docked lid-close actions were changed to ignore the event.

**Verification.** With the lid closed, SSH, the management UI and guest connectivity remained available.

## Disk activity delayed other workloads

**Symptom.** Heavy writes and VM disk activity coincided with elevated I/O delay on the shared mechanical disk.

**Mitigation.** Guest sizing remained conservative and heavy writes were moved outside peak testing windows. The host stayed responsive during the follow-up observations.

**Residual issue.** Scheduling reduced overlap but left a shared physical bottleneck. No latency measurements or SSD comparison were retained. [Storage decision](decisions.md#adr-03--use-ext4-and-lvm-thin)

## Preventative checks

| Risk considered | Action | Observation |
|---|---|---|
| NIC or driver strips VLAN tags | Checked bidirectional tagged traffic on the host and switch before relying on guest policy | Tags observed in both directions |
| Inline inspection interrupts forwarding | Selected passive Suricata mode on the parent interface | Signature alert recorded while traffic continued |

Neither check is a report of a hardware defect or an inline IPS outage.
