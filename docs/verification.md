# Verification record

[Bulkhead](../README.md) / Verification

The original build used a private path-test suite coordinated from the control node. This document preserves its method and reported outcomes. The original raw logs, timestamps and automation are unavailable in this repository. No new live tests were performed for this publication.

## Results by stage

| Check | Outcome in the build notes | What the check establishes |
|---|---|---|
| Before VPN | 25/25 passed after corrections | Five internal sources matched their expected directions |
| Remote access | 6/6 VPN directions passed | Remote source matched the VPN row |
| Final combined run | **31/31 passed** | **13 allows and 18 denials** matched the matrix |
| Switch administration | Reachable only through the designated management path | Switch management restriction across the tested VLANs |
| Suricata | Test signature generated an alert while traffic continued | One observed detection in passive mode |
| WireGuard | Large external HTTPS transfers completed after the fix | Tunnel carried the tested application traffic |
| Ansible | Second execution reported zero changes | Repeat run on the tested configuration |
| VM recovery | One VM rebuilt and path tests repeated | A limited rebuild exercise |

The final 31 include the 25 internal-source checks and six VPN checks. The totals describe coverage, not independent repetitions.

## When a denial counts

```mermaid
flowchart TD
  A[Expected denial] --> B{Target listening?}
  B -->|No or unknown| X[Inconclusive]
  B -->|Yes| C[Attempt connection from source zone]
  C --> D{Connection established?}
  D -->|Yes| E[Policy mismatch]
  D -->|No| F{Matching firewall block logged?}
  F -->|No| X
  F -->|Yes| G[Denial confirmed]
```

For an expected allow, the source must connect to the intended service. For a denial, a failed connection alone could reflect an absent listener, a routing problem or a host firewall. The documented method checks the listener first and correlates the failed attempt with an OPNsense denial.

## Reading two rows together

| Test | Expected behavior | Build record |
|---|---|---|
| 12 · TRUSTED → SERVERS | A trusted client can open a session to a service | Pass |
| 7 · SERVERS → TRUSTED | A server cannot initiate a new session to that client zone | Pass |

These entries are summaries from the [original matrix](network-policy.md#detailed-build-record). No packet captures or log lines have been reconstructed. The initial suite identified a rule-ordering problem. The notes do not identify the specific affected row.

## Limits and future evidence

The records omit the full port list, per-probe timestamps, raw listener output and matching log identifiers. A future verification record should capture the run date, rule revision, source zone, destination role, protocol, listener check, expected action, observed outcome and redacted log reference. Keep any inconclusive check separate from passes.

The [four upstream checks](network-policy.md#upstream-boundaries) and [full-host recovery](operations-and-recovery.md) remain open.
