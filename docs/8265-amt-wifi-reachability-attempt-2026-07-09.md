# 8265 AMT Wi-Fi reachability and binding attempt

Date: 2026-07-09

Scope: read-only and supported-configuration testing with Intel Dual Band Wireless-AC 8265 installed in the same HP EliteBook 840 G5.

This document records the next step after the 8265 hardware-detection control: testing whether AMT networking and AMT Wi-Fi profile operations can be reached through the supported WLAN path.

## What is already proven

The same-machine hardware control is positive:

| Condition | Result |
| --- | --- |
| AX210 installed | Windows sees AX210, but ME/AMT reports no Intel WLAN card installed |
| 8265 installed | Windows sees 8265, and ME/AMT reports Wireless Hardware ID `0x24FD` / Intel Dual Band Wireless-AC 8265 |

This proves that the platform can expose WLAN hardware to ME/AMT when a supported 8265-class module is installed.

## Network reachability observed with 8265 installed

AMT TCP reachability was tested from the local machine while Windows was running and the 8265 Wi-Fi interface was active.

| Target | Port | Result |
| --- | --- | --- |
| Localhost | 16992 / AMT HTTP | Open |
| Localhost | 16993 / AMT TLS | Closed |
| Localhost | 16994 / redirection | Closed |
| Localhost | 16995 / TLS redirection | Closed |
| Localhost | 5900 / KVM | Closed |
| Active Wi-Fi address | 16992 / AMT HTTP | Open |
| Active Wi-Fi address | 16993 / AMT TLS | Closed |
| Active Wi-Fi address | 5900 / KVM | Closed |

This is a partial positive result only. Port 16992 was open while Windows was running, but the listener was owned by Intel LMS. That is useful for local AMT management in the running-OS state, but it is not a proof of pre-OS or off-state WLAN reachability.

## Authenticated AMT operations attempted

MeshCmd authenticated AMT operations were first attempted with manually entered credentials and failed. The credential issue was then corrected by using local AMT credentials retrieved through the Intel ME WMI provider. Those credentials were used only in memory.

| Operation | Result |
| --- | --- |
| `AmtWifi --list` | Succeeded; no Wi-Fi profiles stored |
| `AmtNetwork` | Succeeded; reported `--WIRED---` with DHCP enabled and link down |
| `AmtFeatures` | Succeeded |
| `AmtPower` | Succeeded; current power state was power on |
| `AmtWifi --add` | Failed for WPA2-Personal/PSK profile attempts |

The final `AmtWifi --add` behavior was:

```text
Failed to add wifi profile
No Wifi profiles stored
```

## Interpretation

This test does not invalidate the 8265 positive hardware control. It shows a separate remaining dependency:

```text
8265 AMT WLAN hardware visibility: proven
8265 AMT HTTP/LMS reachability in running OS state: partially proven
Authenticated AMT Wi-Fi profile list: proven
Authenticated WPA2-Personal/PSK profile add: failed
Pre-OS/off-state AMT Wi-Fi reachability: not yet proven
```

The next scientific step is not firmware modification. It is to choose a profile type that Intel AMT 11.8 can actually store:

1. Use an AMT-supported enterprise Wi-Fi profile path such as 802.1X/EAP-TLS with certificates and provisioning tooling, or obtain vendor confirmation of a supported profile method.
2. Add or verify a firmware-side AMT Wi-Fi profile using that supported method.
3. Reboot and test AMT reachability before Windows is available.
4. Test documented power-state behavior.

## Current conclusion

The study can now state that the cause is not a generic inability of this laptop to expose AMT WLAN hardware. With 8265 installed, firmware exposes WLAN hardware and authenticated local AMT commands work.

However, the full native 8265 AMT Wi-Fi management path over a WPA2-Personal home network is not proven. AMT 11.8 did not accept PSK Wi-Fi profile creation, and port 16992 reachability while Windows is running is not a pre-OS/off-state proof.
