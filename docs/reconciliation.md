# Configuration reconciliation (step 10.8)

Compared on 2026-12-22: reconstructed records against device exports taken about 2026-12-21. The exports are the truth.

## Method and limits
- ACLs: every record edit (including `no` lines and re-appends) was replayed in order and compared entry by entry with each switch export. Remarks and sequence numbers were ignored.
- Everything else: compared by review.
- Exports are running-config. Whether startup-config matches is not verified.
- SNMPv3 users and SSH keys do not appear in IOS running-config, so the exports cannot confirm them.

## Result per device

| Device | Result | Differences |
|---|---|---|
| HQ-CORE-01 | Match | ACLs identical to CORE-02 (20 lists, IPv4 and IPv6). NTP line lacks `iburst` (TS-030). All HSRP key strings decode to the recorded key |
| HQ-CORE-02 | Match | Same as CORE-01. NTP: `10.10.80.2` and `10.255.0.10`, no `iburst` |
| HQ-ACC-01, 02, 04 | Match | Cosmetic only |
| HQ-ACC-03 | Match | Value: record placeholder for the jump-host MAC is `0242.5472.9700` in the export |
| BR-CORE-01 | Match | NTP line lacks `iburst` (TS-030) |
| BR-ACC-01 | Match | Cosmetic only |
| BR-FGT-01 | **Differs** | `peertype any` instead of `one` (rejected with a parse error, accepted, TS-027). Address objects match |
| HQ-FGT-01 | Match where exported | `port2` description is `TRANSIT-VLAN900-CORE-01` (record: `TRANSIT-VLAN900`), cosmetic. Address objects match |
| HQ-FGT-02 | Match (after fix) | `port1` `https` removed 2026-12-22, TS-028 |
| HQ-DC01 | Differed, now corrected | `X:` and `I:` targeting (TS-031, TS-032, user-confirmed), time source (TS-033, verified), one extra domain policy setting kept (TS-029). Firewall, groups, shares, WS-Baseline match. Interface DNS is `::1`/`127.0.0.1` (normal on a DC) |
| HQ-PC-ADM | Match | `/etc/network/interfaces` only. SSH override not exported |
| VPCS (HQ and BR) | Match | BR-VPCS record was empty; BR addressing is now documented from the export |
| ISP-SW | Not exported | Record says no configuration |
| HQ-PC-WIN01 | Not exported | Record only |

## Cosmetic differences (all devices)
- `permit host x` is shown as `permit x` in standard ACLs.
- Port and protocol numbers are shown as names (`domain`, `ntp`, `snmp`, `bootps`).
- Defaults are hidden: HSRP priority 100, `exec-timeout 10 0`, SSH authentication retries 3, DHCP lease of 1 day, FortiOS default selectors, PFS and DPD retry count.
- IOS adds `portfast edge`, `negotiation auto`, SSH algorithm lines and `no ip route-cache`.
- DC01 rule name is `LAB Allow ICMPV4 Echo In` (capital V).

## Confirmed by the exports (previously marked unverified)
- FortiOS 7.0.9 accepts: `localid`/`peerid` on a dynamic IKEv2 phase 1, `net-device disable`, `remote-ip` on the HQ dialup interface, 169.254.x tunnel addresses, `/64` tunnel IPv6, `subnet6` selectors, blackhole routes, `set interface` under `system ntp`, `fwpolicy-implicit-log`.
- IOSvL2 15.2 accepts `access ipv6` on an SNMPv3 group.
- HQ FortiGate timezone is not UTC (HQ clock reads UTC+8, branch UTC-8, inferred from the export times). Switches use UTC.

## Still not verified
DC01 static routes and OpenSSH rule scope, DNS listening addresses, SNMPv3 users, the jump host SSH override, ISP-SW, HQ-PC-WIN01, startup-config on the switches (user confirmed `write memory` on 2026-12-22).

## Secrets
The raw exports contain password hashes, reversible type 7 HSRP keys, encrypted PSK/HA blobs and FortiGate serial numbers. The record files contain plaintext lab passwords. **Commit only `configs/`.** Never commit `EXPORT-*` or the record files.
