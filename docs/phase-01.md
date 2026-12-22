# Phase 1: Layer 2 foundation

## Goal
Loop-free redundant access.

## Design
VTP transparent, VLANs 10 to 80, VLAN 900 on the cores only, LACP Po1 between cores, Rapid PVST+ with root priority matching HSRP, root guard on core downlinks, BPDU guard on edge ports. No multi-chassis EtherChannel.

## Configuration
[HQ-CORE-01](../configs/HQ-CORE-01.txt), [HQ-CORE-02](../configs/HQ-CORE-02.txt), [HQ-ACC-01](../configs/HQ-ACC-01.txt), [HQ-ACC-02](../configs/HQ-ACC-02.txt), [HQ-ACC-03](../configs/HQ-ACC-03.txt), [HQ-ACC-04](../configs/HQ-ACC-04.txt)

## Verification
`show etherchannel summary`, `show spanning-tree blockedports`, `show interfaces trunk`

## Notes
An early capture showed a pre-convergence root (TS-001). VLAN 1 is carried on no trunk (TS-002).

## Evidence
**10.1-core01-etherchannel.png**: HQ-CORE-01: Po1 LACP bundle between the cores.

![10.1-core01-etherchannel.png](../screenshots/phase-10/10.1-core01-etherchannel.png)

**10.1-core01-stp-root.png**: HQ-CORE-01: STP root for its VLANs.

![10.1-core01-stp-root.png](../screenshots/phase-10/10.1-core01-stp-root.png)

**10.1-core02-stp-root.png**: HQ-CORE-02: STP root for its VLANs.

![10.1-core02-stp-root.png](../screenshots/phase-10/10.1-core02-stp-root.png)

**10.1-acc01-blockedports.png**: HQ-ACC-01: blocked uplink per VLAN (load split).

![10.1-acc01-blockedports.png](../screenshots/phase-10/10.1-acc01-blockedports.png)

**10.1-acc01-trunks.png**: HQ-ACC-01: trunks and allowed VLANs.

![10.1-acc01-trunks.png](../screenshots/phase-10/10.1-acc01-trunks.png)

**10.6-4-uplink-failure.png**: Ping during an access uplink failure (STP).

![10.6-4-uplink-failure.png](../screenshots/phase-10/10.6-4-uplink-failure.png)

**10.6-4-po1-member.png**: Po1 with one member down.

![10.6-4-po1-member.png](../screenshots/phase-10/10.6-4-po1-member.png)

**10.6-4-restored.png**: Links after restore.

![10.6-4-restored.png](../screenshots/phase-10/10.6-4-restored.png)
