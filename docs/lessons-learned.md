# Lessons learned

Every entry of the [troubleshooting log](troubleshooting-log.md), grouped by theme. C entries are mistakes in the guidance itself.

## Platform and image limits

| ID | What happened | Lesson |
|---|---|---|
| TS-003 | Global HSRP IPv6 VIP never answers neighbor solicitation | Confirm with a capture, use the virtual link-local |
| TS-005 | SSH key exchange mismatch with IOSvL2 | Scope legacy algorithms to the lab ranges only |
| TS-006 | Suspended nodes looked like a routing fault | Check node state before changing config |
| TS-008 | Docker node lost tools and settings | Bake tools into the image; no runtime-only changes |
| TS-014 | No paste in QEMU consoles | Plan remote access (SSH) before scripting |
| TS-010 | Windows license state `Notification`, unverified | State it honestly; never work around activation |
| TS-025 | Event-log noise in `dcdiag` after hard stops | Shut down guests cleanly; say what was skipped |
| TS-030 | `iburst` absent from core NTP lines | Compare exports, not intentions |
| C-01 | Predicted the wrong virtual link-local | Read it from the device |
| C-03 | Did not warn that container changes are not persistent | Know what survives a rebuild |
| C-04 | Sent pasted scripts to a console that cannot paste | Ask about the console first |

## ACL, HSRP and test design

| ID | What happened | Lesson |
|---|---|---|
| TS-017 | DC01 reached VLAN 80 through its second NIC | Same-subnet traffic skips SVI ACLs |
| TS-020 | Console flood from denied root-hint queries | A deny log often shows missing service config |
| TS-023 | IPv6 ACL incomplete on one core only | Check parity on both cores after each edit |
| TS-026 | Jump host could not reach one core SVI | Test management with each core active |
| C-07 | Deny test ignored the dual-homed DC | Trace the actual path before predicting |
| C-10 | Management address did not match the gateway | Without HSRP the SVI is the gateway |
| C-15 | Default-deny ACL omitted routed access to the peer core | Enumerate every path into an SVI |

## FortiOS behaviour

| ID | What happened | Lesson |
|---|---|---|
| TS-018 | No `firewall policy6` on 7.0.9 | IPv4 and IPv6 share one policy table |
| TS-021 | Tunnel would not negotiate without a policy | Create policies with the tunnel |
| TS-022 | Tunnel IP rejected, pings had no route | Use /32 plus `remote-ip`; read paste errors |
| TS-027 | `peertype one` rejected on the branch | Record every fallback you apply |
| TS-028 | HTTPS left on the standby unit | Unsynced settings are checked per member |
| C-08 | Used pre-6.4 IPv6 policy syntax | Check syntax against the running version |
| C-11 | Deferred the tunnel policies | Policy is a negotiation prerequisite |
| C-12 | Proposed AES on a DES-only image | List options with `?` first |
| C-13 | Changed the tunnel mask without checking | Verify the interface took the address |
| C-16 | Gave a `grep` option FortiOS lacks | Test unverified syntax first |

## Windows, AD and endpoints

| ID | What happened | Lesson |
|---|---|---|
| TS-004 | Extra SLAAC address on the jump host | Verify source addresses used by ACLs |
| TS-007 | No IPv6 default route on the jump host | Use a static gateway on admin hosts |
| TS-009 | DC ignored pings from other subnets | Scope firewall rules explicitly |
| TS-011 | DNS registered a link-local AAAA | Restrict DNS listening addresses |
| TS-012 | Clocks disagreed by minutes | Use one time hierarchy |
| TS-013 | DC NIC profile showed Private | Check the profile after promotion |
| TS-015 | Script depended on lost variables | Self-contained, re-runnable blocks |
| TS-016 | Test users created disabled | Check the password policy |
| TS-024 | Drive-map typo and AND instead of OR | Test each role with a real sign-in |
| C-05 | Dismissed a management NIC too quickly | Weigh the cost, then answer the request |
| C-06 | Script not idempotent | Check before creating |
| TS-029 | Domain policy changed with no record | Log every GPO change |
| TS-031 | `X:` drive offered to extra departments | Test what a user must not get |
| TS-032 | `I:` targeted a non-matching group name | Browse for groups; test every role |
| TS-033 | Time configured but not synchronised | Check status, not only configuration |
| C-18 | Marked items verified without output | A pass needs evidence |

## Process and records

| ID | What happened | Lesson |
|---|---|---|
| TS-001 | Judged STP from a pre-convergence capture | Recapture after convergence |
| TS-002 | Both cores root for VLAN 1 | Explain expected oddities |
| TS-019 | NTP looked broken during the step-out wait | Know the protocol timers |
| C-02 | State file misreported an output | Copy from evidence |
| C-09 | Wrong date in the Phase 9 kick-off | Use the system clock |
| C-14 | Wrong current date used twice | Use the system clock |
| C-17 | Wrong branch trial expiry | Read it from `get system status` |
