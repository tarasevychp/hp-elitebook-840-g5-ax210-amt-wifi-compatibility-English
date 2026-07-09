# HP EliteBook 840 G5 + Intel AX210: why Windows Wi-Fi works but AMT/OOB Wi-Fi does not

Language edition: English

Ukrainian edition: https://github.com/tarasevychp/hp-elitebook-840-g5-ax210-amt-wifi-compatibility-Ukrainian

Status: `TECHNICAL_COMPATIBILITY_CASE_STUDY`

Date: 2026-07-09

## Abstract

This article documents a compatibility investigation on an owner-controlled HP EliteBook 840 G5 after replacing the original vPro-era WLAN module with an Intel Wi-Fi 6E AX210.

The upgrade works normally in Windows: the operating system sees the AX210, loads a current Intel driver, and uses it as a normal Wi-Fi adapter. The problem appears below the operating system, in Intel ME/AMT out-of-band management. On this platform, Intel CSME 11.8 / HP Q78 firmware still exposes an older WLAN firmware target for the Intel Dual Band Wireless-AC 8265 class, but does not expose AX210 as an AMT-manageable wireless interface.

The practical result is:

- Windows Wi-Fi: works with AX210.
- Windows remote administration: works through VPN/Tailscale + RDP.
- Intel AMT native Wi-Fi OOB with AX210: not verified and currently unsupported by local evidence.
- BIOS/pre-OS/off-state remote control over Wi-Fi: should be implemented with an external IP-KVM and separate power-control method unless HP/Intel provide an official signed firmware path.

This is a right-to-repair and e-waste compatibility issue: the hardware can be physically upgraded, but the lower firmware management layer remains tied to the platform-era WLAN support matrix.

## Scope

This article is written as an owner-controlled compatibility study, not as a firmware-modification guide. The supported research frame is:

| Area | Scope used here |
| --- | --- |
| Diagnostics | Read-only inspection and supported-tool output |
| Windows administration | Tailscale/private VPN plus RDP |
| AMT testing | Supported AMT modes with authenticated local tooling |
| BIOS/pre-OS/off-state access | External IP-KVM plus owner-controlled power method |
| Evidence publication | Sanitized tables and conclusions without private credentials or network secrets |

The practical goal is to identify what works, what does not work, and what vendors should document or support. Full scope reference: [supported-research-scope.md](supported-research-scope.md).

## Research question

Can a modern Intel AX210 WLAN module, installed in an HP EliteBook 840 G5 with HP Q78 / Intel CSME 11.8 firmware, be used as the native Intel AMT out-of-band Wi-Fi interface?

The investigation also asked:

- whether the failure is in the OS driver layer or below it;
- whether ME/AMT exposes the installed AX210 as manageable WLAN hardware;
- whether same-generation CSME 11.x evidence suggests an AX210 firmware-native support path;
- what practical remote-control architecture still achieves the owner goal if native AMT-over-AX210 is not available.

## Methodology

The work was performed as a read-only compatibility investigation plus a practical remote-access design exercise.

| Method | Purpose | Evidence class |
| --- | --- | --- |
| Windows hardware inspection | Confirm that AX210 is installed and OS-visible | PnP / PCI / driver evidence |
| ME/AMT inspection | Compare OS-visible WLAN with firmware-visible WLAN | MEInfo-derived WLAN firmware and hardware status |
| Firmware evidence review | Look for same-generation CSME 11.x AX210 support evidence | Static/read-only evidence review |
| Remote-access architecture design | Preserve the owner goal without unsupported firmware assumptions | Tailscale/RDP, IP-KVM, power-control gate model |

The investigation produced a negative firmware-native result, but a negative result is still useful: it narrows the failure layer and identifies what vendors should document.

## Visual executive summary

The core finding is a split-brain compatibility result: one physical Wi-Fi upgrade has two very different outcomes depending on which software/firmware layer tries to use it.

```mermaid
flowchart TB
    A["Owner replaces platform-era WLAN with Intel AX210"] --> B["Operating system path"]
    A --> C["Firmware management path"]

    B --> D["Windows enumerates PCI device DEV_2725"]
    D --> E["Intel AX210 driver loads"]
    E --> F["Normal Wi-Fi works"]

    C --> G["Intel ME / AMT CSME 11.8 WLAN stack"]
    G --> H["Firmware WLAN target remains 0x24FD / Intel 8265 class"]
    H --> I["AX210 is not exposed as AMT WLAN"]
    I --> J["AMT Wi-Fi profile has no AX210-backed interface"]

    F --> K["Result: OS upgrade succeeds"]
    J --> L["Result: AMT/OOB Wi-Fi path is blocked"]
```

## One-screen result table

| Layer | What it tries to do | Local result | Meaning |
| --- | --- | --- | --- |
| Physical upgrade | Install Intel AX210 in the laptop | Done | The module is physically usable by the system. |
| Windows device model | Enumerate AX210 as PCI Wi-Fi hardware | PASS | Windows sees `VEN_8086&DEV_2725`. |
| Windows driver stack | Use AX210 as normal Wi-Fi | PASS | OS Wi-Fi upgrade succeeds. |
| Intel ME / AMT WLAN stack | Use the WLAN for out-of-band management | FAIL | ME/AMT does not expose AX210 as managed WLAN. |
| AMT Wi-Fi profile | Bind firmware Wi-Fi profile to the WLAN | No usable target | Profile tooling cannot fix missing firmware-level device support. |
| Practical remote administration | Control Windows remotely | PASS with VPN/RDP route | Normal OS administration can be solved safely. |
| BIOS/pre-OS/off-state control | Control the laptop when Windows is absent | Needs external OOB route | IP-KVM plus power control is the practical path. |

## Hardware and software environment

| Component | Observed value |
| --- | --- |
| Laptop | HP EliteBook 840 G5 |
| BIOS family | HP Q78 |
| BIOS version | Q78 Ver. 01.31.00 |
| CPU | Intel Core i7-8650U |
| ME firmware | Intel CSME 11.8.97.4739 LP |
| Original platform WLAN class | Intel Dual Band Wireless-AC 8265 / 8260 era |
| Installed replacement WLAN | Intel Wi-Fi 6E AX210 160MHz |
| AX210 PCI ID observed in Windows | `PCI\VEN_8086&DEV_2725&SUBSYS_00248086&REV_1A` |
| Windows AX210 driver observed locally | 24.50.0.4, dated 2026-05-20 |
| AMT WLAN firmware target observed locally | `0x24FD` |
| AMT WLAN firmware label observed locally | Intel Dual Band Wireless-AC 8265 |
| AMT view of installed WLAN hardware | No Intel WLAN card installed |

## Layered compatibility model

Manufacturers and developers should treat WLAN upgrade compatibility as a layered result, not a single yes/no answer.

```mermaid
flowchart LR
    H["Replaceable WLAN module"] --> OS["OS driver compatibility"]
    H --> FW["Firmware manageability compatibility"]

    OS --> OS1["PCI enumeration"]
    OS1 --> OS2["Driver loads"]
    OS2 --> OS3["Windows/Linux Wi-Fi works"]

    FW --> FW1["ME/CSME WLAN firmware support"]
    FW1 --> FW2["AMT detects WLAN hardware"]
    FW2 --> FW3["AMT Wi-Fi profile can bind"]
    FW3 --> FW4["OOB Wi-Fi works before OS"]

    OS3 --> OK["AX210 passes OS path"]
    FW1 --> OLD["Observed target: 0x24FD / Intel 8265 class"]
    OLD --> STOP["AX210 not exposed to AMT"]
```

This model is the reason a vendor compatibility matrix should have at least two columns: OS WLAN support and AMT/OOB WLAN support.

## The actual problem

Intel AMT is not just a Windows driver feature. AMT out-of-band networking depends on Intel ME firmware and the platform firmware path. That means a WLAN adapter can be fully functional in Windows and still be invisible to AMT as an out-of-band management device.

That is what this HP EliteBook 840 G5 case shows:

- Windows detects the AX210.
- Windows can use AX210 normally.
- Intel ME/AMT does not expose the AX210 as its wireless management interface.
- AMT tooling therefore has no usable AX210-backed WLAN interface to attach a firmware Wi-Fi profile to.

The symptom is not "missing Windows Wi-Fi driver". The symptom is "firmware-level manageability does not recognize the new WLAN module as an AMT OOB WLAN device".

## End-user journey and hidden failure point

The confusing part for an owner is that the visible upgrade appears successful before the hidden manageability limitation appears.

```mermaid
flowchart TB
    A["User buys modern Intel AX210"] --> B["Installs module"]
    B --> C["Windows boots"]
    C --> D["Wi-Fi works"]
    D --> E["User expects remote manageability to use Wi-Fi too"]
    E --> F["AMT tooling cannot expose AX210 WLAN"]
    F --> G["User discovers OS compatibility and OOB compatibility are different"]
    G --> H["Decision: supported vendor update, supported old WLAN, wired AMT bridge, or external IP-KVM"]
```

| User expectation | What actually happens | Why it is hard to predict before purchase |
| --- | --- | --- |
| "It is an Intel Wi-Fi card, so Intel AMT should use it." | Windows uses it; ME/AMT does not expose it. | AMT support is tied to platform firmware, not only the WLAN vendor. |
| "A newer module should be backward compatible." | The OS path is compatible; the firmware OOB path is not proven compatible. | Public specs usually focus on OS support, not legacy ME WLAN stacks. |
| "A driver update should fix it." | Driver update helps Windows, not ME firmware. | AMT Wi-Fi is below the OS driver model. |
| "BIOS/pre-OS access over Wi-Fi should follow the upgraded Wi-Fi." | It does not without firmware support. | Pre-OS networking is controlled by platform firmware and ME/AMT. |

## Evidence summary

Local read-only evidence produced the following conclusions:

| Evidence area | Result |
| --- | --- |
| Windows-visible AX210 | PASS |
| AX210 present as PCI device | PASS |
| AMT/ME firmware WLAN target | 8265-class / `0x24FD` |
| AX210 visible to ME/AMT as WLAN hardware | FAIL |
| Host ME read/write access | Disabled |
| CSME 11.x AX210/WCOD 2725 donor evidence | Not found |
| CSME 14/15 newer AX210 evidence | Exists as research material, not a proven CSME 11.8 drop-in path |
| Firmware-native AX210 AMT status | `RESEARCH_ONLY_DO_NOT_FLASH` |

Latest AX210 baseline evidence is recorded in [ax210-baseline-2026-07-09.md](ax210-baseline-2026-07-09.md).
Same-machine 8265 control evidence is recorded in [8265-control-2026-07-09.md](8265-control-2026-07-09.md).
8265 AMT reachability/profile-binding attempt is recorded in [8265-amt-wifi-reachability-attempt-2026-07-09.md](8265-amt-wifi-reachability-attempt-2026-07-09.md).
8265 WPA2-Personal/PSK profile result is recorded in [8265-wpa2-personal-psk-limitation-2026-07-09.md](8265-wpa2-personal-psk-limitation-2026-07-09.md).

Important local report statuses:

```text
hardware-firmware-readonly-snapshot-current.md => READ_ONLY_AX210_WINDOWS_ONLY_AMT_WLAN_NOT_EXPOSED
ax210-firmware-project-readiness-2026-07-08-current.md => RESEARCH_ONLY_DO_NOT_FLASH
wifi-only-goal-dashboard-current.md => NOT_COMPLETE_WAITING_FOR_PHYSICAL_GATE_RECORD
```

## Interpretation of the negative result

The investigation did not prove a working native AX210 AMT Wi-Fi path on HP Q78 / CSME 11.8. That negative result is the central finding, because it rules out several simpler explanations.

| Hypothesis | Result | Reason |
| --- | --- | --- |
| The AX210 is not installed correctly | Rejected | Windows enumerates and uses the adapter. |
| The Windows driver is the blocking layer | Rejected | The OS Wi-Fi path works. |
| Any working Intel WLAN can be used by AMT | Rejected for this platform | ME/AMT does not expose AX210 as WLAN hardware. |
| AMT Wi-Fi profile provisioning is sufficient | Rejected for this case | The firmware-visible AX210 interface is missing. |
| The owner goal requires native AMT-over-AX210 | Rejected as a practical requirement | External IP-KVM can provide BIOS/pre-OS/off-state control. |

## Falsifiable experiment log

The case is strongest when it is framed as a set of tests that another owner, vendor, or administrator can repeat.

| ID | Experiment | Expected if AX210 is supported by the layer | Observed result | Conclusion |
| --- | --- | --- | --- | --- |
| E01 | Install AX210 and boot Windows | AX210 enumerates as Intel WLAN hardware | AX210 appears as `VEN_8086&DEV_2725` | Physical installation and OS enumeration pass |
| E02 | Use AX210 with Windows driver | Normal Wi-Fi works | Windows uses AX210 normally | The card is not generally unusable |
| E03 | Inspect ME/AMT WLAN firmware target | ME/AMT reports AX210-compatible WLAN support | ME/AMT reports `0x24FD` / Intel 8265 class | Firmware manageability stack remains platform-era |
| E04 | Check ME/AMT WLAN hardware detection | ME/AMT detects AX210 as OOB WLAN hardware | ME/AMT reports no Intel WLAN card installed | AX210 is not exposed as AMT-manageable WLAN |
| E05 | Evaluate AMT Wi-Fi profile binding | Profile can bind to AX210-backed firmware WLAN | No AX210-backed target is visible | Profile setup cannot fix missing firmware hardware exposure |
| E06 | Review same-generation CSME 11.x AX210/WCOD evidence | Verified CSME 11.x AX210 support path exists | No verified donor evidence found | No supportable native AX210 path identified |
| E07 | Install Intel 8265 on the same laptop and repeat ME/AMT checks | ME/AMT should expose 8265 as supported WLAN hardware | MEInfo reports Wireless Hardware ID `0x24FD` and Intel Dual Band Wireless-AC 8265 WLAN hardware | The platform can expose AMT WLAN hardware with supported 8265-class WLAN |

Full log: [experiment-log.md](experiment-log.md)

## The decisive control experiment

The strongest proof is a same-machine control experiment with a known supported platform-era vPro WLAN module.

```mermaid
flowchart TB
    A["Same HP EliteBook 840 G5 / Q78 / CSME 11.8"] --> B["Supported 8265/8260 vPro WLAN"]
    A --> C["AX210 replacement WLAN"]

    B --> D["ME/AMT WLAN should be detected if platform configuration is valid"]
    C --> E["ME/AMT does not expose AX210 by current evidence"]

    D --> F["Positive control"]
    E --> G["Negative AX210 result"]

    F --> H["Compatibility boundary isolated to WLAN generation / firmware support"]
    G --> H
```

This control answers a critical scientific question: is the failure caused by general AMT provisioning/configuration, or specifically by the AX210 replacement being outside the CSME 11.8 AMT WLAN support matrix?

| Control condition | Observed result |
| --- | --- |
| Intel 8265 installed on this same laptop | ME/AMT exposes Wireless Hardware ID `0x24FD` and Intel 8265 WLAN hardware |
| AX210 installed on this same laptop | ME/AMT reports no Intel WLAN card installed |

With this A/B result, the report becomes a controlled hardware/firmware compatibility case:

```text
Same laptop + supported 8265 => AMT WLAN hardware visible
Same laptop + AX210 => AMT WLAN hardware not visible
```

Control evidence: [8265-control-2026-07-09.md](8265-control-2026-07-09.md)

The control is not complete at the full management-workflow layer. With 8265 installed, local AMT credentials work and authenticated `AmtWifi --list`, `AmtNetwork`, `AmtFeatures`, and `AmtPower` queries succeed. However, WPA2-Personal/PSK profile creation failed across multiple variants. Intel's AMT wireless-profile documentation states that PSK support was removed in AMT 11.0; this platform is AMT/CSME 11.8. That leaves WPA2-Personal native AMT Wi-Fi pre-OS/off-state management unproven and likely unsupported on this platform.

This changes the scientific framing. Returning to the original/platform-era card was not proof that the entire remote-management workflow would work. It was a control designed to isolate one layer: whether this laptop can expose supported WLAN hardware to ME/AMT at all.

| Layer under test | 8265 result | AX210 result | Scientific meaning |
| --- | --- | --- | --- |
| Firmware WLAN hardware visibility | Exposed as Intel 8265 / `0x24FD` | Not exposed as installed AMT WLAN hardware | AX210 has a firmware hardware-compatibility problem on this platform. |
| Authenticated local AMT operations | Work with local credentials | Not the main blocker for AX210 hardware detection | Manual credential failure was not the root cause. |
| WPA2-Personal/PSK firmware profile | Failed on AMT 11.8 | Not testable because AX210 is not exposed | The full home-network AMT Wi-Fi workflow is not proven even with the supported 8265. |

The conclusion is therefore two-part, not one-part:

```text
AX210 problem:
  ME/AMT does not expose AX210 as OOB WLAN hardware.

Home WPA2-Personal problem:
  AMT 11.8 did not accept PSK Wi-Fi profile creation even with 8265 installed.
```

Detailed interpretation: [8265-control-interpretation-2026-07-09.md](8265-control-interpretation-2026-07-09.md)

## Evidence-to-conclusion map

| Evidence | Observation | Conclusion it supports |
| --- | --- | --- |
| Windows PnP / PCI evidence | AX210 appears as `VEN_8086&DEV_2725` | The replacement module is installed and visible to the OS. |
| Windows driver evidence | AX210 driver is present and current | The normal OS driver path is not the root problem. |
| ME/AMT WLAN firmware target | `0x24FD` / Intel 8265 class | The firmware WLAN stack still points at platform-era WLAN support. |
| ME/AMT WLAN hardware status | No Intel WLAN card installed | ME/AMT does not expose AX210 as the OOB WLAN device. |
| Same-generation CSME 11.x AX210 donor search | No verified CSME 11.x AX210/WCOD 2725 donor evidence | There is no evidence of a safe drop-in firmware-native AX210 path. |
| Host ME read/write access | Disabled | Windows-side firmware modification is not a supported live path. |

## Expected vs observed behavior

| Area | Expected | Observed | Impact |
| --- | --- | --- | --- |
| OS Wi-Fi after module replacement | Modern Intel WLAN works with normal OS driver support | AX210 works in Windows | Basic upgrade succeeds |
| AMT/OOB WLAN visibility | Vendor documentation clearly states whether the replacement WLAN is AMT-capable on this platform | ME/AMT does not expose AX210 as AMT WLAN | Owner cannot provision AMT Wi-Fi for AX210 |
| AMT Wi-Fi profile binding | AMT Wi-Fi profile can bind to a supported firmware-visible WLAN interface | No AX210-backed AMT WLAN interface is visible | Firmware Wi-Fi profile has no usable AX210 target |
| AMT 11.8 home Wi-Fi profile support | A supported 8265 module can store a WPA2-Personal/PSK firmware profile | PSK profile creation failed with 8265 installed | The old card proves hardware visibility, not full home PSK AMT Wi-Fi support |
| Upgrade planning | OS WLAN support and AMT/OOB WLAN support are documented separately | Compatibility boundary is not obvious before the upgrade | Users can buy working OS hardware that still fails the manageability goal |

## Manufacturer-useful data format

To make this issue actionable for vendors, compatibility reports should include:

- laptop model and platform family;
- BIOS family and version;
- ME/CSME full version;
- original WLAN module, if known;
- replacement WLAN model and PCI ID;
- OS driver version and OS-level result;
- AMT WLAN firmware micro-code ID and label;
- AMT-detected WLAN hardware result;
- whether AMT Wi-Fi profile creation and binding works;
- clear expected/observed behavior;
- sanitized evidence only.

See:

- [compatibility-matrix.md](compatibility-matrix.md)
- [sanitized-evidence-bundle.md](sanitized-evidence-bundle.md)
- [reproduction-template.md](reproduction-template.md)

## Stakeholder relevance

| Stakeholder | Why this case matters | Useful action |
| --- | --- | --- |
| Laptop manufacturer | Modular WLAN upgrades can create undocumented manageability loss. | Publish AMT/OOB WLAN compatibility matrices per platform/BIOS/CSME generation. |
| Firmware vendor / Intel ME owner | OS support and ME firmware support diverge for modern replacement WLAN modules. | Document which CSME generations can manage which WLAN device families. |
| Driver developer | A working OS driver can hide a lower-layer firmware compatibility gap. | Expose clearer diagnostics that separate OS Wi-Fi health from AMT/OOB WLAN health. |
| IT administrator | Remote management planning can fail after a seemingly successful WLAN upgrade. | Validate AMT/OOB WLAN before approving fleet-wide WLAN replacement. |
| Repair community | Owners need repeatable evidence, not folklore. | Collect sanitized matrices and reproducible reports. |
| Policy / sustainability audience | Undocumented firmware coupling discourages small upgrades and increases replacement pressure. | Treat firmware-level upgrade compatibility as a right-to-repair documentation issue. |

## Why a normal driver update is not enough

AX210 support in Windows is handled by the operating system driver stack. AMT OOB Wi-Fi support is handled by firmware below the operating system.

Intel documentation describes AMT wireless profiles as firmware-side configuration. Those profiles require an AMT wireless interface that the firmware can actually manage. If ME/AMT does not recognize the WLAN device as an OOB-capable interface, there is no useful firmware interface for a profile to bind to.

This is why the Windows-visible AX210 upgrade does not automatically create AMT-over-Wi-Fi support.

## Diagnostic decision tree

This is the practical decision tree for owners and vendors evaluating similar cases.

```mermaid
flowchart TB
    A["Replacement WLAN works in OS?"] -->|No| B["Fix normal driver / hardware installation first"]
    A -->|Yes| C["ME/AMT detects WLAN hardware?"]
    C -->|Yes| D["Can AMT Wi-Fi profile bind and connect?"]
    C -->|No| E["Firmware OOB WLAN support missing or incompatible"]
    D -->|Yes| F["Native AMT Wi-Fi path is plausible"]
    D -->|No| G["Provisioning/profile/capability problem"]
    E --> H["Need vendor support statement or signed update"]
    E --> I["Use external IP-KVM for BIOS/pre-OS/off-state"]
    G --> J["Troubleshoot supported AMT configuration"]
```

The important branch is `ME/AMT detects WLAN hardware?`. If the answer is no, Windows driver work is the wrong layer.

## Why this matters

This is a practical right-to-repair problem:

1. The WLAN module is physically replaceable.
2. AX210 is a legitimate modern Intel WLAN adapter.
3. Windows supports the adapter normally.
4. The laptop remains useful and should not require replacement only because the firmware management layer is locked to an older WLAN generation.
5. The missing piece is not basic Wi-Fi operation, but vendor-supported manageability compatibility.

When business laptops expose modular WLAN hardware but firmware-level manageability remains tied to a narrow original-device matrix, users can upgrade the normal OS experience while losing or failing to gain equivalent out-of-band management features.

That creates avoidable e-waste pressure: users who need modern Wi-Fi plus remote manageability may be pushed toward replacing the entire laptop instead of upgrading a small module.

## What would fix this properly

The clean solution should come from HP/Intel as a supported path, for example:

- an official signed HP Q78/CSME update that adds AX210 AMT WLAN support if the hardware platform can support it;
- an official compatibility statement explaining why AX210 cannot be supported on this CSME 11.8 platform;
- a documented replacement WLAN compatibility matrix for AMT/OOB, not only for Windows Wi-Fi;
- a vendor-provided provisioning or firmware update package that keeps all normal authentication, consent, and platform security controls intact.

The key requirement is supportability: users should have a documented, vendor-supported path for legitimate hardware modernization.

## Solution roadmap

| Path | Owner | Solves Windows Wi-Fi | Solves AMT Wi-Fi on AX210 | Solves BIOS/pre-OS/off-state access | Safety / supportability | Practical status |
| --- | --- | --- | --- | --- | --- | --- |
| Official signed HP/Intel firmware update | HP / Intel | Yes | Potentially | Potentially | Best | Requested, not available in current evidence |
| Public compatibility statement | HP / Intel | No change | Clarifies limit | No direct control | High | Strongly requested |
| Use platform-era supported vPro WLAN | Owner / IT | Older Wi-Fi only | Hardware visibility proven with 8265 | Still needs supported profile/provisioning path | High | Useful control; not a complete WPA2-Personal solution |
| Enterprise AMT Wi-Fi profile path | Owner / IT / vendor | Depends on WLAN module | Plausible with firmware-visible 8265 | Needs 802.1X/EAP-TLS/cert provisioning and off-state proof | High if vendor-supported | Next native AMT test candidate |
| Wi-Fi-to-Ethernet AMT bridge | Owner / IT | AX210 still works in OS | Uses wired AMT path, not AX210 | Platform-dependent | Medium/high | Useful test or fallback |
| External IP-KVM plus smart plug/actuator | Owner / IT | AX210 remains OS Wi-Fi | Not needed | Yes, if gates pass | High when private/VPN-scoped | Practical preferred workaround |
| Community firmware modification | Community | Unknown | Unknown | Unknown | Not suitable for this publication | Out of scope |

The most constructive manufacturer response is not "tell users not to upgrade". It is to publish a clear matrix and, where feasible, provide a signed support path.

## Vendor action items

For HP and Intel, the most useful concrete actions would be:

1. Publish an AMT/OOB WLAN compatibility matrix for HP EliteBook 840 G5 / Q78 / CSME 11.8.
2. Document replacement WLAN modules separately for OS Wi-Fi support and AMT/OOB Wi-Fi support.
3. Confirm whether AX210 can be supported by CSME 11.8 on this platform at all.
4. If support is possible, provide a signed HP/Intel update path.
5. If support is not possible, publish the technical limitation in a user-facing support note.
6. Document which AMT 11.8 wireless profile types are supported on platform-era WLAN modules, especially the status of WPA2-Personal/PSK versus 802.1X/EAP-TLS.
7. Document safe rollback behavior and lifecycle implications for owners who upgrade WLAN modules.

## Acceptance criteria for closure

This case can be closed constructively in several ways.

| Closing path | What would count as closure |
| --- | --- |
| Vendor-supported native fix | HP/Intel publishes an official signed update or provisioning path that makes AX210 visible as AMT/OOB WLAN on this platform |
| Vendor-supported limitation | HP/Intel confirms that AX210 cannot be supported as AMT/OOB WLAN on HP Q78 / CSME 11.8 and documents the reason |
| Community reproduction | Multiple owners reproduce the same OS-pass / AMT-fail result with sanitized evidence |
| Same-machine hardware control | A supported 8265/8260 vPro module is exposed to ME/AMT on the same laptop while AX210 is not |
| Same-machine profile control | A supported AMT 11.8 wireless profile is stored and tested with the 8265, or the vendor confirms that home PSK is unsupported |
| Practical owner solution | External IP-KVM plus power-control route is validated for BIOS/pre-OS/off-state control |

Detailed criteria: [manufacturer-acceptance-criteria.md](manufacturer-acceptance-criteria.md)

## Request for replication

Independent replication is valuable because it can either strengthen or change the conclusion.

Most useful reports are:

- same model with original 8265/8260 vPro WLAN;
- same model with AX210 replacement;
- same CSME 11.8 generation from another vendor;
- newer CSME generation where AX210 AMT WLAN works;
- enterprise/fleet reports where WLAN module replacement changed AMT manageability.

Replication instructions: [replication-call.md](replication-call.md)

## Developer-facing design lessons

1. Do not represent "Wi-Fi supported" as a single capability when OS Wi-Fi and OOB Wi-Fi are implemented by different stacks.
2. Device IDs should be surfaced in diagnostics at both OS and firmware-management layers.
3. AMT tooling should clearly state "no firmware-visible WLAN device" instead of looking like a profile configuration failure.
4. Vendor support pages should list original WLAN modules, replacement WLAN modules, OS support, and AMT/OOB support separately.
5. Lifecycle documentation should state when a newer WLAN generation requires a newer CSME generation.
6. Repair-friendly platforms should make the support boundary discoverable before the owner buys replacement hardware.

## Practical workaround used in this project

Until a firmware-native AX210 path exists, the practical architecture is external out-of-band control:

```text
Normal Windows work:
  Tailscale/VPN -> RDP -> Windows

BIOS / boot menu / recovery / pre-OS:
  Tailscale or private vendor access -> external IP-KVM -> HDMI + USB HID

Powered-off / S5 power-on:
  smart plug + Wake-on-AC if proven,
  otherwise dock power-button actuator or laptop power-button actuator
```

This does not make AX210 an AMT WLAN device. Instead, it moves the out-of-band network endpoint outside the laptop, where the KVM device remains powered and reachable even when the laptop is off.

Candidate classes:

- Wi-Fi-capable IP-KVM with HDMI capture and USB HID;
- independent power supply for the IP-KVM;
- smart plug for charger power if AC-detect boot is reliable;
- physical actuator for the dock or laptop power button if AC-detect boot is not reliable.

## Safe workaround comparison

| Route | Works with AX210 | BIOS/pre-OS | Off-state | Vendor-supported | Risk |
| --- | --- | --- | --- | --- | --- |
| Windows RDP/Tailscale | Yes | No | No | Yes | Low |
| AMT over AX210 | No current evidence | Intended | Intended | Not documented | Unknown |
| AMT over supported wired path | Not dependent on AX210 | Platform-dependent | Platform-dependent | Platform-dependent | Low/medium |
| IP-KVM + smart plug | Yes | Yes, if HDMI/USB gates pass | Yes, if Wake-on-AC passes | External supported path | Low/medium |
| IP-KVM + button actuator | Yes | Yes, if HDMI/USB gates pass | Yes, if actuator alignment works | External supported path | Low/medium |

The practical conclusion is that AX210 remains the normal OS Wi-Fi upgrade, while pre-OS/off-state control should be handled by an external OOB device unless HP/Intel provide an official signed firmware-native path.

## Practical architecture diagram

```mermaid
flowchart LR
    U["Remote owner/admin"] --> VPN["Tailscale / private VPN"]

    VPN --> RDP["RDP to Windows"]
    RDP --> OS["Windows using AX210"]

    VPN --> KVM["External IP-KVM"]
    KVM --> HDMI["HDMI capture for BIOS/pre-OS"]
    KVM --> HID["USB HID keyboard/mouse"]
    KVM --> PWR["Smart plug or button actuator"]

    HDMI --> HP["HP EliteBook 840 G5"]
    HID --> HP
    PWR --> HP

    OS --> AX["AX210 remains normal OS Wi-Fi"]
```

This architecture accepts the firmware limitation and still provides a practical result: Windows administration, BIOS visibility, pre-OS keyboard control, and a power-on method, without public exposure or firmware modification.

## Current project status

This project is closed as a negative firmware-native compatibility case with a supported practical workaround.

Final status:

```text
Windows Wi-Fi over AX210: works
Windows remote access route: AX210 + private VPN/Tailscale + RDP
Firmware-native AX210 AMT/OOB Wi-Fi: not demonstrated; unsupported by current local evidence
8265 same-machine hardware control: ME/AMT WLAN hardware visibility proven
AMT 11.8 WPA2-Personal/PSK profile creation: failed in this test
External IP-KVM route: recommended practical workaround for BIOS/pre-OS/off-state access
Custom helper portal/watchdog automation: removed after closure
```

The remaining steps below are not required to support the negative compatibility conclusion. They are only required if the owner wants to turn the supported workaround into a fully validated working implementation:

1. BIOS/pre-OS video appears on external HDMI/dock output.
2. USB keyboard/HID works before Windows.
3. The laptop can be powered on from the required off state through Wake-on-AC, dock-button actuator, or laptop-button actuator.
4. The IP-KVM remains reachable over private Wi-Fi/VPN while the HP is off.
5. Final test is run with the HP Ethernet path disconnected.

Closure details: [project-closure.md](project-closure.md)

Related process review: [ai-assisted-repair-boundaries-review.md](ai-assisted-repair-boundaries-review.md)

## Responsible disclosure-style request to HP/Intel

This case does not claim that HP or Intel promised AX210 AMT support on this model. The request is narrower and practical:

Please document the AMT/OOB WLAN compatibility boundary for HP EliteBook 840 G5 / Q78 / CSME 11.8 and modern replacement Intel WLAN modules such as AX210.

If technically possible, please provide a signed update or supported provisioning path that allows modern Intel WLAN modules to be used for AMT Wi-Fi on otherwise functional business laptops.

If it is not technically possible, please publish that limitation clearly so users can make informed upgrade decisions before replacing WLAN hardware.

## Sources

- Intel AMT wireless profile concepts and configuration:
  - https://www.intel.com/content/www/us/en/docs/active-management-technology/developer-guide/2021/wi-fi-connections.html
  - https://www.intel.com/content/www/us/en/docs/active-management-technology/developer-guide/2021/wireless-configuration-methods.html
  - https://www.intel.com/content/www/us/en/docs/active-management-technology/developer-guide/2021/wireless-configuration-concepts.html
- Intel AX210 product specifications:
  - https://www.intel.com/content/www/us/en/products/sku/204836/intel-wifi-6e-ax210-gig/specifications.html
- HP EliteBook 840 G5 service/maintenance documentation showing platform-era WLAN options:
  - https://kaas.hpcloud.hp.com/pdf-public/pdf_13037776_en-US-1.pdf
- Practical external OOB control references:
  - https://docs.gl-inet.com/kvm/en/user_guide/gl-rm10/
  - https://docs.gl-inet.com/kvm/en/user_guide/gl-fgb-01/
  - https://tailscale.com/docs/integrations/pikvm
  - https://docs.pikvm.org/v4/
  - https://jetkvm.com/docs/networking/remote-access

## Repository publication note

Recommended filename:

```text
docs/hp-elitebook-840-g5-ax210-amt-wifi-compatibility-English.md
```

Recommended repository tags:

```text
hp-elitebook-840-g5
intel-amt
intel-me
csme-11
ax210
right-to-repair
ip-kvm
wifi-upgrade
```

Recommended issue title for HP/Intel support:

```text
HP EliteBook 840 G5 Q78/CSME 11.8: AX210 works in Windows but is not exposed as AMT/OOB WLAN
```
