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
**Limits:** one domain controller, so no AD, DNS or DHCP redundancy. The DC license state is unverified (`slmgr` reported `Notification`, TS-010); no activation workaround was used. Network ACLs decide who can reach the server, NTFS and share permissions decide what a user can open.

The Default Domain Policy also enables `Always wait for the network` (TS-029). Account lockout: 5 attempts, 15 minutes.

Three faults found at reconciliation were fixed: `X:` drive targeting (TS-031), `I:` group name (TS-032), DC01 time source (TS-033).

## Evidence
**10.1-dc01-addomain.png**: HQ-DC01: AD domain.

![10.1-dc01-addomain.png](../screenshots/phase-10/10.1-dc01-addomain.png)

**10.1-dc01-shares.png**: HQ-DC01: departmental shares.

![10.1-dc01-shares.png](../screenshots/phase-10/10.1-dc01-shares.png)

**10.1-dc01-gpos.png**: HQ-DC01: Group Policy objects.

![10.1-dc01-gpos.png](../screenshots/phase-10/10.1-dc01-gpos.png)

**10.4-dc01-dcdiag.png**: HQ-DC01: `dcdiag /q /skip:SystemLog /skip:DFSREvent`. Both event-log tests skipped because they report records left by unplanned lab shutdowns (TS-025).

![10.4-dc01-dcdiag.png](../screenshots/phase-10/10.4-dc01-dcdiag.png)

**10.4-win01-computer.png**: HQ-PC-WIN01: domain membership.

![10.4-win01-computer-1.png](../screenshots/phase-10/10.4-win01-computer-1.png)

![10.4-win01-computer-2.png](../screenshots/phase-10/10.4-win01-computer-2.png)

**10.4-win01-u-hr.png**: HQ-PC-WIN01: drives and access as u.hr.

![10.4-win01-u-hr.png](../screenshots/phase-10/10.4-win01-u-hr.png)

**10.4-win01-u-finance.png**: HQ-PC-WIN01: drives and access as u.finance.

![10.4-win01-u-finance.png](../screenshots/phase-10/10.4-win01-u-finance.png)

**10.4-win01-u-executive.png**: HQ-PC-WIN01: drives and read-only access as u.executive.

![10.4-win01-u-executive.png](../screenshots/phase-10/10.4-win01-u-executive.png)
