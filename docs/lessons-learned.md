# Lessons learned

Takeaways from the [troubleshooting log](troubleshooting-log.md), grouped by theme.

## Platform and image limits

| ID | What happened | Lesson |
|---|---|---|
| TS-003 | Global HSRP IPv6 VIP never answers neighbor solicitation | Confirm with a capture, use the virtual link-local |
| TS-005 | SSH key exchange mismatch with IOSvL2 | Scope legacy algorithms to the lab ranges only |
| TS-006 | Suspended nodes looked like a routing fault | Check node state before changing config |
| TS-008 | Docker node lost tools and settings | Bake tools into the image; no runtime-only changes |
| TS-013 | No paste in QEMU consoles | Plan remote access (SSH) before scripting |
| TS-024 | Event-log noise in `dcdiag` after hard stops | Shut down guests cleanly; say what was skipped |
| TS-029 | `iburst` absent from core NTP lines | Compare exports, not intentions |

## ACL, HSRP and test design

| ID | What happened | Lesson |
|---|---|---|
| TS-016 | DC01 reached VLAN 80 through its second NIC | Same-subnet traffic skips SVI ACLs |
| TS-019 | Console flood from denied root-hint queries | A deny log often shows missing service config |
| TS-022 | IPv6 ACL incomplete on one core only | Check parity on both cores after each edit |
| TS-025 | Jump host could not reach one core SVI | Test management with each core active |

## FortiOS behaviour

| ID | What happened | Lesson |
|---|---|---|
| TS-017 | No `firewall policy6` on 7.0.9 | IPv4 and IPv6 share one policy table |
| TS-020 | Tunnel would not negotiate without a policy | Create policies with the tunnel |
| TS-021 | Tunnel IP rejected, pings had no route | Use /32 plus `remote-ip`; read paste errors |
| TS-026 | `peertype one` rejected on the branch | Record every fallback you apply |
| TS-027 | HTTPS left on the standby unit | Unsynced settings are checked per member |

## Windows, AD and endpoints

| ID | What happened | Lesson |
|---|---|---|
| TS-004 | Extra SLAAC address on the jump host | Verify source addresses used by ACLs |
| TS-007 | No IPv6 default route on the jump host | Use a static gateway on admin hosts |
| TS-009 | DC ignored pings from other subnets | Scope firewall rules explicitly |
| TS-010 | DNS registered a link-local AAAA | Restrict DNS listening addresses |
| TS-011 | Clocks disagreed by minutes | Use one time hierarchy |
| TS-012 | DC NIC profile showed Private | Check the profile after promotion |
| TS-014 | Script depended on lost variables | Self-contained, re-runnable blocks |
| TS-015 | Test users created disabled | Check the password policy |
| TS-023 | Drive-map typo and AND instead of OR | Test each role with a real sign-in |
| TS-028 | Domain policy changed with no record | Log every GPO change |
| TS-030 | `X:` drive offered to extra departments | Test what a user must not get |
| TS-031 | `I:` targeted a non-matching group name | Browse for groups; test every role |
| TS-032 | Time configured but not synchronised | Check status, not only configuration |

## Process and records

| ID | What happened | Lesson |
|---|---|---|
| TS-001 | Judged STP from a pre-convergence capture | Recapture after convergence |
| TS-002 | Both cores root for VLAN 1 | Explain expected oddities |
| TS-018 | NTP looked broken during the step-out wait | Know the protocol timers |