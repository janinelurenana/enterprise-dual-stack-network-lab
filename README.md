# Enterprise Dual-Stack Network Infrastructure: HQ and Branch Deployment

A dual-stack HQ and branch network built in GNS3: redundant L3 cores with HSRP, Rapid PVST+, FortiGate HA, IKEv2 IPsec, Active Directory and IPv4/IPv6 segmentation.

```
Internet (NAT) -- ISP-SW --+-- HQ FortiGate pair (A-P) -- HQ-CORE-01 == HQ-CORE-02
                           |                                   4 x access switches (dual uplinks)
                           |                                   DC01, jump host, clients
                           +-- BR-FGT-01 -- BR-CORE-01 -- BR-ACC-01
                                (IPsec to HQ)
```

| Item | Version |
|---|---|
| Switches | IOSvL2 15.2 |
| Firewalls | FortiGate-VM64-KVM 7.0.9 (evaluation) |
| Server, client | Windows Server 2022, Windows 10 Enterprise evaluation |

## Documentation
- [Addressing and port maps](docs/addressing.md)
- [Phase 0: Preparation and topology](docs/phase-00.md)
- [Phase 1: Layer 2 foundation](docs/phase-01.md)
- [Phase 2: Layer 3 core and HSRP](docs/phase-02.md)
- [Phase 3: IPv6 dual-stack](docs/phase-03.md)
- [Phase 4: Endpoints and DHCP](docs/phase-04.md)
- [Phase 5: Windows Server and Active Directory](docs/phase-05.md)
- [Phase 6: Management and hardening](docs/phase-06.md)
- [Phase 7: Segmentation and security](docs/phase-07.md)
- [Phase 8: FortiGate HA and perimeter](docs/phase-08.md)
- [Phase 9: Branch and IPsec VPN](docs/phase-09.md)
- [Phase 10: Testing and documentation](docs/phase-10.md)
- [Troubleshooting log](docs/troubleshooting-log.md), [lessons learned](docs/lessons-learned.md), [design decisions](docs/design-decisions.md)
- [Screenshot index](screenshots/README.md). `configs/` holds sanitized device exports.

## Lab limits
Trial licenses; DES-only IPsec on the trial image; single domain controller; unverified DC license state; VPCS endpoints; no ACL on VLAN 900 or 910; same-VLAN traffic unfiltered; RA Guard unsupported; global HSRP IPv6 virtual address not answered; no IPv6 internet. This is not a production design.

## Findings
Every logged fault is fixed or accepted; see the [troubleshooting log](docs/troubleshooting-log.md). The drive-map fixes came after some of the Phase 10 screenshots and were not re-captured.