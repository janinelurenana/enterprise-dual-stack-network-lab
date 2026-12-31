# Phase 8: FortiGate HA and perimeter

## Goal
Redundant internet edge.

## Design
Active-passive cluster, heartbeats on port4 and port5, `port2` monitored, reserved management on `port1`, static WAN `192.168.122.126`, NAT for IPv4. IPv6 policies share `config firewall policy` (7.0.9 has no `policy6`). No IPv6 upstream exists.

## Configuration
[HQ-FGT-01](../configs/HQ-FGT-01.txt), [HQ-FGT-02](../configs/HQ-FGT-02.txt)

## Verification
`get system ha status`, `diagnose sys ha checksum cluster`, `show firewall policy`

## Notes
HQ-FGT-02 `port1` had kept HTTPS; fixed (TS-027). HA member settings do not sync, so check each unit.

## Evidence
HQ cluster: HA roles:

![HQ cluster: HA roles](../screenshots/phase-10/10.1-hq-fgt-ha-status.png)

HQ cluster: configuration in sync:

![HQ cluster: configuration in sync](../screenshots/phase-10/10.1-hq-fgt-ha-checksum.png)

HQ-FGT-01: routing table:

![HQ-FGT-01: routing table](../screenshots/phase-10/10.1-hq-fgt-routes.png)

HQ-FGT-01: client session with source NAT:

![HQ-FGT-01: client session with source NAT](../screenshots/phase-10/10.2-hq-fgt-session-nat.png)

FortiGate: login refused from a non-trusted host:

![FortiGate: login refused from a non-trusted host](../screenshots/phase-10/10.5-fgt-trusthost-denied.png)

FortiGate: admin trusted hosts:

![FortiGate: admin trusted hosts](../screenshots/phase-10/10.5-fgt-trusthost-config.png)

HA state before the failover tests:

![HA state before the failover tests](../screenshots/phase-10/10.6-6-ha-before.png)

Ping during monitored-port failover:

![Ping during monitored-port failover](../screenshots/phase-10/10.6-6-ha-monitor-failover.png)

Ping during unit failover:

![Ping during unit failover](../screenshots/phase-10/10.6-6-ha-unit-failover.png)

HA state after restore:

![HA state after restore](../screenshots/phase-10/10.6-6-ha-restored.png)
