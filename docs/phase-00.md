# Phase 0: Preparation and topology

## Goal
Fix the inventory, addressing and port map before any configuration.

## Design
Two independent HQ cores (HSRP, no StackWise), four L2 access switches, a FortiGate A-P pair, one Windows Server, and a branch joined by IPsec. See [addressing](addressing.md) and [decisions](design-decisions.md).

## Configuration
No device configuration. Port map v1.4 (HQ) is locked; v2.0 covers the branch.

## Verification
`show cdp neighbors`, `show interfaces status`, `get system interface physical`

## Evidence
**10.1-gns3-topology-full.png**: GNS3: full topology (HQ and branch).

![10.1-gns3-topology-full.png](../screenshots/phase-10/10.1-gns3-topology-full.png)

