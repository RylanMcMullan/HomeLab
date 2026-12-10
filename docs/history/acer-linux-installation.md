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
