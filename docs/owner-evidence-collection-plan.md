# Owner evidence collection plan

This plan describes the next evidence needed to strengthen the publication.

## Goal

Collect a same-machine A/B comparison:

```text
HP EliteBook 840 G5 + supported 8265/8260 vPro WLAN
vs
HP EliteBook 840 G5 + AX210
```

The purpose is to prove whether Intel ME/AMT WLAN behavior changes only when the WLAN module changes.

## Phase 1: Current AX210 baseline

Collect these values with AX210 installed:

| Evidence | Needed value |
| --- | --- |
| Laptop model | HP EliteBook 840 G5 |
| BIOS family/version | Example: Q78 Ver. 01.31.00 |
| ME/CSME version | Example: 11.8.97.4739 LP |
| Windows WLAN model | Intel Wi-Fi 6E AX210 |
| Windows PCI ID | `VEN_8086&DEV_2725` |
| Windows driver version | Driver version and date |
| AMT WLAN firmware target | Firmware ID and label |
| AMT WLAN hardware detection | Detected / not detected |
| AMT Wi-Fi profile binding | Works / fails / no target |

## Phase 2: Supported WLAN positive control

Temporarily reinstall a known platform-era vPro WLAN module if available:

- Intel Dual Band Wireless-AC 8265 vPro class; or
- Intel Dual Band Wireless-AC 8260 vPro class.

Then repeat the same checks:

| Evidence | Needed value |
| --- | --- |
| Windows WLAN model | 8265/8260 class module |
| Windows PCI ID | Device ID |
| Windows driver version | Driver version and date |
| AMT WLAN firmware target | Firmware ID and label |
| AMT WLAN hardware detection | Detected / not detected |
| AMT Wi-Fi profile binding | Works / fails |
| AMT pre-OS Wi-Fi reachability | Works / fails / untested |

## Phase 3: Return to AX210 and repeat

Reinstall AX210 and repeat the same read-only checks one more time.

This confirms that the behavior follows the WLAN module and not a one-time configuration change.

## Phase 4: External OOB route proof

For the practical remote-access path, collect:

| Gate | Pass condition |
| --- | --- |
| IP-KVM video | BIOS screen is visible remotely |
| IP-KVM USB HID | Keyboard works in BIOS/boot menu |
| Power-on method | Wake-on-AC, smart plug, or physical button actuator can start the laptop |
| Private access path | IP-KVM and Windows RDP are reachable only through private VPN/LAN |

## Publication-ready evidence format

Use a small table or redacted screenshots. Keep only the values needed for compatibility analysis.

Do not publish:

- serial numbers;
- MAC addresses;
- Wi-Fi SSIDs or keys;
- public IP addresses;
- private network maps;
- account names;
- recovery keys;
- firmware dumps;
- passwords.

## Result interpretation

| Result pattern | Interpretation |
| --- | --- |
| 8265/8260 works in AMT; AX210 does not | Strong proof of AX210 firmware manageability incompatibility on this platform |
| Neither module works in AMT | Recheck AMT provisioning, BIOS settings, and platform configuration |
| AX210 works in AMT with official firmware | The publication should be updated with the support path |
| AX210 works only on newer CSME generation | Supports a generation-bound compatibility conclusion |
