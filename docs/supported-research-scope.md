# Supported research scope

Date: 2026-07-09

This repository documents an owner-controlled compatibility study for an HP EliteBook 840 G5.

The purpose is to understand which remote-administration paths are technically supported after replacing the platform-era WLAN module with Intel AX210, and which paths require external supported hardware such as an IP-KVM.

## Clean research framing

Use this framing for support requests, issue reports, replication notes, and future updates:

```text
I am researching compatibility on my own HP EliteBook 840 G5.

I need read-only diagnostics, evidence documentation, and supported remote-access routes:
Tailscale/RDP for Windows, AMT only in supported modes, and IP-KVM for BIOS/pre-OS/off-state access.

No signature bypass, no modified ME/BIOS, no hidden access,
no public RDP/AMT exposure, and no publication of passwords or private network details.
```

## What the project is trying to prove

| Question | Evidence type |
| --- | --- |
| Does Windows use AX210 correctly? | OS device, PCI ID, driver, link-state evidence |
| Does Intel ME/AMT expose AX210 as OOB WLAN? | ME/AMT read-only WLAN hardware evidence |
| Does the same platform expose a supported 8265-class WLAN? | Same-machine positive control |
| Does AMT 11.8 accept the tested Wi-Fi profile type? | Authenticated supported-tool profile result |
| Which supported architecture gives the owner BIOS/pre-OS/off-state access? | Tailscale/RDP plus IP-KVM/power-control validation |

## Supported access model

| Layer | Supported route |
| --- | --- |
| Normal Windows administration | Tailscale/private VPN plus RDP |
| AMT configuration | Official/supported AMT modes and authenticated local tooling |
| BIOS/pre-OS screen access | External IP-KVM video capture |
| Pre-OS keyboard/mouse | External IP-KVM USB HID |
| Off-state power control | Wake-on-AC, dock/laptop button actuator, or other owner-controlled power method |

## Publication hygiene

Public evidence should be sanitized before publication:

- no Wi-Fi passwords;
- no AMT/MEBx passwords;
- no recovery keys;
- no private IP addresses or private hostnames unless intentionally anonymized;
- no serial numbers or MAC addresses;
- no raw firmware dumps or private binary blobs.

The repository should publish conclusions, reproducible read-only observations, and vendor-actionable compatibility gaps rather than private machine secrets.
