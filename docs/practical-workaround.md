# Practical workaround: external IP-KVM path

This workaround does not make AX210 an AMT WLAN device. It provides practical owner-controlled BIOS/pre-OS/off-state access without modifying ME/BIOS firmware.

## Architecture

```text
Windows administration:
  Tailscale / private VPN -> RDP -> Windows

BIOS / boot menu / recovery:
  Tailscale or private KVM access -> external IP-KVM -> HDMI capture + USB HID

Powered-off control:
  smart plug + Wake-on-AC if proven,
  otherwise dock power-button actuator or laptop power-button actuator
```

## Required physical gates

Before relying on this route, prove:

1. BIOS/pre-OS video appears on external HDMI or dock video output.
2. USB keyboard/HID works before Windows.
3. The laptop can be powered on from the required off state through Wake-on-AC, dock-button actuator, or laptop-button actuator.
4. The IP-KVM remains reachable over private Wi-Fi/VPN while the laptop is off.
5. Final testing is performed with the laptop Ethernet path disconnected.

## Candidate device classes

- Wi-Fi-capable IP-KVM with HDMI capture and USB HID.
- Independent USB-C power supply for the IP-KVM.
- Wi-Fi smart plug for the charger if AC-detect power-on is reliable.
- Physical button actuator if AC-detect power-on is not reliable.

## Security boundary

Do not expose RDP, AMT, MeshCommander, or the IP-KVM web UI directly to the public internet. Use VPN, private tailnet access, or a vendor cloud path with strong authentication.
