# 8265 control interpretation: what it proves and what it does not prove

Date: 2026-07-09

Scope: scientific interpretation of the same-machine Intel 8265 control after the AX210 baseline.

## Why the 8265 control was necessary

The original AX210 question had two possible explanations:

| Possible explanation | What it would mean |
| --- | --- |
| General AMT/WLAN misconfiguration | AMT would fail with any WLAN module, including the platform-era vPro module. |
| Replacement-WLAN compatibility boundary | AMT would expose the platform-era 8265/8260 class, but not the AX210. |

The 8265 control was introduced to separate these explanations. It was not meant to prove the full home-network remote-management workflow by itself. It was meant to answer a narrower firmware question:

```text
Can this exact HP EliteBook 840 G5 / Q78 / CSME 11.8 platform expose a WLAN device to ME/AMT at all?
```

## What the control proved

With Intel Dual Band Wireless-AC 8265 installed in the same laptop:

| Layer | Result |
| --- | --- |
| Windows hardware detection | 8265 present and active |
| ME/AMT WLAN firmware target | `0x24FD` / Intel Dual Band Wireless-AC 8265 |
| ME/AMT WLAN hardware detection | Wireless Hardware ID `0x24FD`; Intel 8265 WLAN hardware exposed |
| Local AMT authenticated read operations | Succeeded |

This proves that the platform can expose a supported platform-era WLAN module to ME/AMT. Therefore the AX210 result is not explained by a generic inability of the laptop to expose AMT WLAN hardware.

## What the control did not prove

The 8265 control did not prove full native AMT Wi-Fi remote management over the tested home network.

The tested network was WPA2-Personal / PSK. Multiple authenticated attempts to add a firmware-side PSK Wi-Fi profile failed, and no AMT Wi-Fi profile was stored.

Intel's AMT wireless-profile documentation states that PSK support was removed in Intel AMT release 11.0. This platform is AMT / CSME 11.8.

## Updated scientific model

The result is not one blocker. It is two different blockers at two different layers.

| Blocker | Affects AX210? | Affects 8265? | Meaning |
| --- | --- | --- | --- |
| Firmware WLAN hardware visibility | Yes | No in this control | AX210 is not exposed as AMT WLAN; 8265 is exposed. |
| WPA2-Personal / PSK profile support on AMT 11.8 | Not testable until WLAN is exposed | Yes in this control | Even with supported WLAN hardware, a home PSK profile was not accepted. |

This means the original assumption must be corrected:

```text
Old assumption:
  Reinstalling the native 8265 should prove full AMT Wi-Fi management.

Corrected conclusion:
  Reinstalling the 8265 proves firmware-visible WLAN hardware, but full AMT Wi-Fi management also depends on an AMT-supported wireless profile type and provisioning path.
```

## Practical consequence

Returning to the platform-era 8265 is useful for isolating the hardware compatibility layer. It does not, by itself, prove that a normal WPA2-Personal home network can be used for pre-OS/off-state AMT Wi-Fi on AMT 11.8.

A complete native AMT Wi-Fi proof would need one of the following:

- an AMT-supported enterprise Wi-Fi profile path, such as 802.1X/EAP-TLS with the required certificate and provisioning setup;
- vendor or Intel tooling that documents a supported AMT 11.8 wireless-profile method for this platform;
- a vendor statement confirming that WPA2-Personal/PSK firmware profiles are not supported on this AMT generation;
- an independent reproduction showing a fully stored AMT Wi-Fi profile and pre-OS/off-state reachability on this same platform generation.

## Main conclusion for the article

The AX210 finding remains valid:

```text
AX210 works in Windows but is not exposed by ME/AMT as OOB WLAN.
```

The 8265 finding adds a second, more general result:

```text
The supported 8265 is exposed by ME/AMT, but AMT 11.8 did not accept a WPA2-Personal/PSK firmware profile.
```

The research should therefore avoid saying "the original card solves AMT Wi-Fi." The accurate statement is:

```text
The original 8265-class card solves the firmware hardware-detection layer, not the full home-network AMT Wi-Fi workflow.
```
