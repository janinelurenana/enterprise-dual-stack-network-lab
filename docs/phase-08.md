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
HQ-FGT-02 `port1` had kept HTTPS; fixed (TS-028). HA member settings do not sync, so check each unit.

## Evidence
**10.1-hq-fgt-ha-status.png**: HQ cluster: HA roles.

![10.1-hq-fgt-ha-status.png](../screenshots/phase-10/10.1-hq-fgt-ha-status.png)

**10.1-hq-fgt-ha-checksum.png**: HQ cluster: configuration in sync.

![10.1-hq-fgt-ha-checksum.png](../screenshots/phase-10/10.1-hq-fgt-ha-checksum.png)

**10.1-hq-fgt-routes.png**: HQ-FGT-01: routing table.

![10.1-hq-fgt-routes.png](../screenshots/phase-10/10.1-hq-fgt-routes.png)

**10.2-hq-fgt-session-nat.png**: HQ-FGT-01: client session with source NAT.

![10.2-hq-fgt-session-nat.png](../screenshots/phase-10/10.2-hq-fgt-session-nat.png)

**10.5-fgt-trusthost-denied.png**: FortiGate: login refused from a non-trusted host.

![10.5-fgt-trusthost-denied.png](../screenshots/phase-10/10.5-fgt-trusthost-denied.png)

**10.5-fgt-trusthost-config.png**: FortiGate: admin trusted hosts.

![10.5-fgt-trusthost-config.png](../screenshots/phase-10/10.5-fgt-trusthost-config.png)

**10.6-6-ha-before.png**: HA state before the failover tests.

![10.6-6-ha-before.png](../screenshots/phase-10/10.6-6-ha-before.png)

**10.6-6-ha-monitor-failover.png**: Ping during monitored-port failover.

![10.6-6-ha-monitor-failover.png](../screenshots/phase-10/10.6-6-ha-monitor-failover.png)

**10.6-6-ha-unit-failover.png**: Ping during unit failover.

![10.6-6-ha-unit-failover.png](../screenshots/phase-10/10.6-6-ha-unit-failover.png)

**10.6-6-ha-restored.png**: HA state after restore.

![10.6-6-ha-restored.png](../screenshots/phase-10/10.6-6-ha-restored.png)
