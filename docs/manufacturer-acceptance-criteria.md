# Manufacturer acceptance criteria

This document defines what would count as a useful closure for HP, Intel, enterprise administrators, repair shops, and owners.

## Problem statement to close

On the tested HP EliteBook 840 G5 with HP Q78 / Intel CSME 11.8 firmware, Windows can use the Intel AX210 normally, but Intel ME/AMT does not expose AX210 as an out-of-band WLAN interface. The owner therefore cannot rely on native AMT-over-Wi-Fi through AX210 for BIOS/pre-OS/off-state management.

## Acceptable vendor outcomes

| Outcome | What it provides | Why it helps |
| --- | --- | --- |
| Official signed firmware support | HP/Intel provides a supported update path that exposes AX210 as AMT/OOB WLAN where technically possible | Solves the native manageability compatibility gap |
| Official limitation statement | HP/Intel confirms that Q78 / CSME 11.8 cannot support AX210 as AMT/OOB WLAN | Prevents owners and IT teams from wasting time on unsupported paths |
| Compatibility matrix | Vendor documents OS WLAN support separately from AMT/OOB WLAN support | Makes upgrade planning accurate before purchase |
| Diagnostic improvement | Tooling reports "replacement WLAN not supported for AMT/OOB on this platform" instead of ambiguous absence | Turns a hidden firmware boundary into an actionable message |
| Service guidance | Vendor explains supported WLAN replacement options and practical management alternatives | Reduces support burden and unnecessary laptop replacement |

## Minimal acceptance test for a real firmware-native fix

A real fix should pass this owner-visible test set on the target platform:

| Test | Required result |
| --- | --- |
| Windows AX210 enumeration | AX210 appears as `VEN_8086&DEV_2725` and works as normal Wi-Fi |
| ME/AMT WLAN hardware detection | ME/AMT exposes AX210 or an AX210-compatible WLAN target as managed hardware |
| AMT Wi-Fi profile binding | AMT can store and bind a Wi-Fi profile to the AX210-backed firmware WLAN interface |
| Pre-OS reachability | AMT remains reachable over Wi-Fi before the OS loads, according to documented power-state limits |
| Recovery behavior | Vendor documents rollback and recovery behavior for failed updates |
| Support boundary | Vendor states which BIOS/CSME versions, WLAN modules, and power states are covered |

## Evidence HP/Intel would need from owners

Vendors should not need private secrets or full firmware dumps to triage the issue. A useful owner report can be limited to:

- exact laptop model;
- BIOS family and version;
- ME/CSME full version;
- original WLAN module, if known;
- replacement WLAN model and PCI ID;
- OS driver version;
- AMT WLAN firmware ID/label;
- AMT WLAN hardware detected/not detected result;
- whether AMT Wi-Fi profile binding succeeds;
- whether BIOS/pre-OS/off-state reachability works.

## What would not close the case

The following responses would not answer the compatibility question:

- confirming only that AX210 works in Windows;
- linking only to generic AX210 OS drivers;
- describing AMT features without listing supported WLAN modules for this platform;
- treating AMT Wi-Fi and Windows Wi-Fi as the same compatibility layer;
- suggesting a full laptop replacement without documenting the firmware-level limitation.
