# Reproduction template

Use this template when adding another laptop or WLAN replacement case. Do not include serial numbers, MAC addresses, Wi-Fi keys, passwords, recovery keys, or private network details.

## System identity

```text
Laptop manufacturer:
Laptop model:
Baseboard / platform ID:
BIOS family:
BIOS version:
BIOS release date:
CPU:
Secure Boot status:
TPM status:
```

## ME / AMT identity

```text
ME / CSME major version:
ME / CSME full version:
AMT enabled: yes/no
AMT provisioning mode:
Host ME read access:
Host ME write access:
AMT localized language:
```

## WLAN hardware

```text
Original WLAN module, if known:
Replacement WLAN module:
Replacement WLAN Windows/Linux PCI ID:
Replacement WLAN driver version:
Replacement WLAN works in OS: yes/no
```

## AMT WLAN evidence

```text
AMT WLAN firmware micro-code ID:
AMT WLAN firmware label:
AMT WLAN hardware detected by ME/AMT:
Can create AMT Wi-Fi profile: yes/no
AMT Wi-Fi profile binds to replacement WLAN: yes/no
AMT Wi-Fi works before OS: yes/no
AMT Wi-Fi works from sleep/hibernate/off-state: yes/no/untested
```

## Same-machine control, if available

```text
Was a platform-era 8265/8260 vPro WLAN module tested on the same laptop: yes/no
Supported module model:
Supported module PCI ID:
AMT detected supported module as WLAN hardware: yes/no
AMT Wi-Fi profile could bind to supported module: yes/no
Result after reinstalling AX210 and repeating checks:
```

## Expected vs observed

```text
Expected behavior:
Observed behavior:
Impact:
Workaround used:
```

## Safe evidence checklist

Attach or quote only sanitized evidence:

- BIOS version.
- ME/CSME version.
- Replacement WLAN PCI ID.
- AMT WLAN firmware ID/label.
- AMT WLAN detected/not detected line.
- OS driver version.
- Screenshots with serial numbers, MAC addresses, account names, Wi-Fi SSIDs, and IP addresses redacted.
