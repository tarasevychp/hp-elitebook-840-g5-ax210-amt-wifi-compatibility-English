# Compatibility matrix

This matrix separates normal operating-system Wi-Fi compatibility from Intel AMT out-of-band WLAN compatibility.

The key point: a WLAN module can work in Windows while still being unavailable to Intel ME/AMT as an OOB wireless interface.

## Current tested platform

| Laptop | BIOS | CSME / ME | WLAN module | Windows Wi-Fi | Windows PCI ID | AMT WLAN firmware target | AMT detects WLAN hardware | AMT Wi-Fi profile usable | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HP EliteBook 840 G5 | Q78 Ver. 01.31.00 | 11.8.97.4739 LP | Intel Wi-Fi 6E AX210 | Yes | `VEN_8086&DEV_2725` | `0x24FD` / Intel Dual Band Wireless-AC 8265 | No | No current evidence | Windows-only AX210; AMT WLAN not exposed |

## Observed same-machine 8265 control baseline

This row is based on a fresh same-machine control with Intel Dual Band Wireless-AC 8265 installed.

| Laptop | BIOS | CSME / ME | WLAN module | Windows Wi-Fi | AMT WLAN firmware target | AMT detects WLAN hardware | AMT Wi-Fi profile usable | Result |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| HP EliteBook 840 G5 | Q78 Ver. 01.31.00 | 11.8.97.4739 LP | Intel Dual Band Wireless-AC 8265 | Yes | `0x24FD` / Intel Dual Band Wireless-AC 8265 | Yes, Wireless Hardware ID `0x24FD` | Pending test | Same platform exposes AMT WLAN hardware with 8265 |

## Practical workaround matrix

| Route | Needs AX210 AMT support | Works while Windows is running | BIOS/pre-OS visibility | Full-off/S5 power-on path | Public internet exposure required | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Tailscale/VPN + RDP | No | Yes | No | No | No | Normal Windows administration path. |
| AMT over AX210 Wi-Fi | Yes | Not relevant | Intended | Intended | No | Not supported by current HP Q78 / CSME 11.8 evidence. |
| AMT over supported wired path | No | Not required | Platform-dependent | Platform-dependent | No | Can be tested through Ethernet or a local Wi-Fi-to-Ethernet bridge, but is not native AX210 AMT. |
| External IP-KVM + smart plug | No | Yes | Yes, if HDMI/USB gates pass | Yes, if Wake-on-AC gate passes | No | Practical external OOB route. |
| External IP-KVM + button actuator | No | Yes | Yes, if HDMI/USB gates pass | Yes, if actuator alignment works | No | Practical fallback when Wake-on-AC is unreliable. |

## Manufacturer-facing interpretation

Vendors should publish two separate compatibility labels:

1. OS WLAN compatibility: whether the module works in Windows/Linux.
2. AMT/OOB WLAN compatibility: whether Intel ME/AMT can use the module for firmware-level management.

For owner upgrades, the second label is the missing piece.
