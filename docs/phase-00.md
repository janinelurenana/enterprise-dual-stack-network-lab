# Phase 0: Preparation and topology

## Goal
Fix the inventory, addressing and port map before any configuration.

## Design
Two independent HQ cores (HSRP, no StackWise), four L2 access switches, a FortiGate A-P pair, one Windows Server, and a branch joined by IPsec. See [addressing](addressing.md) and [decisions](design-decisions.md).

## Configuration
No device configuration. Port map v1.4 (HQ) is locked; v2.0 covers the branch.

## Verification
`show cdp neighbors`, `show interfaces status`, `get system interface physical`

## Notes
Never assume an interface exists. The port map is the contract for every later phase.

## Evidence
**10.1-gns3-topology-full.png**: GNS3: full topology (HQ and branch).

![10.1-gns3-topology-full.png](../screenshots/phase-10/10.1-gns3-topology-full.png)

**10.1-gns3-topology-hq.png**: GNS3: HQ nodes and links.

![10.1-gns3-topology-hq.png](../screenshots/phase-10/10.1-gns3-topology-hq.png)

**10.1-gns3-topology-branch.png**: GNS3: branch nodes and links.

![10.1-gns3-topology-branch.png](../screenshots/phase-10/10.1-gns3-topology-branch.png)
