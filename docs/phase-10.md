# Phase 10: Testing and documentation

## Goal
Prove the design, including failure behaviour.

## Approach
Baseline checks, allowed and denied traffic, AD services, hardening and failover, then a review of the notes against the device exports.

## Results
| Test | Result |
|---|---|
| Branch WAN outage | 33 packets lost (6 timeouts, then 27 unreachable through the blackhole route); recovered without action |
| HA monitored-port failure | 9 timeouts from the branch, 14 from HQ-PC-HR; recovered without action |
| HA unit failure | 2 timeouts |
| HSRP v4 and v6 failover, core ACL parity, STP and Po1 failure, restore | Passed; loss counts not recorded |

Faults found while testing: TS-024 and TS-025. Found in the config review: TS-026 to TS-032. Details are in the [troubleshooting log](troubleshooting-log.md).