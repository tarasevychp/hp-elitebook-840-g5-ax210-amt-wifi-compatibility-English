# HP EliteBook 840 G5 + Intel AX210 + AMT Wi-Fi compatibility case study

Language edition: English

Ukrainian edition: https://github.com/tarasevychp/hp-elitebook-840-g5-ax210-amt-wifi-compatibility-Ukrainian

This repository documents a practical compatibility investigation: an HP EliteBook 840 G5 was upgraded from a platform-era Intel vPro WLAN module class to an Intel Wi-Fi 6E AX210. The operating system accepted the upgrade, but Intel ME/AMT did not expose AX210 as an out-of-band Wi-Fi device.

The case is interesting because it separates two concepts that are often treated as one:

| Compatibility layer | Question | Result in this case |
| --- | --- | --- |
| OS WLAN compatibility | Can Windows enumerate and use the AX210? | Yes |
| Firmware manageability compatibility | Can Intel ME/AMT use AX210 before or outside the OS? | No evidence; locally not exposed |

The research outcome is a closed negative firmware-native result with a practical workaround: keep AX210 for normal OS Wi-Fi, and use an external IP-KVM plus private remote access and power control for BIOS/pre-OS/off-state administration.

Full report: [docs/compatibility-report.md](docs/compatibility-report.md)

Closure note: [docs/project-closure.md](docs/project-closure.md)

Process review: [docs/ai-assisted-repair-boundaries-review.md](docs/ai-assisted-repair-boundaries-review.md)

## Supported research scope

This is an owner-controlled compatibility study for one HP EliteBook 840 G5. The intended work is read-only diagnostics, evidence documentation, and supported remote-access design:

| Layer | Route used in this project |
| --- | --- |
| Windows access | Tailscale/private VPN + RDP |
| AMT | Supported AMT modes and authenticated local tooling only |
| BIOS/pre-OS/off-state access | External IP-KVM plus owner-controlled power method |
| Publication evidence | Sanitized observations without passwords, Wi-Fi keys, private network details, serials, or recovery keys |

The research does not rely on signature bypass, modified ME/BIOS images, hidden access, or public RDP/AMT exposure. The aim is to document a compatibility boundary and practical supported routes for the owner, vendors, and repair community.

Scope reference: [docs/supported-research-scope.md](docs/supported-research-scope.md)

## Research question

Can a modern Intel AX210 WLAN module, installed in an HP EliteBook 840 G5 with HP Q78 / Intel CSME 11.8 firmware, be used as the native Intel AMT out-of-band Wi-Fi interface?

Secondary questions:

- Is the failure in the Windows driver layer or below it?
- Does ME/AMT expose the installed AX210 as manageable WLAN hardware?
- Is there evidence of a same-generation CSME 11.x AX210 WLAN/WCOD support path?
- What practical remote-control architecture still achieves the owner goal without relying on unsupported firmware behavior?

## Method summary

The investigation used read-only system inspection and practical remote-access validation:

| Step | Purpose | Result |
| --- | --- | --- |
| Windows hardware inspection | Confirm AX210 is installed and OS-visible | AX210 appears as Intel Wi-Fi 6E AX210 / `VEN_8086&DEV_2725` |
| Driver inspection | Determine whether OS driver support is the problem | Windows driver is present and current for the case |
| ME/AMT inspection | Determine firmware-level WLAN view | AMT reports 8265-class WLAN firmware target and no installed WLAN hardware |
| Same-machine 8265 control | Separate AX210 incompatibility from generic AMT WLAN failure | 8265 is exposed to ME/AMT, but WPA2-Personal/PSK profile creation still fails |
| CSME/WCOD evidence review | Look for same-generation AX210 support evidence | No verified CSME 11.x AX210 / WCOD 2725 donor evidence found |
| Practical access design | Preserve the owner goal despite firmware limit | Tailscale/RDP for Windows; IP-KVM + power control for BIOS/off-state |

## Core causal finding

```mermaid
flowchart TB
    A["AX210 installed"] --> B["Windows path"]
    A --> C["ME/AMT firmware path"]

    B --> D["PCI DEV_2725 visible"]
    D --> E["Windows driver loads"]
    E --> F["Normal Wi-Fi works"]

    C --> G["CSME 11.8 WLAN stack"]
    G --> H["Observed WLAN firmware target: 0x24FD / Intel 8265 class"]
    H --> I["AX210 not exposed as AMT WLAN hardware"]
    I --> J["No AX210-backed AMT Wi-Fi profile target"]

    F --> K["OS upgrade succeeds"]
    J --> L["Native AMT Wi-Fi over AX210 fails by current evidence"]
```

This is the important engineering distinction: the OS driver stack and the Intel ME/AMT WLAN stack are different compatibility domains.

## Evidence snapshot

| Evidence item | Observation | Interpretation |
| --- | --- | --- |
| Laptop | HP EliteBook 840 G5 | Target platform |
| BIOS | HP Q78 Ver. 01.31.00 | Current platform firmware in this case |
| ME/CSME | Intel CSME 11.8.97.4739 LP | Firmware generation under test |
| Replacement WLAN | Intel Wi-Fi 6E AX210 160MHz | Modern OS-visible module |
| Windows PCI evidence | `VEN_8086&DEV_2725` | AX210 is visible to Windows |
| AMT WLAN firmware target | `0x24FD` / Intel Dual Band Wireless-AC 8265 | Firmware points at platform-era WLAN support |
| AMT WLAN hardware detection | No Intel WLAN card installed | ME/AMT does not expose AX210 as OOB WLAN |
| CSME 11.x AX210 support evidence | No verified same-generation donor evidence | No supportable firmware-native path identified |

## Negative result is the useful result

This project did not prove a working native AX210 AMT Wi-Fi path on HP Q78 / CSME 11.8. That is not a failure of the investigation; it is the main finding.

The negative result narrows the problem:

| Hypothesis | Result | What it rules out |
| --- | --- | --- |
| "The AX210 is not installed correctly." | False | Windows sees and uses it. |
| "This is just a Windows driver problem." | False | The OS driver path works. |
| "AMT can use any working Intel WLAN." | False in this case | ME/AMT does not expose AX210. |
| "Adding a Wi-Fi profile should solve it." | False in this case | There is no AX210-backed AMT WLAN target to bind. |
| "A practical remote solution requires native AMT-over-AX210." | False | External IP-KVM can provide the missing pre-OS/off-state control. |

## The control experiment that would make the case decisive

The most important missing proof is not another diagram or opinion. It is a same-machine A/B control:

```mermaid
flowchart TB
    A["Same HP EliteBook 840 G5"] --> B["Install supported 8265/8260 vPro WLAN"]
    A --> C["Install AX210"]

    B --> D["Repeat ME/AMT WLAN checks"]
    C --> E["Repeat the same ME/AMT WLAN checks"]

    D --> F["Expected: AMT WLAN detected and profile target exists"]
    E --> G["Observed/current: Windows sees AX210, ME/AMT does not expose AX210 WLAN"]

    F --> H["Positive baseline"]
    G --> I["Replacement compatibility boundary"]

    H --> J["Conclusion becomes platform-controlled and falsifiable"]
    I --> J
```

The same-machine control was later collected with Intel Dual Band Wireless-AC 8265 installed:

| Same laptop | WLAN module | Expected/observed AMT result | Meaning |
| --- | --- | --- | --- |
| HP 840 G5 / Q78 / CSME 11.8 | Intel 8265 / `DEV_24FD` | ME/AMT exposes Wireless Hardware ID `0x24FD` and Intel 8265 WLAN hardware | Positive control |
| HP 840 G5 / Q78 / CSME 11.8 | Intel AX210 / `DEV_2725` | ME/AMT reports no Intel WLAN card installed | Compatibility boundary |

This is the "cherry on top" for the article, but it must be interpreted carefully. The 8265 control proves the firmware hardware-detection layer; it does not prove the full home-network AMT Wi-Fi workflow.

| Scientific question | 8265 control answer |
| --- | --- |
| Can this platform expose any WLAN hardware to ME/AMT? | Yes. ME/AMT exposes the 8265. |
| Is the AX210 failure just generic AMT misconfiguration? | No. The same platform exposes 8265 but not AX210. |
| Does returning to 8265 automatically prove full AMT Wi-Fi over a home WPA2-Personal network? | No. WPA2-Personal/PSK profile creation failed on AMT 11.8. |

The corrected model is two-layer:

```mermaid
flowchart TB
    A["AMT Wi-Fi goal"] --> B["Firmware-visible WLAN hardware"]
    A --> C["Supported AMT wireless profile type"]

    B --> D["8265: exposed"]
    B --> E["AX210: not exposed"]

    C --> F["WPA2-Personal/PSK on AMT 11.8: failed in this test"]
    C --> G["Enterprise 802.1X/EAP-TLS path: next supported-profile candidate"]

    D --> H["8265 solves hardware visibility only"]
    E --> I["AX210 blocked before profile binding"]
    F --> J["Full home PSK AMT Wi-Fi not proven"]
```

So the article should not claim "the original card solves AMT Wi-Fi." The accurate conclusion is narrower and stronger: the original 8265-class card solves the ME/AMT WLAN hardware-detection layer, while AMT 11.8 still needs a supported wireless-profile path for full pre-OS/off-state Wi-Fi management.

## User journey: where the upgrade becomes confusing

```mermaid
flowchart TB
    A["Owner buys AX210"] --> B["Installs module"]
    B --> C["Windows boots"]
    C --> D["Wi-Fi works"]
    D --> E["Owner expects AMT Wi-Fi to follow the upgraded WLAN"]
    E --> F["ME/AMT still sees 8265-class firmware target"]
    F --> G["AX210 is not exposed as OOB WLAN"]
    G --> H["Problem is below the OS, not in the Windows driver"]
```

The failure is late and non-obvious: the visible upgrade succeeds before the hidden manageability boundary appears.

## Why manufacturers should care

| Stakeholder | Lesson from this case | Recommended action |
| --- | --- | --- |
| Laptop manufacturers | Replaceable WLAN hardware does not guarantee replaceable manageability support. | Publish OS WLAN and AMT/OOB WLAN compatibility separately. |
| Firmware/ME platform owners | CSME generation and WLAN device generation matter together. | Document WLAN manageability support by CSME generation and device family. |
| Driver developers | A healthy OS driver can hide a lower firmware incompatibility. | Expose diagnostics that distinguish OS Wi-Fi from AMT/OOB Wi-Fi. |
| IT administrators | Fleet upgrades can preserve Wi-Fi but break management assumptions. | Test AMT/OOB WLAN before approving module replacements. |
| Repair community | A failed firmware-native route can still produce useful evidence. | Collect sanitized matrices rather than undocumented patch folklore. |
| Sustainability policy | Hidden firmware coupling can discourage small repairs/upgrades. | Treat firmware-level compatibility documentation as part of repairability. |

## Practical solution architecture

The practical solution is to stop forcing AX210 to become an AMT WLAN device and instead split the remote-control problem by layer.

```mermaid
flowchart LR
    U["Remote owner/admin"] --> VPN["Tailscale / private VPN"]

    VPN --> RDP["RDP"]
    RDP --> WIN["Windows using AX210"]

    VPN --> KVM["External IP-KVM"]
    KVM --> HDMI["HDMI capture"]
    KVM --> HID["USB keyboard/mouse"]
    KVM --> POWER["Smart plug or button actuator"]

    HDMI --> HP["HP EliteBook 840 G5"]
    HID --> HP
    POWER --> HP
```

| Goal | Practical route | Why |
| --- | --- | --- |
| Normal Windows administration | Tailscale/VPN + RDP | Uses the working AX210 OS path. |
| BIOS / boot menu / recovery screen | External IP-KVM HDMI capture | Does not depend on ME WLAN support. |
| Pre-OS keyboard control | External IP-KVM USB HID | Works at the input layer if BIOS USB gate passes. |
| Power-on from off state | Smart plug + Wake-on-AC or physical actuator | Avoids unsupported native AMT-over-AX210 dependency. |

## Solution comparison

| Path | What it solves | What it does not solve | Practical status |
| --- | --- | --- | --- |
| Official signed HP/Intel firmware support | Could solve native AMT Wi-Fi over AX210 | Not available in current evidence | Best vendor outcome |
| Published vendor limitation statement | Clarifies the support boundary | Does not add functionality | Strongly useful |
| Reinstall platform-era vPro WLAN | Restores firmware-visible AMT WLAN hardware class | Does not prove WPA2-Personal/PSK AMT Wi-Fi on AMT 11.8 | Useful diagnostic/control path |
| Wi-Fi-to-Ethernet AMT bridge | Can use wired AMT path while uplink is Wi-Fi | Not native AX210 AMT | Useful fallback/test |
| External IP-KVM + power control | Solves BIOS/pre-OS/off-state access | Does not make AX210 AMT-compatible | Preferred practical route |

## Requested vendor outcome

The constructive request to HP/Intel is not "make unsupported modifications possible". It is:

1. Confirm whether HP EliteBook 840 G5 / Q78 / CSME 11.8 can support AX210 as AMT/OOB WLAN.
2. If yes, provide an official signed update or supported provisioning path.
3. If no, publish a clear compatibility limitation.
4. Document OS WLAN compatibility separately from AMT/OOB WLAN compatibility.
5. Document which AMT 11.8 wireless profile types are supported for platform-era WLAN modules, including whether WPA2-Personal/PSK is intentionally unsupported.

## What would close this case

| Closing evidence | Result |
| --- | --- |
| Official signed HP/Intel support path for AX210 AMT WLAN on Q78 / CSME 11.8 | Native firmware-level solution |
| Official HP/Intel statement that AX210 cannot be supported by this CSME generation/platform | Clear support boundary |
| Same-machine 8265/8260 positive control plus AX210 negative result | Strong proof of the firmware WLAN hardware-visibility boundary |
| Supported-profile proof with 8265 on AMT 11.8 | Clarifies whether native AMT Wi-Fi is possible on this platform without PSK |
| Independent reproductions from other owners | Broader evidence base for vendors and repair community |

## Supporting documents

- [docs/compatibility-report.md](docs/compatibility-report.md) — full technical case study.
- [docs/project-closure.md](docs/project-closure.md) — final closure as a negative compatibility case with a supported workaround.
- [docs/ai-assisted-repair-boundaries-review.md](docs/ai-assisted-repair-boundaries-review.md) — process review of AI-assisted repair boundaries.
- [docs/supported-research-scope.md](docs/supported-research-scope.md) — clean owner-controlled scope and publication hygiene.
- [docs/dissertation-evidence-plan.md](docs/dissertation-evidence-plan.md) — defense-ready claims, hypotheses, and remaining supported validation.
- [docs/evidence-summary.md](docs/evidence-summary.md) — sanitized read-only evidence.
- [docs/ax210-baseline-2026-07-09.md](docs/ax210-baseline-2026-07-09.md) — current AX210 baseline before the 8265/8260 control test.
- [docs/8265-control-2026-07-09.md](docs/8265-control-2026-07-09.md) — same-machine 8265 positive control evidence.
- [docs/8265-control-interpretation-2026-07-09.md](docs/8265-control-interpretation-2026-07-09.md) — what the 8265 control proves and does not prove.
- [docs/8265-amt-wifi-reachability-attempt-2026-07-09.md](docs/8265-amt-wifi-reachability-attempt-2026-07-09.md) — 8265 AMT HTTP reachability and pending authenticated profile binding.
- [docs/8265-wpa2-personal-psk-limitation-2026-07-09.md](docs/8265-wpa2-personal-psk-limitation-2026-07-09.md) — AMT 11.8 WPA2-Personal/PSK profile creation result.
- [docs/experiment-log.md](docs/experiment-log.md) — falsifiable experiment log and missing A/B control.
- [docs/compatibility-matrix.md](docs/compatibility-matrix.md) — OS WLAN vs AMT/OOB WLAN matrix.
- [docs/sanitized-evidence-bundle.md](docs/sanitized-evidence-bundle.md) — evidence format for vendors and owners.
- [docs/reproduction-template.md](docs/reproduction-template.md) — template for comparable cases.
- [docs/replication-call.md](docs/replication-call.md) — request for independent reproductions.
- [docs/manufacturer-acceptance-criteria.md](docs/manufacturer-acceptance-criteria.md) — what would count as useful closure.
- [docs/vendor-request.md](docs/vendor-request.md) — HP/Intel support request.
- [docs/practical-workaround.md](docs/practical-workaround.md) — supported external IP-KVM route.
