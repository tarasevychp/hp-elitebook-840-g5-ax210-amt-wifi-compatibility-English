---
name: Vendor support request
about: Request HP/Intel clarification or support for AX210 AMT WLAN compatibility
title: "HP EliteBook 840 G5 Q78/CSME 11.8: AX210 works in Windows but is not exposed as AMT/OOB WLAN"
labels: compatibility, vendor-support, right-to-repair
assignees: ""
---

## Platform

- Laptop: HP EliteBook 840 G5
- BIOS family/version: HP Q78 / Q78 Ver. 01.31.00
- ME/CSME firmware: Intel CSME 11.8.97.4739 LP
- Replacement WLAN: Intel Wi-Fi 6E AX210 160MHz
- AX210 Windows PCI ID: `PCI\VEN_8086&DEV_2725`

## Observed behavior

- Windows sees and uses AX210 normally.
- Intel ME/AMT does not expose AX210 as an AMT/OOB WLAN interface.
- Local read-only evidence shows AMT WLAN firmware target `0x24FD` / Intel Dual Band Wireless-AC 8265.

## Requested clarification

Please clarify whether HP EliteBook 840 G5 / Q78 / CSME 11.8 can support AX210 as AMT OOB WLAN through an official signed firmware or provisioning path.

If not, please publish the compatibility limitation so owners can make informed repair and upgrade decisions.

## Evidence that would help close the case

- Official AX210 AMT/OOB WLAN support statement for Q78 / CSME 11.8.
- Official list of supported AMT/OOB WLAN replacement modules.
- Confirmation whether the original 8265/8260 vPro module is the expected supported baseline.
- Confirmation whether a signed firmware update can add AX210 AMT/OOB WLAN support.
- Documentation separating OS WLAN compatibility from AMT/OOB WLAN compatibility.
