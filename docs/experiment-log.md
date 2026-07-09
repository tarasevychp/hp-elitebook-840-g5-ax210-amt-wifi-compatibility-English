# Experiment log

Date: 2026-07-09

This log turns the compatibility investigation into a falsifiable engineering case. Each row records what was tested, what would be expected if AX210 were supported by the relevant layer, what was observed, and what conclusion follows.

## Current experiments

| ID | Experiment | Expected if AX210 path is supported | Observed result | Conclusion | Evidence status |
| --- | --- | --- | --- | --- | --- |
| E01 | Install AX210 and boot Windows | Windows enumerates AX210 as Intel WLAN hardware | AX210 appears as `VEN_8086&DEV_2725` | Physical installation and OS enumeration pass | Observed |
| E02 | Use AX210 with Windows driver | OS driver loads and normal Wi-Fi works | Windows uses AX210 normally | The replacement card is not generally defective | Observed |
| E03 | Inspect ME/AMT WLAN firmware target | ME/AMT reports an AX210/`DEV_2725`-class WLAN target, or a target known to support it | ME/AMT reports `0x24FD` / Intel Dual Band Wireless-AC 8265 class | Firmware manageability stack remains tied to platform-era WLAN support | Observed |
| E04 | Check ME/AMT WLAN hardware detection | ME/AMT detects the installed AX210 as OOB-capable WLAN hardware | ME/AMT reports no Intel WLAN card installed | AX210 is not exposed as an AMT-manageable WLAN device | Observed |
| E05 | Reason about AMT Wi-Fi profile binding | AMT Wi-Fi profile can bind to a firmware-visible AX210 interface | No AX210-backed AMT WLAN target is visible | Profile provisioning cannot solve a missing firmware-visible WLAN interface | Observed/inferred |
| E06 | Search for same-generation CSME 11.x AX210/WCOD evidence | A verified CSME 11.x donor or vendor package contains AX210/`DEV_2725` manageability support | No verified same-generation AX210/WCOD 2725 evidence found | No supportable firmware-native AX210 path is currently identified | Evidence review |
| E07 | Design practical remote access route | Owner can still control Windows and pre-OS/off-state through supported layers | VPN/RDP covers Windows; external IP-KVM plus power control covers BIOS/pre-OS/off-state if physical gates pass | The user goal can be achieved without native AMT-over-AX210 | Architecture validated; physical gate still pending |
| E08 | Install Intel 8265 on the same laptop and repeat ME/AMT checks | ME/AMT should expose 8265 as supported WLAN hardware | MEInfo reports Wireless Hardware ID `0x24FD` and Intel Dual Band Wireless-AC 8265 WLAN hardware | The platform can expose AMT WLAN hardware with supported 8265-class WLAN | Observed |
| E09 | Test AMT HTTP reachability with 8265 installed | AMT should expose at least the documented HTTP management port on the active Wi-Fi path | Port 16992 is open on localhost and active Wi-Fi address while Windows is running | 8265 enables a reachable AMT HTTP path in S0/running-OS state | Observed |
| E10 | Test authenticated AMT operations with 8265 installed | `AmtWifi --list`, `AmtNetwork`, `AmtFeatures`, and `AmtPower` should work with valid local AMT credentials | Local Intel ME credentials work; authenticated read operations succeed | AMT credential blocker resolved | Observed |
| E11 | Test WPA2-Personal/PSK AMT Wi-Fi profile creation with 8265 installed | A WPA2-Personal firmware profile would be stored if supported | All PSK add variants failed; no Wi-Fi profiles stored | WPA2-Personal/PSK profile creation is not proven and is likely unsupported on AMT 11.8 | Observed |
| E12 | Interpret the 8265 control boundary | The old card would prove the whole native AMT Wi-Fi workflow if hardware visibility were the only blocker | 8265 proved hardware visibility, but PSK profile creation still failed | The old card solves the firmware hardware-detection layer, not the full home WPA2-Personal AMT Wi-Fi workflow | Observed/inferred |

## Same-machine control experiment

The strongest A/B control on the same HP EliteBook 840 G5 has now partially completed:

| Control step | Purpose | Expected result |
| --- | --- | --- |
| Reinstall a known platform-supported Intel 8265/8260 vPro WLAN module | Establish the positive baseline for this exact laptop, BIOS, and CSME generation | Completed with Intel 8265: ME/AMT exposes Wireless Hardware ID `0x24FD` |
| Save sanitized ME/AMT WLAN evidence with the supported module installed | Prove the platform can expose OOB WLAN with supported hardware | Completed for hardware detection |
| Reinstall AX210 and repeat the same read-only checks | Isolate the difference to the WLAN generation/support matrix | Windows should see AX210, while ME/AMT should again fail to expose it as OOB WLAN |

The collected A/B evidence now shows:

```text
Same laptop + same BIOS + same CSME generation + supported 8265 => AMT WLAN hardware visible
Same laptop + same BIOS + same CSME generation + AX210 => AMT WLAN not visible
```

That would demonstrate that the blocking layer is not generic AMT misconfiguration, but replacement-WLAN manageability compatibility.

The remaining A/B work is no longer AMT credential verification. The remaining gap is that WPA2-Personal/PSK profile creation failed on AMT 11.8, so full native pre-OS/off-state AMT Wi-Fi would need an AMT-supported enterprise profile path or vendor tooling.

The 8265 control should therefore be described as a hardware-detection control, not as proof that the original card fully restores native AMT Wi-Fi in a home WPA2-Personal environment.

## If the original module is unavailable

If a supported 8265/8260 vPro WLAN module is not available, the publication should state that the positive control is pending. The current evidence still supports the AX210 incompatibility conclusion, but the exact same-machine positive baseline remains unproven.

In that case, useful substitutes are:

- a second HP EliteBook 840 G5 with original vPro WLAN still installed;
- another owner-submitted reproduction with the same Q78 / CSME 11.8 generation;
- vendor documentation that confirms the original supported AMT WLAN module list;
- service manual evidence identifying the platform-era WLAN module family.

## Publication rule for experiment evidence

Publish only sanitized values needed to reproduce the technical conclusion:

- laptop model and platform family;
- BIOS family/version;
- ME/CSME version;
- WLAN model and PCI ID;
- AMT WLAN firmware ID/label;
- AMT WLAN detected/not detected result;
- OS driver version and OS-visible result.

Do not publish serial numbers, MAC addresses, Wi-Fi keys, account names, recovery keys, private IP topology, or full firmware dumps.
