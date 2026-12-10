# Acer Linux installation

## 2026-11-27 to 2026-11-28 — Xubuntu installation

- **Reported:** The operator booted the Acer installer from a Rufus-written USB after a Ventoy Secure Boot failure. The firmware storage setting was changed away from Intel RST to allow the installer to see the target disk.
- **Observed in installer screenshots:** The final review selected `nvme0n1` for erase and Xubuntu installation, with an EFI partition and ext4 root. Other listed disks were marked unchanged in that review. This is evidence of the proposed layout, not a post-install disk inventory.
- **Earlier attempts:** Installer logs showed `rsync` source read failures with input/output error 5. The operator later reported an installation successful on 2026-11-28. The successful attempt's media, port, and exact installed version were not confirmed.
- **Still unknown:** Independent boot from the SSD, current HDD contents and health, installed release, network reachability, desktop peripherals, NVIDIA driver, thermals, and backup category coverage. No Acer remote desktop or local AI service has been reported deployed.

The former Windows baseline is preserved in [Acer pre-install history](acer-preinstall.md). Current state is in the [Acer host record](../hosts/acer-nitro-5.md); remaining checks are in [Convert Acer to AI Node](../plans/convert-acer-to-ai-node.md).

## 2026-11-28 — Direct tailnet enrollment

- **Operator output:** `tailscale status` on the Acer listed the Acer as a Linux tailnet node, a directly active Windows peer, and the HP-hosted Tailscale node. A health check said peers advertise routes while `--accept-routes` is false.
- **Operator report:** SSH from the personal laptop to the Acer's Tailscale address works; the Acer cannot yet access other lab devices through Tailscale.
- **Inference:** Direct tailnet peer connectivity works, while Linux's default refusal of advertised subnet routes likely explains the difference from the personal laptop. No route-acceptance change or end-to-end access to a lab-only device has been reported yet.
- **Privacy:** Account names, host addresses, and raw command output remain outside this public repository.

## 2026-11-28 — Acer subnet-route acceptance

- **Operator report:** Enabling Tailscale route acceptance on the Acer restored access from the Acer to lab devices. Exact targets and access policy were not independently verified.
- **Remote screen:** The operator began setting up `x11vnc`; password-file creation returned `storepasswd: IS a directory`. A subsequent local listing showed that `~/.vnc/passwd` was a directory rather than a password file, and `~/.vnc` had group/other read and execute permissions. Screen sharing is not yet verified.

## 2026-11-28 — Temporary remote screen test

- **Operator report:** A TigerVNC viewer on the personal Windows laptop successfully connected to `x11vnc` on the Acer through its Tailscale address and controlled the Acer desktop. The operator ended the temporary `x11vnc` process with Ctrl+C.
- **Scope:** This proves interactive screen control for that session. Automatic startup, access before graphical login, reconnect after reboot or screen lock, behavior after display-off or AC loss, and sustained availability remain unverified. No persistent remote desktop service was reported configured.
- **Next hardware phase:** The operator plans to remove the Acer battery, test AC-only 24/7 use and cooling, inspect the installed memory module, and then choose the RAM upgrade before local AI deployment. None of those hardware changes or tests has been reported completed.

## 2026-12-09 — Battery removal and black screen

- **Operator report:** The internal battery was removed. On the first attempt to start the Acer with AC power, the keyboard light turned on, but the built-in display showed nothing.
- **Unknown:** Whether the Acer reached firmware setup, booted Xubuntu without video, or completed POST; external display, SSH reachability, fans, bottom-cover seating, and power-reset results have not yet been reported.
- **Status:** AC-only operation is not validated. No firmware or OS change is inferred from the black screen alone.

## 2026-12-09 — Battery retained and RAM upgrade deferred

- **Operator report:** The original 8 GB RAM module worked, but one memory slot did not work during the attempted upgrade. The laptop remains at 8 GB, and the extra module is being returned. The specific slot, test sequence, and cause of the failure were not provided; the slot has not been independently diagnosed.
- **Operator report:** The battery is installed again and will remain in the laptop for now. This supersedes the earlier battery-removal state; it does not establish whether the blank display cleared or whether the laptop completed a successful boot.
- **Plan change:** Further RAM and battery-removal upgrades are deferred. No AI runtime deployment or 24/7 power/cooling validation is inferred.

## 2026-12-09 — Memory-slot isolation and wired addressing

- **Operator report:** Either 8 GB SK hynix module boots in the upper memory slot, while neither boots in the lower slot. The lower slot or its board path is therefore suspected; no component-level fault is verified. The Acer is now running with the original 8 GB module, battery installed, and bottom case sealed. The operator also reported a successful open-case boot, so the earlier suspected cover-interlock explanation does not fit that test.
- **Operator report:** The Acer is connected to managed-switch port 3 and reports a link-local IPv4 address on Ethernet rather than an address on the expected Lab subnet. The operator ran `sudo tailscale down` and reported that `tailscale status` confirmed it was down. Local SSH and screen access through the Lab network have not yet been verified. DHCP, VLAN/PVID, cable/uplink path, and NetworkManager profile settings remain uninspected.

## 2026-12-09 — Ethernet addressing correction

- **Operator report:** The Ethernet interface had been configured for local-only addressing. The operator changed it to DHCP and reported resolving the connection issue. The user privilege to connect to wireless and Ethernet networks was also enabled, but whether that affected the outcome is unknown.
- **Later operator report:** The Acer received a Lab-subnet DHCP address. The exact address is kept out of this public repository.
- **Still unverified:** Gateway, local SSH and screen access, and remote access through the Lab subnet route. No switch-port or VLAN fault is established by the earlier link-local address.

## 2026-12-10 — RustDesk remote screen test

- **Operator-provided command output:** `apt` installed RustDesk 1.5.5 from a local Debian package and enabled `rustdesk.service` through a systemd symlink. The initial unsupported-file error was followed by a successful install. The `_apt` unsandboxed-download notice concerned access to that local package file; the installation completed.
- **Operator report:** RustDesk screen control of the Acer works well. The personal Windows laptop was on the HomeLab LAN, and the operator entered the Acer's RustDesk ID rather than a LAN address. This supersedes the earlier unverified-screen-access status; direct-versus-relay transport was not established.
- **Still unverified:** Reconnect after reboot, login, lock, or display-off; service activity at startup; local SSH through the Lab address; and access through the planned Lab subnet route. The Acer's direct tailnet membership should remain until the alternate route and recovery path are validated.

## 2026-12-10 — Touchpad detection and input failure

- **Operator report:** The built-in touchpad stopped responding physically before RustDesk was enabled. An external USB mouse works. Pressing Fn+F7 did not restore the touchpad. The operator found no touchpad option in firmware setup, including after trying Ctrl+S, and reported that Function key behavior was set to Function Key. No firmware change was reported.
- **Earlier boot, operator-provided output:** XInput and the kernel input-device listing did not show the touchpad. The kernel reported that `i2c_hid_acpi` failed to fetch the ELAN touchpad's HID descriptor with error `-121`. This establishes a device-initialization failure for that boot, not its cause.
- **Later boot, operator-provided output:** The kernel created ELAN Mouse and Touchpad input devices and attached `hid-multitouch`. XInput listed both devices. Xfce Mouse and Touchpad showed the touchpad enabled; XInput reported `Device Enabled: 1` and `Disable While Typing Enabled: 0`. Turning off the disable-while-typing setting did not restore physical input. `xinput test` on the ELAN Touchpad produced no events while the operator touched it.
- **Status:** Open. The touchpad's detection differed between boots, and physical input was still absent when it was detected. The root cause is `UNKNOWN`; no repair is verified. A physical-input test with the remote session disconnected, a test of the ELAN Mouse interface, and a repeat cold-start comparison have not been reported. See the [incident summary](incidents/2026-12-10-acer-touchpad.md).

## 2026-12-10 — Touchpad function restored

- **Operator report:** The operator stopped RustDesk, pressed Fn+F7, and the built-in touchpad began working. The touchpad continued working after RustDesk was restarted.
- **Interpretation:** This demonstrates physical touchpad function in the current session, including while RustDesk runs. It does not isolate whether Fn+F7, restarting RustDesk, or another state change restored input. The earlier boot-time HID descriptor failure and absence of input events remain historical observations.
- **Remaining:** Persistence after a cold reboot and the cause of the intermittent detection/failure are `UNKNOWN`. No further repair is reported.
