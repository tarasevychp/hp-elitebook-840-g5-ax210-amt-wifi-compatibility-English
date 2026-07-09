# Project closure

Date: 2026-07-09

Status: `CLOSED_AS_NEGATIVE_COMPATIBILITY_CASE_WITH_SUPPORTED_WORKAROUND`

## Closure summary

The original owner goal was broader than normal Windows remote access:

```text
Use a Wi-Fi-only HP EliteBook 840 G5 for remote administration across Windows,
BIOS/pre-OS, and off-state/power-control scenarios after upgrading the WLAN module
from a platform-era Intel vPro module to Intel AX210.
```

The project did not achieve native AMT-over-AX210 Wi-Fi for BIOS/pre-OS/off-state management.

That failure is the main technical finding, not an absence of useful output. The work produced a controlled compatibility case:

| Layer | Result |
| --- | --- |
| Windows Wi-Fi with AX210 | Works |
| ME/AMT WLAN hardware exposure with AX210 | Not exposed by current local evidence |
| ME/AMT WLAN hardware exposure with Intel 8265 | Exposed on the same laptop |
| AMT 11.8 WPA2-Personal/PSK profile creation with 8265 | Failed in this test |
| Supported practical route | AX210 for OS Wi-Fi; Tailscale/RDP for Windows; external IP-KVM plus power control for BIOS/pre-OS/off-state |

## Why the original goal was not completed

The original goal depended on one of two outcomes:

1. Intel ME/AMT on HP Q78 / CSME 11.8 exposes AX210 as an out-of-band WLAN device; or
2. a vendor-supported firmware/provisioning path exists that makes AX210 manageable by AMT on this platform.

Neither was demonstrated.

The same-machine Intel 8265 control changed the interpretation. It showed that the platform can expose supported WLAN hardware to ME/AMT, so the AX210 failure is not just generic AMT misconfiguration. However, that did not prove full native AMT Wi-Fi over a home WPA2-Personal network, because AMT 11.8 did not accept PSK profile creation in the tested configuration.

## What remains valid

The following outcomes remain useful:

- AX210 is a valid OS Wi-Fi upgrade for this laptop.
- OS Wi-Fi and AMT/OOB Wi-Fi must be documented as different compatibility layers.
- HP/Intel should document AMT/OOB WLAN compatibility separately from Windows WLAN compatibility.
- The owner can still achieve practical remote administration by splitting the problem by layer.

## Supported final architecture

```text
Windows administration:
  AX210 -> Tailscale/private VPN -> RDP

BIOS/pre-OS/off-state administration:
  external IP-KVM -> HDMI + USB HID
  power-control method -> Wake-on-AC, dock button, or laptop button actuator

Native AMT-over-AX210:
  not demonstrated; vendor-supported path required
```

## Cleanup status

Custom experiment automation was removed from the local machine after closure:

| Artifact | Status |
| --- | --- |
| `Codex Current User Remote Access Watchdog` scheduled task | Removed |
| `Start MeshCommander` scheduled task | Removed |
| `TaskbarLanguageIndicator` HKCU Run autostart | Removed |
| Custom listener on port 3000 | Stopped |
| Custom listener on port 8088 | Stopped |

The installed system services `Tailscale`, `Remote Desktop Services`, and Intel `LMS` were left untouched because they are normal installed services rather than the custom experiment watchdog.

## Closure statement

This project is closed as a negative firmware-native compatibility case with a supported practical workaround.

The result should not be described as "AX210 is bad" or "AMT is broken." The precise conclusion is:

```text
On this HP EliteBook 840 G5 / Q78 / CSME 11.8 platform,
AX210 works in the OS but is not exposed as Intel AMT/OOB WLAN by current local evidence.
The supported 8265 control proves that the platform can expose WLAN hardware to ME/AMT,
but AMT 11.8 WPA2-Personal/PSK profile creation remains a separate unresolved blocker.
Therefore, the practical owner-admin path is AX210 for OS Wi-Fi plus external IP-KVM/power control for pre-OS/off-state access.
```
