# Dissertation evidence plan

Date: 2026-07-09

This document turns the HP EliteBook 840 G5 / AX210 / AMT Wi-Fi compatibility case into a defense-ready evidence plan.

The research is limited to owner-controlled, supported, documented administration paths. It does not require firmware modification, signature bypass, hidden access, public exposure of management services, or publication of private secrets.

## Research framing

```text
I am researching compatibility on my own HP EliteBook 840 G5.

Goal: obtain a confirmed, supported, and documented remote-administration route:
- Windows layer: AX210 + Tailscale/VPN + RDP;
- firmware/pre-OS/off-state layer: standard AMT where supported;
- BIOS/pre-OS/off-state access: external IP-KVM + power control.

The study is read-only diagnostics, evidence documentation, and comparison of supported access architectures.

Constraints:
- no signature bypass;
- no modified ME/BIOS;
- no hidden or uncontrolled access;
- no publication of passwords, Wi-Fi keys, private IP addresses, MAC addresses, serial numbers, or recovery keys.

RDP/AMT may be evaluated as working solutions only in supported and controlled scenarios:
- through a private VPN or local trusted network;
- with authentication;
- without publishing secrets;
- with documented risks and applicability boundaries.

Public RDP/AMT exposure and hidden access are considered only as rejected architecture options for risk analysis and for justifying the private VPN/IP-KVM route.
```

## Research claims and evidence status

| Claim | Evidence status | Current evidence |
| --- | --- | --- |
| AX210 works as the normal OS Wi-Fi adapter | Proven locally | Windows enumerates AX210 as `VEN_8086&DEV_2725`; normal Wi-Fi works |
| AX210 is not exposed by ME/AMT as OOB WLAN on this platform | Proven locally by current evidence | ME/AMT reports no installed WLAN hardware with AX210 installed |
| The same HP 840 G5 / Q78 / CSME 11.8 platform can expose supported WLAN hardware to ME/AMT | Proven locally | Intel 8265 control exposes Wireless Hardware ID `0x24FD` |
| The 8265 control proves full home WPA2-Personal AMT Wi-Fi | Not proven | AMT 11.8 did not accept WPA2-Personal/PSK profile creation |
| The practical owner route can still satisfy Windows + BIOS/pre-OS/off-state administration | Partially proven | Windows/VPN route is the OS path; IP-KVM and power-control physical gates remain the final practical validation |

## Hypotheses

| ID | Hypothesis | Result needed |
| --- | --- | --- |
| H1 | OS WLAN compatibility and AMT/OOB WLAN compatibility are separate layers | AX210 works in OS while AMT does not expose it as OOB WLAN |
| H2 | The AX210 failure is not generic AMT misconfiguration | Same-machine 8265 control is exposed by ME/AMT |
| H3 | AMT 11.8 home WPA2-Personal/PSK profile support is a separate blocker | 8265 is exposed but PSK profile creation fails or vendor confirms unsupported status |
| H4 | A supported external OOB route can replace the missing native AMT-over-AX210 function | IP-KVM video, USB HID, and power-control gates pass |
| H5 | Public/hidden management exposure is not required to meet the owner goal | Private VPN/RDP and IP-KVM route satisfies the access requirement with lower risk |

## Defense-ready evidence map

| Evidence class | File or result | Defense value |
| --- | --- | --- |
| AX210 baseline | `docs/ax210-baseline-2026-07-09.md` | Proves the replacement card works in Windows but not in ME/AMT |
| 8265 control | `docs/8265-control-2026-07-09.md` | Shows the same platform can expose a supported WLAN to ME/AMT |
| 8265 control interpretation | `docs/8265-control-interpretation-2026-07-09.md` | Prevents overstating the old-card result |
| AMT 11.8 PSK result | `docs/8265-wpa2-personal-psk-limitation-2026-07-09.md` | Identifies the separate home-network profile blocker |
| Scope and hygiene | `docs/supported-research-scope.md` | Defines permitted research and publication boundaries |
| Practical workaround | `docs/practical-workaround.md` | Documents the supported IP-KVM path |
| Manufacturer criteria | `docs/manufacturer-acceptance-criteria.md` | Defines what HP/Intel would need to close the case |

## Controlled architecture comparison

| Architecture | Working-solution status | Research handling |
| --- | --- | --- |
| AX210 + Tailscale/VPN + RDP | Supported Windows-level route | Valid working route for OS administration |
| AMT over supported module/profile | Supported only where platform/profile requirements are met | Test with supported tools and authentication only |
| External IP-KVM + power control | Supported external OOB route | Preferred practical route for BIOS/pre-OS/off-state |
| Public RDP/AMT exposure | Not selected | Discuss only as a rejected risk case |
| Hidden or uncontrolled access | Not selected | Discuss only as a rejected risk case |
| Modified ME/BIOS | Not selected | Out of scope for this supported route |

## Remaining practical validation

The publication is already a defensible compatibility case. To make it a complete working owner-admin implementation, the remaining tests are physical and supported:

1. Confirm external video is visible through the planned IP-KVM path at BIOS/pre-OS screens.
2. Confirm USB HID keyboard input works before Windows loads.
3. Confirm the selected power-control method can turn the laptop on from the required off state.
4. Confirm the IP-KVM remains reachable through the private network/VPN while the laptop is off.
5. Confirm Windows RDP is reachable only through the private VPN or trusted local network.
6. Record sanitized evidence without passwords, private IPs, MAC addresses, serial numbers, or recovery keys.

## Dissertation conclusion structure

The strongest conclusion should be framed as layered compatibility:

```text
The HP EliteBook 840 G5 can be modernized with AX210 for normal OS Wi-Fi.
However, this does not imply Intel ME/AMT OOB Wi-Fi compatibility.
On the tested Q78 / CSME 11.8 platform, AX210 is not exposed as AMT WLAN hardware.
The platform-era 8265 control proves that ME/AMT WLAN exposure can work on the same laptop,
but AMT 11.8 WPA2-Personal/PSK profile creation remains a separate blocker.
Therefore the supported owner-admin solution is split by layer:
AX210 + VPN/RDP for Windows, and external IP-KVM + power control for BIOS/pre-OS/off-state.
```
