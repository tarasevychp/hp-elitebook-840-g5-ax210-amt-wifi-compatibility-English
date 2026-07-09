# Call for independent replication

This case becomes more useful when other owners and administrators can reproduce or falsify it on comparable hardware.

## What to replicate

The key question is not whether AX210 works in Windows. The key question is whether the platform firmware exposes AX210 as Intel AMT out-of-band WLAN hardware.

Replication reports should answer:

1. Does the operating system see and use AX210?
2. Does ME/AMT detect the installed WLAN as managed OOB hardware?
3. Can an AMT Wi-Fi profile bind to that WLAN?
4. Does AMT remain reachable over Wi-Fi before the operating system loads?
5. Does behavior change when reinstalling a platform-era supported vPro WLAN module?

## Most valuable replication types

| Replication type | Value |
| --- | --- |
| Same model, original 8265/8260 vPro WLAN | Establishes the positive baseline for HP EliteBook 840 G5 / Q78 / CSME 11.8 |
| Same model, AX210 replacement | Confirms or falsifies the AX210 negative result |
| Same CSME 11.8 generation, different vendor | Shows whether the limitation is HP-specific or generation-wide |
| Newer CSME generation with AX210 | Helps identify where AX210 manageability support appears |
| Fleet/admin report | Shows operational impact when WLAN upgrades are performed at scale |

## Suggested report format

Use [reproduction-template.md](reproduction-template.md) and attach sanitized evidence only.

Useful evidence includes:

- BIOS family/version;
- ME/CSME version;
- WLAN model and PCI ID;
- OS driver version;
- AMT WLAN firmware ID/label;
- ME/AMT WLAN detected/not detected line;
- AMT Wi-Fi profile binding result;
- power-state reachability result.

## How replication can change the conclusion

| New evidence | Effect on conclusion |
| --- | --- |
| Supported 8265/8260 module works in AMT on the same laptop | Strengthens the conclusion that AX210 is the compatibility boundary |
| AX210 works as AMT WLAN on the same Q78 / CSME 11.8 platform with official vendor firmware | Changes the conclusion and identifies a support path |
| AX210 works only on newer CSME generations | Supports a generation-bound compatibility explanation |
| No WLAN works in AMT on the same laptop | Reopens the possibility of platform provisioning or BIOS configuration error |

## Issue title examples

```text
Replication: HP EliteBook 840 G5 / Q78 / CSME 11.8 / 8265 vPro
Replication: HP EliteBook 840 G5 / Q78 / CSME 11.8 / AX210
Replication: CSME 11.8 platform / AX210 / AMT WLAN not exposed
Replication: AX210 AMT WLAN works on newer CSME generation
```
