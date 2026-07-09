# Vendor request to HP / Intel

## Summary

Please document or support the AMT/OOB WLAN compatibility boundary for:

```text
HP EliteBook 840 G5
HP Q78 BIOS family
Intel CSME 11.8
Intel Wi-Fi 6E AX210 replacement WLAN
```

## Observed issue

The Intel AX210 works in Windows, but Intel ME/AMT does not expose it as an out-of-band WLAN device.

Local read-only evidence shows AMT WLAN firmware targeting the older Intel Dual Band Wireless-AC 8265 class, while the installed AX210 is visible only to Windows.

## Requested outcome

Please provide one of the following:

1. An official signed HP/Intel firmware update that supports AX210 as AMT WLAN on HP EliteBook 840 G5 if the platform can support it.
2. A supported provisioning or compatibility path for modern Intel WLAN modules on this platform.
3. A clear public compatibility statement explaining that HP Q78 / CSME 11.8 cannot support AX210 as an AMT OOB WLAN device, if that is the technical limit.

The practical acceptance criteria are documented in [manufacturer-acceptance-criteria.md](manufacturer-acceptance-criteria.md).

## Requested documentation change

Please separate these two compatibility categories in public documentation:

| Category | Question it answers |
| --- | --- |
| OS WLAN compatibility | Does the WLAN module work in Windows/Linux with normal drivers? |
| AMT/OOB WLAN compatibility | Can Intel ME/AMT use the WLAN module before the OS or while the OS is unavailable? |

The current owner upgrade problem is caused by these categories appearing equivalent when they are not.

## Suggested vendor compatibility matrix

| Laptop | BIOS family | CSME generation | WLAN module | OS Wi-Fi supported | AMT/OOB Wi-Fi supported | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| HP EliteBook 840 G5 | Q78 | CSME 11.8 | Intel 8265 / 8260 class | Yes | Vendor to confirm | Platform-era support class |
| HP EliteBook 840 G5 | Q78 | CSME 11.8 | Intel AX210 | Yes | Vendor to confirm / current local evidence says not exposed | Replacement module works in OS but not in AMT evidence |

## Why this matters

The laptop remains useful and the WLAN module is physically replaceable. Without clear firmware-level compatibility documentation, owners can successfully upgrade Windows Wi-Fi while unexpectedly losing or failing to gain AMT Wi-Fi functionality.

Clear support policy would reduce wasted time, failed upgrades, and avoidable electronic waste.

## Supportability expectation

The requested solution should preserve the normal platform support model:

- signed vendor firmware;
- documented authentication and consent behavior;
- documented rollback and recovery behavior;
- clear lifecycle notes for owners who upgrade WLAN modules.
