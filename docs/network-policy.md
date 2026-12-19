# Network policy

[Bulkhead](../README.md) / Network policy

The policy starts with default deny. Each row describes the source of a **new connection**. For example, TRUSTED can initiate a connection to SERVERS. A reply to that session is distinct from a new connection initiated by SERVERS toward TRUSTED.

## Initiation matrix

| Source ↓ / Destination → | MGMT | SERVERS | TRUSTED | IOT | GUEST | INTERNET |
|---|---|---|---|---|---|---|
| MGMT | — | 🟢 Allow | 🟢 Allow | 🟢 Allow | 🔴 Deny | 🟢 Allow |
| SERVERS | 🔴 Deny | — | 🔴 Deny | 🔴 Deny | 🔴 Deny | 🟢 Allow |
| TRUSTED | 🔴 Deny | 🟢 Allow | — | 🟢 Allow | 🔴 Deny | 🟢 Allow |
| IOT | 🔴 Deny | 🔴 Deny | 🔴 Deny | — | 🔴 Deny | 🟢 Allow |
| GUEST | 🔴 Deny | 🔴 Deny | 🔴 Deny | 🔴 Deny | — | 🟢 Allow |
| VPN | 🟢 Allow | 🟢 Allow | 🔴 Deny | 🔴 Deny | 🔴 Deny | 🟢 Allow |

A dash denotes an excluded same-zone pair. Five internal sources each have five destinations. VPN adds six more. **31 directions total, 13 allowed and 18 denied.** Gateway DNS and DHCP use separate interface rules. An allow indicates the documented direction for the tested service, without implying that every port is open.

## Why the directions differ

- Management initiates administration and monitoring. Servers do not need to open new sessions back into management.
- Trusted clients can use applications and control IoT devices. IoT devices cannot start sessions toward trusted clients.
- Guests and IoT devices can reach the internet. Neither source can initiate connections to other internal zones.
- Remote clients can reach lab management and services. They have no initiation path to personal, IoT or guest devices in this matrix.

## Upstream boundaries

INTERNET denotes a public destination. The home router and household devices share the upstream side of the lab, so a successful internet test cannot establish their isolation.

| Additional check | Intended result | Recorded evidence |
|---|---|---|
| GUEST → household device | Deny | Unverified |
| GUEST → home router administration | Deny | Unverified |
| IOT → household device | Deny | Unverified |
| IOT → home router administration | Deny | Unverified |

These four checks are outside the 31. A switch management check cannot establish a home router management result. A future run should record each destination independently using the [denial criteria](verification.md#when-a-denial-counts).

## Remote access

The original deployment used a publicly reachable upstream connection and forwarded WireGuard traffic to OPNsense. Only after decryption does the VPN row apply. The build tested from an external network and exercised a large HTTPS transfer after [correcting an MSS issue](failure-modes.md#wireguard-transfers-stalled). Endpoint addresses, ports and peer settings are omitted.

## Detailed build record

Pass means the original build notes recorded agreement with the expectation. The [verification record](verification.md) describes the method. There is no live status feed.

| ID | Source | Destination | Expected | Recorded result |
|---:|---|---|---|---|
| 1 | MGMT | SERVERS | Allow | Pass |
| 2 | MGMT | TRUSTED | Allow | Pass |
| 3 | MGMT | IOT | Allow | Pass |
| 4 | MGMT | GUEST | Deny | Pass |
| 5 | MGMT | INTERNET | Allow | Pass |
| 6 | SERVERS | MGMT | Deny | Pass |
| 7 | SERVERS | TRUSTED | Deny | Pass |
| 8 | SERVERS | IOT | Deny | Pass |
| 9 | SERVERS | GUEST | Deny | Pass |
| 10 | SERVERS | INTERNET | Allow | Pass |
| 11 | TRUSTED | MGMT | Deny | Pass |
| 12 | TRUSTED | SERVERS | Allow | Pass |
| 13 | TRUSTED | IOT | Allow | Pass |
| 14 | TRUSTED | GUEST | Deny | Pass |
| 15 | TRUSTED | INTERNET | Allow | Pass |
| 16 | IOT | MGMT | Deny | Pass |
| 17 | IOT | SERVERS | Deny | Pass |
| 18 | IOT | TRUSTED | Deny | Pass |
| 19 | IOT | GUEST | Deny | Pass |
| 20 | IOT | INTERNET | Allow | Pass |
| 21 | GUEST | MGMT | Deny | Pass |
| 22 | GUEST | SERVERS | Deny | Pass |
| 23 | GUEST | TRUSTED | Deny | Pass |
| 24 | GUEST | IOT | Deny | Pass |
| 25 | GUEST | INTERNET | Allow | Pass |
| 26 | VPN | MGMT | Allow | Pass |
| 27 | VPN | SERVERS | Allow | Pass |
| 28 | VPN | TRUSTED | Deny | Pass |
| 29 | VPN | IOT | Deny | Pass |
| 30 | VPN | GUEST | Deny | Pass |
| 31 | VPN | INTERNET | Allow | Pass |

| Source | Allowed | Denied | Total |
|---|---:|---:|---:|
| MGMT | 4 | 1 | 5 |
| SERVERS | 1 | 4 | 5 |
| TRUSTED | 3 | 2 | 5 |
| IOT | 1 | 4 | 5 |
| GUEST | 1 | 4 | 5 |
| VPN | 3 | 3 | 6 |
| **Total** | **13** | **18** | **31** |
