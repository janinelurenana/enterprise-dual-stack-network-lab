# Phase 5: Windows Server and Active Directory

## Goal
Central identity, DNS and file services.

## Design
Forest `corp.example.test`, OUs per department, AGDLP (global `GG-*` in domain-local `DL-Share-*`), one share per department, Executive read-only on Finance, Sales and Engineering, two GPOs (workstation baseline, drive maps).

## Configuration
[HQ-DC01](../configs/HQ-DC01.txt)

## Verification
`Get-ADDomain`, `Get-SmbShare`, `icacls`, `gpresult /r`

## Notes
**Limits:** one domain controller, so no AD, DNS or DHCP redundancy. The DC license state is unverified (`slmgr` reported `Notification`); no activation workaround was used. Network ACLs decide who can reach the server, NTFS and share permissions decide what a user can open.

The Default Domain Policy also enables `Always wait for the network` (TS-028). Account lockout: 5 attempts, 15 minutes.

Three faults found in the final config review were fixed: `X:` drive targeting (TS-030), `I:` group name (TS-031), DC01 time source (TS-032).

## Evidence
HQ-DC01: AD domain:

![HQ-DC01: AD domain](../screenshots/phase-10/10.1-dc01-addomain.png)

HQ-DC01: departmental shares:

![HQ-DC01: departmental shares](../screenshots/phase-10/10.1-dc01-shares.png)

HQ-DC01: Group Policy objects:

![HQ-DC01: Group Policy objects](../screenshots/phase-10/10.1-dc01-gpos.png)

HQ-DC01: `dcdiag /q /skip:SystemLog /skip:DFSREvent`. Both event-log tests skipped because they report records left by unplanned lab shutdowns (TS-024):

![HQ-DC01: `dcdiag /q /skip:SystemLog /skip:DFSREvent`. Both event-log tests skipped because they report records left by unplanned lab shutdowns (TS-024)](../screenshots/phase-10/10.4-dc01-dcdiag.png)

HQ-PC-WIN01: domain membership:

![HQ-PC-WIN01: domain membership](../screenshots/phase-10/10.4-win01-computer-1.png)

![HQ-PC-WIN01: domain membership (continued)](../screenshots/phase-10/10.4-win01-computer-2.png)

HQ-PC-WIN01: drives and access as u.hr:

![HQ-PC-WIN01: drives and access as u.hr](../screenshots/phase-10/10.4-win01-u-hr.png)

HQ-PC-WIN01: drives and access as u.finance:

![HQ-PC-WIN01: drives and access as u.finance](../screenshots/phase-10/10.4-win01-u-finance.png)

HQ-PC-WIN01: drives and read-only access as u.executive:

![HQ-PC-WIN01: drives and read-only access as u.executive](../screenshots/phase-10/10.4-win01-u-executive.png)