# 8265 WPA2-Personal / PSK AMT profile result

Date: 2026-07-09

Scope: supported 8265 WLAN module installed, AMT credentials verified through the local Intel ME WMI provider, and AMT Wi-Fi profile creation attempted for a WPA2-Personal network.

## Why this test was needed

The AX210 investigation originally focused on whether the replacement AX210 could become an AMT out-of-band WLAN device. The same-machine 8265 control proved that the HP EliteBook 840 G5 / Q78 / CSME 11.8 platform can expose WLAN hardware to ME/AMT when the supported Intel 8265-class module is installed.

That was still not enough to prove the full native AMT Wi-Fi workflow. The next question was:

```text
Can this supported 8265 path store a firmware-side Wi-Fi profile for a normal WPA2-Personal home network?
```

## Local Wi-Fi profile type

The active Windows Wi-Fi profile was checked without printing the Wi-Fi key.

| Check | Result |
| --- | --- |
| Authentication | WPA2-Personal |
| Cipher | GCMP / CCMP reported by Windows profile data |
| Security key | Present |
| Published SSID / key | No |

This is a WPA2-Personal / PSK scenario.

## AMT credential status

The earlier manual-password failure was not the final blocker. Local AMT credentials were retrieved through the Intel ME WMI provider and used only in memory for MeshCmd.

| Operation | Result |
| --- | --- |
| `GetLocalAdminCredentials` through `root\Intel_ME` | Succeeded |
| `AmtWifi --list` | Succeeded |
| `AmtNetwork` | Succeeded |
| `AmtFeatures` | Succeeded |
| `AmtPower` | Succeeded |

This means the later profile-add failure is not explained by an invalid AMT password.

## AMT state observed with valid local credentials

| Check | Result |
| --- | --- |
| AMT Wi-Fi profiles before add | No profiles stored |
| AMT network view | `--WIRED---`; DHCP enabled; link down |
| AMT features | User consent none; SOL/IDER/KVM enabled; redirection port disabled |
| AMT power query | Current power state: power on |

## WPA2-Personal profile add attempts

Multiple PSK profile variants were attempted and all failed.

| Attempt | Result |
| --- | --- |
| WPA2 / CCMP / PSK | Failed to add Wi-Fi profile |
| WPA2 / TKIP / PSK | Failed to add Wi-Fi profile |
| MeshCmd defaults with PSK | Failed to add Wi-Fi profile |
| Explicit priority + WPA2 / CCMP / PSK | Failed to add Wi-Fi profile |
| Explicit priority + WPA2 / TKIP / PSK | Failed to add Wi-Fi profile |
| WPA / CCMP / PSK | Failed to add Wi-Fi profile |
| WPA / TKIP / PSK | Failed to add Wi-Fi profile |

After every attempt, `AmtWifi --list` still reported:

```text
No Wifi profiles stored
```

## Interpretation

This is not an AX210 problem, and it is not explained by the earlier manual credential failure. The supported 8265 module is visible to ME/AMT, and authenticated local AMT commands work, but firmware-side WPA2-Personal/PSK profile creation does not succeed on this AMT 11.8 platform.

Intel's AMT implementation guide for adding a wireless profile states that PSK support was removed in Intel AMT release 11.0. This platform is Intel AMT / CSME 11.8.

That gives a stronger explanation for the observed behavior:

```text
8265 AMT WLAN hardware visibility: proven
AMT local credentialed access: proven
WPA2-Personal / PSK firmware profile creation on AMT 11.8: failed and likely unsupported
Full native AMT Wi-Fi pre-OS/off-state over a home WPA2-Personal network: not proven
```

## Reachability caveat

Port 16992 was open while Windows was running, but the listener was owned by Intel LMS on Windows. That is useful for local AMT management through the running OS, but it is not sufficient proof of pre-OS or off-state WLAN reachability.

The remaining proof would require one of these paths:

- an AMT-supported enterprise Wi-Fi profile path such as 802.1X/EAP-TLS with appropriate certificates and provisioning tooling;
- vendor/Intel tooling that supports the required AMT 11.8 wireless profile type;
- a separate remote test from another machine while Windows is unavailable;
- the practical external IP-KVM plus power-control architecture.

## Result for the article

The study should not claim that a native 8265 AMT Wi-Fi workflow was fully proven for a WPA2-Personal home network.

The correct statement is:

```text
The 8265 control proves firmware-visible AMT WLAN hardware on this platform.
It does not prove full AMT Wi-Fi pre-OS/off-state management over WPA2-Personal,
because AMT 11.8 did not accept PSK Wi-Fi profile creation.
```

Source:

- Intel AMT Implementation and Reference Guide, "Add a Wireless Profile": https://software.intel.com/sites/manageability/AMT_Implementation_and_Reference_Guide/WordDocuments/addawirelessprofile.htm
