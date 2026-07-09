# Sanitized evidence bundle format

This document describes the evidence format that would help HP, Intel, repair communities, and other owners evaluate the compatibility boundary without exposing private data.

## Recommended bundle contents

| File | Purpose | Sanitization requirement |
| --- | --- | --- |
| `system-summary.md` | Laptop, BIOS, CPU, ME/CSME version | Remove serial number, asset tag, owner/account names |
| `os-wlan-summary.md` | Replacement WLAN device ID and driver version | Remove MAC address, SSID, local IP |
| `amt-wlan-summary.md` | AMT WLAN firmware target and detected hardware status | Remove provisioning secrets and private network data |
| `compatibility-matrix.md` | One-row tested result plus expected baseline | Keep only model/version/device IDs |
| `screenshots/` | Optional UI evidence | Redact serial numbers, MAC addresses, SSIDs, IPs, account names |

## Minimum useful evidence

For a manufacturer, the smallest useful evidence set is:

```text
Laptop model:
BIOS family/version:
ME/CSME full version:
Replacement WLAN model:
Replacement WLAN PCI ID:
Replacement WLAN OS driver version:
AMT WLAN firmware micro-code ID:
AMT WLAN firmware label:
AMT WLAN hardware detected by ME/AMT:
Whether AMT Wi-Fi profile creation/binding is possible:
```

## Evidence from this case

```text
Laptop model: HP EliteBook 840 G5
BIOS family/version: HP Q78 / Q78 Ver. 01.31.00
ME/CSME full version: Intel CSME 11.8.97.4739 LP
Replacement WLAN model: Intel Wi-Fi 6E AX210 160MHz
Replacement WLAN PCI ID: PCI\VEN_8086&DEV_2725&SUBSYS_00248086&REV_1A
Replacement WLAN OS driver version: 24.50.0.4
AMT WLAN firmware micro-code ID: 0x24FD
AMT WLAN firmware label: Intel Dual Band Wireless-AC 8265
AMT WLAN hardware detected by ME/AMT: No Intel WLAN card installed
```

## Do not publish

Do not publish:

- full SPI dumps;
- modified firmware images;
- passwords;
- Wi-Fi keys;
- recovery keys;
- AMT provisioning secrets;
- serial numbers;
- MAC addresses;
- local/private IPs unless intentionally anonymized;
- account names or personal paths.
