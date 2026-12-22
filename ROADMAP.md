# Roadmap

This is a progress checklist, not an instruction manual. Each plan title links to its detailed procedure, dependencies, verification, and rollback. A checked item needs evidence of a completed change or verified state; an unchecked item is not deployed. Current facts are in [Current State](CURRENT_STATE.md), dated results in [history](docs/history/README.md), and significant changes in [CHANGELOG.md](CHANGELOG.md).

## Now - Minecraft

### [Harden Minecraft Server](docs/plans/harden-minecraft-server.md)

- [x] Record the initial Raspberry Pi and Minecraft runtime/resource baseline. [Inventory history](docs/history/minecraft-java.md#2026-12-20--initial-read-only-baseline)
- [ ] Verify current public gameplay reachability, effective configuration and representative player-load performance.
- [x] Verify the NAS backup destination and publish the first consistent, checksum-matched independent backup. [Backup history](docs/history/minecraft-java.md#2026-12-22--first-independent-backup-published)
- [x] Prove an isolated restore from the NAS copy (reported successful). [Restore history](docs/history/minecraft-java.md#2026-12-22--isolated-restore-reported-successful)
- [x] Install Crafty Controller and test browser-managed start/stop and client join on a restored copy (reported successful). [Trial history](docs/history/minecraft-java.md#2026-12-22--crafty-trial-preflight)
- [ ] Determine the desired mods and plugins, test compatible loaders and selected extensions on an isolated instance, and choose the final server platform.
- [ ] Complete panel acceptance and selection, verify browser and CLI administration over Tailscale, including player access lists and Playit controls, and cut over the production supervisor.
- [ ] Configure and test automated NAS backup publication, browser and CLI retrieval, isolated restore, retention and failure alerts.
- [ ] Configure and test update detection, operator approval and player-aware maintenance scheduling.
- [ ] Benchmark the selected server stack with 1–5 players, test Chunky or compatible pregeneration and progressively tune toward 32 chunks. Verify the graceful-stop and recovery interface for the UPS.
- [ ] Evaluate a separate game network later with the segmentation plan; it is not a prerequisite for the UPS.

## Next - UPS installation

### [Configure UPS Protection](docs/plans/configure-ups-protection.md)

- [x] Receive the APC Back-UPS BVK950M2 (reported 2026-12-20). [Delivery record](docs/history/ups-evaluation.md#2026-12-20--ups-delivered)
- [ ] Verify the selected APC BVK950M2 fit, backed feed, measured worst-case load, and battery transfer.
- [ ] Verify the selected USB/NUT controller and orderly host shutdown timing with reserve.
- [ ] Test graceful Minecraft save and stop on a sustained battery event, and service recovery after utility returns. Keep Pi OS shutdown a separate decision. [Minecraft shutdown gate](docs/plans/configure-ups-protection.md#minecraft-soft-shutdown)
- [ ] Verify utility-return startup for each host and the network path. Add Home Assistant alerts after the NUT feed works.

## Active - other work

### [Onboard Home Assistant](docs/plans/onboard-home-assistant.md)

- [x] Deploy Home Assistant OS on Proxmox VE. [Deployment history](docs/history/home-assistant.md)
- [x] Identify the Govee H5083 and three Feit `Color Lights` units from reported app-MAC matching and a read-only Archer snapshot. [Device-inventory history](docs/history/device-inventory.md)
- [ ] Complete the private room-device inventory and Home Assistant backup baseline.
- [ ] Integrate one Govee plug and one Feit bulb through their verified paths, then extend only successful methods to the remaining selected room devices.
- [ ] Harden Home Assistant authentication, recovery, and approved remote access.

## Planned — next sequence

### [Establish Remote Recovery](docs/plans/establish-remote-recovery.md)

- [ ] Verify an independent observer and private management path that remain reachable when the HP is off.
- [ ] Test a supported HP power-on path and document a last-resort power-cycle option, if needed.
- [ ] Verify alerts, route failure behavior, and recovery without relying on the HP-hosted router or Tailscale LXC alone.

### [Segment HomeLab Network](docs/plans/segment-homelab-network.md)

- [ ] Deploy a staged router-VM and one test segment after the initial room-device tests.
- [ ] Migrate Lab management only after local Proxmox recovery and approved Tailscale administration work.
- [ ] Enforce and verify the selected inter-segment firewall policy.

### [Deploy Management Services](docs/plans/deploy-management-services.md)

- [ ] Deploy private Uptime Kuma monitoring on a verified host independent of the HP.
- [ ] Deploy a private Homepage dashboard with links and narrowly scoped optional widgets.
- [ ] Verify tailnet-only administration and approved cross-network health/status paths.

## Planned — foundation and storage

### [Verify Infrastructure Baseline](docs/plans/verify-infrastructure-baseline.md)

- [ ] Refresh current hardware, software, network, and storage specifications needed for compatibility decisions.
- [ ] Establish and record backup, restore, monitoring, and recovery baselines for deployed systems.

### [Establish NAS Storage](docs/plans/establish-nas-storage.md)

- [x] Select and purchase the NAS enclosure and initial SSD/HDD (reported 2026-10-02); installation reported 2026-11-23, with on-device checks pending. [NAS installation history](docs/history/nas-installation.md)
- [ ] Verify installed hardware and UGOS Pro; establish SSD/HDD pools, scoped shares, and separate application/management access as supported by the platform.
- [x] Establish the scoped Minecraft backup destination and validate Pi access, capacity and reported isolated restore as part of [Harden Minecraft Server](docs/plans/harden-minecraft-server.md#first-verified-backup-and-restore).
- [ ] Preserve selected Acer files in the HDD migration share, verify the copy, and retain an independent copy before wiping the laptop.
- [ ] Establish an independent backup copy and verify a representative restore.

### [Deploy Jellyfin](docs/plans/deploy-jellyfin.md)

- [ ] Deploy Jellyfin on an approved host with durable media storage and private client access.
- [ ] Verify direct play, backup, and any hardware transcoding before enabling a broader route.

### [Deploy Nextcloud](docs/plans/deploy-nextcloud.md)

- [ ] Deploy isolated application/data storage with tested backup and restore.
- [ ] Verify authenticated browser and desktop/mobile synchronization through the approved access path.

### [Deploy Bitwarden](docs/plans/deploy-bitwarden.md)

- [ ] Deploy the selected official Bitwarden variant with HTTPS, MFA, isolation, and durable storage.
- [ ] Verify clients, independent backup, and restore before making it the sole copy of credentials.

## Planned — publishing

### [Publish Portfolio Website](docs/plans/publish-portfolio-website.md)

- [ ] Build and review a small portfolio in a separate public repository.
- [ ] After the broader HomeLab segmentation work is ready, create a clean dedicated guest and verify its segment, connector, and external route.
- [ ] Publish the reviewed site at the domain apex and verify external HTTPS, content, and links.

### [Configure Portfolio Email](docs/plans/configure-portfolio-email.md)

- [ ] Select a custom-domain mailbox provider and verify `mail@<DOMAIN>` inbound delivery and replies through a separate professional inbox accessible in Outlook.

### [Configure Remote Application Access](docs/plans/configure-remote-application-access.md)

- [ ] Register and verify the domain; establish approved public HTTPS ingress only for reviewed application origins.
- [ ] Verify application authentication, native clients, and denial of public management access.

## Planned — authorized research

### [Deploy Kali Research VM](docs/plans/deploy-kali-research-vm.md)

- [ ] Deploy a scoped private research VM after target, network, logging, and stop controls are approved.

## Deferred — unscheduled

### [Convert Acer to AI Node](docs/plans/convert-acer-to-ai-node.md)

- [x] Inventory Acer hardware and the pre-install Windows baseline. [Acer history](docs/history/acer-preinstall.md)
- [ ] Review what was preserved from both former Windows drives, especially browser and email data; NAS retrieval and an independent-copy retrieval were reported passed on 2026-11-27, but full coverage was not confirmed before installation.
- [x] Install Xubuntu on the Acer SSD (reported successful 2026-11-28). [Installation history](docs/history/acer-linux-installation.md)
- [ ] Verify the installed release and disk layout; update and harden Xubuntu, then validate the local desktop, Minecraft Java, storage, and NVIDIA driver behavior. Check that the [touchpad recovery](docs/history/incidents/2026-12-10-acer-touchpad.md) persists after a cold reboot.
- [x] Test private control of the Acer's physical desktop from the personal laptop through Tailscale (reported 2026-11-28). [Installation history](docs/history/acer-linux-installation.md)
- [ ] Verify local SSH to the Acer's reported Lab-subnet DHCP address and identify whether RustDesk ID sessions use direct or relayed transport. Test persistence and access through an approved Lab subnet route before removing temporary direct tailnet membership. [RustDesk configuration](docs/services/rustdesk.md)
- [x] Verify targeted Xfce desktop control in a dedicated non-admin session without RustDesk. [Test record](docs/history/acer-x11-computer-use-evaluation.md)
- [x] Deploy the Webster desktop VM on the Acer SSD. Verify VM and desktop startup after host reboot and guest browser control with the host awake and locked. [Rollout evidence](docs/history/acer-x11-computer-use-evaluation.md#2026-12-11--webster-vm-rollout)
- [ ] Restore VS Code using the official Ubuntu/Debian package without disabling the sandbox; verify terminal and desktop launch. [Maintenance plan](docs/plans/convert-acer-to-ai-node.md#deferred-desktop-maintenance)
- [ ] Verify VM autostart separately from desktop startup and ChatGPT device reconnection; restore the failing stage without weakening keyring security. [Migration plan](docs/plans/convert-acer-to-ai-node.md#unattended-webster-vm-migration)
- [ ] Audit and retire the original TigerVNC/x11vnc setup after confirming local fallback and VM console access. RustDesk reconnect after remote reboot is already reported working; retest it after cleanup. Review and back up remaining local work before separately retiring the old account. [Maintenance plan](docs/plans/convert-acer-to-ai-node.md#deferred-desktop-maintenance)
- [ ] Review guest network access, display-off versus suspend behavior, and host/guest memory pressure. Verify HDD backup and health before any reformatting or VM move.
- [ ] Validate cooling and power recovery; defer AC-only conversion. The Acer is reported booted again with the battery installed and one 8 GB module.
- [ ] Reassess the lower memory slot before another RAM upgrade; either 8 GB module boots in the upper slot, while neither boots in the lower slot (reported 2026-12-09). Retain one 8 GB module for now; the extra module is being returned.
- [ ] Reassess whether a limited local AI trial is viable at 8 GB; if pursued, benchmark the runtime, private interface, thermals, and concurrent use before accepting continuous operation.

### [Evaluate Optional Home Assistant Devices](docs/plans/evaluate-optional-home-assistant-devices.md)

- [ ] Identify optional media, voice, and account devices before choosing integrations.
- [ ] Integrate only selected devices with verified behavior and acceptable authentication.

### [Build Password Manager Prototype](docs/plans/build-password-manager-prototype.md)

- [ ] Build and evaluate a separate educational prototype with synthetic data only.

### [Build Malware-Analysis Lab](docs/plans/build-malware-analysis-lab.md)

- [ ] Build and verify dedicated containment before any malware execution.

## Maintenance

Keep completed milestones here while their parent plan is active. When a plan finishes, preserve its dated implementation detail in history, add a significant-infrastructure changelog entry, update current state, and retain a short completion link here. Do not infer completion from a design or candidate worksheet.
