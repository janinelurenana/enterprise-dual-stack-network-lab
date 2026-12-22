# Phase 10: Testing and documentation

## Goal
Prove the design, including failure behaviour.

## Design
Baseline, connectivity matrix, deny matrix, AD services, hardening, failover, then reconciliation of records against exports.

## Configuration
See [reconciliation](reconciliation.md).

## Verification
Steps 10.1 to 10.6 reported passed. Step 10.7 closed without a capture.

## Notes
## Results
| Test | Result |
|---|---|
| Branch WAN outage | 33 packets lost (6 timeouts, then 27 unreachable through the blackhole route); recovered without action |
| HA monitored-port failure | 9 timeouts from the branch, 14 from HQ-PC-HR; recovered without action |
| HA unit failure | 2 timeouts |
| HSRP v4 and v6 failover, core ACL parity, STP and Po1 failure, restore | Passed (user-reported); loss counts not recorded |

Faults found while testing: TS-025 and TS-026. Found by reconciliation: TS-027 to TS-033.

## Evidence
**10.6-restore-check.png**: Final state after all failover tests.

![10.6-restore-check.png](../screenshots/phase-10/10.6-restore-check.png)
