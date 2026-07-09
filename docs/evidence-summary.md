# Evidence summary

Date: 2026-07-09

This summary is based on read-only local inspection of an owner-controlled HP EliteBook 840 G5.

Latest AX210 baseline: [ax210-baseline-2026-07-09.md](ax210-baseline-2026-07-09.md)

Same-machine 8265 control: [8265-control-2026-07-09.md](8265-control-2026-07-09.md)

8265 control interpretation: [8265-control-interpretation-2026-07-09.md](8265-control-interpretation-2026-07-09.md)

8265 AMT reachability attempt: [8265-amt-wifi-reachability-attempt-2026-07-09.md](8265-amt-wifi-reachability-attempt-2026-07-09.md)

8265 WPA2-Personal/PSK profile result: [8265-wpa2-personal-psk-limitation-2026-07-09.md](8265-wpa2-personal-psk-limitation-2026-07-09.md)

## Platform

| Area | Observed value |
| --- | --- |
| Laptop | HP EliteBook 840 G5 |
| BIOS | HP Q78 Ver. 01.31.00 |
| CPU | Intel Core i7-8650U |
| ME firmware | Intel CSME 11.8.97.4739 LP |
| Replacement WLAN | Intel Wi-Fi 6E AX210 160MHz |
| AX210 Windows PCI ID | `PCI\VEN_8086&DEV_2725&SUBSYS_00248086&REV_1A` |
| AX210 Windows driver | 24.50.0.4, dated 2026-05-20 |

## Local read-only ME/AMT evidence

| Check | Result |
| --- | --- |
| AMT state | Enabled |
| AMT activation mode | Admin Control Mode (ACM) |
| Provisioning mode | PKI |
| ME host read/write access | Disabled |
| AMT WLAN firmware micro-code ID | `0x24FD` |
| AMT WLAN firmware label | Intel Dual Band Wireless-AC 8265 |
| AMT WLAN hardware detected | No Intel WLAN card installed |
| AX210 visible to Windows | Yes |
| AX210 visible to AMT as OOB WLAN | No |

## Same-machine control result

| Same laptop / same BIOS / same ME | Windows result | ME/AMT WLAN result |
| --- | --- | --- |
| AX210 installed | AX210 present, active, driver 24.50.0.4 | No Intel WLAN card installed |
| 8265 installed | 8265 present, active, driver 20.70.32.1 | Wireless hardware ID `0x24FD`; Intel Dual Band Wireless-AC 8265 |

## 8265 AMT reachability result

| Check | Result |
| --- | --- |
| AMT HTTP while Windows is running | Port 16992 open; listener owned by Intel LMS |
| AMT TLS on active Wi-Fi path | Port 16993 closed |
| AMT KVM VNC port | Port 5900 closed |
| Authenticated `AmtWifi --list` | Succeeded with local AMT credentials; no Wi-Fi profiles stored |
| Authenticated `AmtWifi --add` | Failed for WPA2-Personal/PSK variants |
| Local Windows Wi-Fi profile type | WPA2-Personal with security key present |

## Interpretation

The failure is not a Windows driver failure. Windows can use AX210 normally.

The limitation is below the OS: Intel ME/AMT on this HP Q78 / CSME 11.8 platform does not currently expose AX210 as an AMT-manageable out-of-band WLAN interface.

The 8265 control adds an important correction: the old/platform-era card proves ME/AMT WLAN hardware visibility, not full home-network AMT Wi-Fi management. With 8265 installed, AMT can see the WLAN hardware, but WPA2-Personal/PSK profile creation still failed on AMT 11.8.

| Question | Current answer |
| --- | --- |
| Is the AX210 failure caused by generic AMT WLAN misconfiguration? | No. The same platform exposes 8265 to ME/AMT. |
| Does 8265 prove complete native AMT Wi-Fi over the tested home network? | No. PSK profile creation failed. |
| What remains for a native AMT Wi-Fi proof? | A supported AMT 11.8 profile/provisioning path, likely enterprise 802.1X/EAP-TLS, or vendor confirmation. |

## Current research status

| Area | Status |
| --- | --- |
| Same-generation CSME 11.x AX210 / WCOD 2725 donor evidence | Not found |
| Newer-generation AX210 evidence | Useful for comparison, not a proven CSME 11.8 drop-in path |
| Firmware-native AX210 AMT route | `RESEARCH_ONLY_DO_NOT_FLASH` |
| External IP-KVM route | Practical route, pending physical gate evidence |
| Same-machine 8265 positive control | Hardware-detection control completed; local AMT credentialed queries work; WPA2-Personal/PSK firmware profile creation failed |
| Full native AMT Wi-Fi over home WPA2-Personal | Not proven with either AX210 or 8265 |

## Evidence quality notes

The evidence supports the compatibility conclusion, but it does not prove a working firmware patch. A working firmware-native solution would require official vendor support or a signed update path.

The strongest A/B evidence now shows that the same platform exposes AMT WLAN hardware with Intel 8265 but not with AX210. The remaining control work is no longer AMT credential verification; that part works through the local Intel ME provider. The remaining issue is that AMT 11.8 did not accept WPA2-Personal/PSK Wi-Fi profile creation, so full native pre-OS/off-state AMT Wi-Fi over this home network is not proven even with the platform-era WLAN module.
