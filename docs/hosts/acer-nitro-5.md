# Acer Nitro 5 AN515-54

**Status:** Xubuntu installation reported successful on 2026-11-28. The internal battery is reported installed, and the Acer is booted with the original 8 GB module and case sealed as of 2026-12-09. Wired link on switch port 3 and a Lab-subnet DHCP address are reported. RustDesk screen control from the personal Windows laptop on the HomeLab LAN is reported working as of 2026-12-10; automatic RustDesk start and reconnection after a remote reboot were reported on 2026-12-20. The transport route is unverified. Hardware and security-state values were otherwise last collected on 2026-09-14; refresh mutable measurements before making compatibility, storage, or service decisions. This is not the personal workstation used to maintain the repository.

## Hardware and capabilities

| Component | Last verified or reported specification |
| --- | --- |
| CPU | Intel Core i5-9300H; 4 cores, 8 logical processors (command-verified) |
| GPU | NVIDIA GeForce GTX 1650, 4 GiB VRAM, CUDA compute capability 7.5; Intel UHD Graphics 630 also present |
| Memory | Original 8 GiB SK hynix `HMA81GS6JJR8N-VK` DDR4-2666, 1Rx8, PC4-2666V SO-DIMM retained (reported 2026-12-09). Both 8 GB modules reportedly boot in the upper physical slot; neither boots in the lower slot. Lower-slot or board-path fault is inferred, not independently diagnosed. Firmware reported a 32 GiB maximum on 2026-09-14; usable upgrade capacity is unverified. |
| SSD | Kingston `RBUSNS8154P3128GJ1`, 128 GB-class, 119.24 GiB reported |
| HDD | Toshiba `MQ04ABF100`, 1 TB-class, 931.51 GiB reported |
| Networking | Intel Wireless-AC 9560 160 MHz and Realtek Gaming GbE; wired link negotiated 1 Gbps at collection |
| Security hardware | Secure Boot enabled; TPM present, enabled, and ready at collection |

Windows reported both internal disks online and healthy, which was not a SMART/extended health test. CPU virtualization and second-level address translation were reported disabled; firmware setting versus Windows reporting context remains `UNKNOWN`.

## Current platform and links

- Operating system: Xubuntu with an Ubuntu 26.04.1 LTS base and Xfce, command-verified on 2026-12-11. Intel VT-x and the KVM device were also verified. The OS and VM are on the SSD; the secondary HDD showed an unmounted NTFS partition. Its contents and current health were not inspected.
- Power: internal battery is reported installed as of 2026-12-09 after an earlier removal and AC-only startup attempt. That attempt lit the keyboard but showed no image on the built-in display. The operator subsequently reported normal startup with one 8 GB module; sustained stability and AC-only capability remain unverified. See [dated history](../history/acer-linux-installation.md#2026-12-09--battery-removal-and-black-screen).
- Power recovery: Wake-on-LAN and power-on when AC is supplied were reported enabled on 2026-12-16. Wake behavior from each shutdown state and startup after an actual AC interruption remain unverified, including with the internal battery installed. See [Configure UPS Protection](../plans/configure-ups-protection.md#configure-and-validate-utility-return-startup).
- Tailscale: 2026-11-28 operator output shows this Linux device joined to the tailnet with a directly active Windows peer; the operator reports inbound SSH over its Tailscale address and outbound lab access after enabling advertised-route acceptance. A temporary TigerVNC/`x11vnc` session allowed control of the Acer's physical desktop from the personal laptop, then was stopped with Ctrl+C. Persistent screen access, route details, and destination coverage remain unverified. Private addresses and account identity are intentionally omitted.
- [RustDesk](../services/rustdesk.md): version 1.5.5 was installed from a local Debian package according to the 2026-12-10 operator-provided `apt` output; package setup enabled its systemd service. The operator subsequently reported working screen control using the Acer's RustDesk ID from a Windows laptop on the HomeLab LAN. RustDesk startup and reconnection after a remote reboot were reported working on 2026-12-20. Direct-versus-relay transport, authentication settings, and access through an approved Lab subnet route remain unverified.
- Built-in touchpad: after an earlier failure, reported working on 2026-12-10 following a RustDesk stop and Fn+F7 press; it kept working after RustDesk restarted. Earlier detection varied between boots. Cause and persistence after reboot remain `UNKNOWN`; see the [incident](../history/incidents/2026-12-10-acer-touchpad.md).
- Reported on 2026-11-26: the Windows C: volume had approximately 2 GB free, and selected files from C: and D: had been copied to the NAS. On 2026-11-27, opening important NAS files and retrieving an independent second copy were reported passed. Current drive health and complete category/copy coverage remain `UNKNOWN`.
- Reported switch connection: port 3 of the [TP-Link managed switch](../network/topology.md#tp-link-tl-sg108pe-managed-switch). Link activity and a Lab-subnet DHCP address are reported after the earlier link-local address; VLAN/PVID and cable trace remain unverified.
- The [2026-09-14 pre-install history](../history/acer-preinstall.md) retains point-in-time free space, BitLocker, removable-media, and collection evidence. None is treated as a current capacity guarantee.
- Local AI is not deployed. RustDesk screen control is reported working, but persistence and recovery conditions remain unverified. Installation and remote-access evidence is in [Acer Linux installation](../history/acer-linux-installation.md); remaining checks are in [Convert Acer to AI Node](../plans/convert-acer-to-ai-node.md).

## Webster desktop VM

- **Guest:** fresh Xubuntu Minimal 26.04.1 LTS with Xfce/X11, 2 vCPUs, 2.5 GiB RAM, and a 25 GiB grow-on-use qcow2 disk on the Acer SSD. No physical disk passthrough or GPU passthrough. The larger HDD was not modified.
- **Host console:** the operator opens **Webster VM** from the physical Xubuntu desktop, or opens the guest in Virtual Machine Manager's local system QEMU connection. RustDesk reaches the operator desktop, not a guest remote-desktop service. The VM console uses host-local SPICE with no network listener; host-to-guest clipboard and file transfer are disabled. The VirtIO network adapter uses libvirt NAT without guest port forwards. Further network verification is tracked in the rollout plan.
- **Guest access:** the non-admin Webster session has a separate ChatGPT device connection, Firefox, local window-scoped X11 controls and a separate HomeLab reference clone. Guest administrative work stays in a separate operator-controlled account. The existing attended host controls are unchanged.
- **Startup and recovery:** libvirt starts the guest at host boot. The guest starts Webster's desktop and launches ChatGPT, but the operator must unlock its encrypted keyring in the guest console before the ChatGPT connection returns after a reboot. Leave the host powered and awake; the operator can lock its display. Suspending the host pauses the guest. No old host account or VNC package was removed.

See [rollout evidence](../history/acer-x11-computer-use-evaluation.md#2026-12-11--webster-vm-rollout) and the [migration and recovery plan](../plans/convert-acer-to-ai-node.md#unattended-webster-vm-migration).

Hostname, private addressing, and identifiers are not published. BIOS/UEFI version, current disk health, thermals, power/cooling behavior, and sustained workload capacity remain `UNKNOWN` for later compatibility review.
