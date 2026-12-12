# Convert Acer to AI Node

**Status:** Active implementation (2026-11-28). Xubuntu installation on the Acer was reported successful; a subsequent boot with one 8 GB module was reported on 2026-12-09. The exact installed version, post-install drive state, and other hardware checks remain `UNKNOWN`. Selected Windows files from both drives were reported copied to the NAS, and retrieval from the NAS and an independent second copy were reported passed on 2026-11-27. Email/browser coverage and complete copy scope were not confirmed before installation. No local AI runtime, model, web interface, or automation framework is reported deployed. A prior 58 GB removable USB showed a persistent current read-only state when inspected on the separate personal laptop; the Acer installation was booted using a Rufus-written USB after Ventoy Secure Boot trouble. See [installation history](../history/acer-linux-installation.md).

**Parent / related plans:** [Segment HomeLab Network](segment-homelab-network.md) establishes the private management path; [Establish NAS Storage](establish-nas-storage.md) may later provide AI data storage. The Acer remains a separate compute device.

## Intended service profile

- Host: [Acer Nitro 5 AN515-54](../hosts/acer-nitro-5.md).
- Availability: intended 24/7 node with a lightweight local graphical session; actual sustained uptime is unverified.
- Interfaces: local browser, private web interface, SSH administration, and an API for future integrations.
- Local management browser: router, Proxmox, Home Assistant, and other management interfaces.
- Occasional local desktop and Minecraft Java play. The operator plans to pause inference while gaming, so simultaneous game/inference performance is not an acceptance requirement.
- Closed-lid operation: turn off the built-in display without unintended suspend; verify airflow and sustained temperatures before continuous inference.
- Network target: the Acer is reported on wired switch port 3, proposed as an untagged Lab VLAN 20 access port. That placement separates the host from the Archer/IoT VLAN. For the initial network rollout, treat it only as a Lab node. Decide any AI chat access from other VLANs when the service is hosted; no such firewall exception is selected yet.
- Users: primarily the owner, with at most two or three users; up to approximately three owner-initiated processes.
- Priorities: model quality first, then useful interactive response speed.
- Initial workloads: light coding, automation, and cybersecurity research assistance.
- Future workloads: smart-home assistance and Raspberry Pi-connected audio, camera, and physical I/O.
- The two installed internal drives may be erased only after selected personal files have been preserved and opened from the backup copy.

## Capacity constraints

- The NVIDIA GeForce GTX 1650 was command-verified with 4 GiB VRAM and CUDA compute capability 7.5. Linux driver behavior and usable VRAM under the intended graphical workload remain `TODO`.
- The original 8 GB RAM remains installed as reported on 2026-12-09. Either 8 GB module reportedly boots in the upper memory slot, while neither boots in the lower slot; the fault cause is `UNKNOWN`. Further RAM upgrades are deferred, so the earlier 16 GB target is not available as an assumed prerequisite for AI implementation. Assess whether any limited AI trial is worthwhile at 8 GB before choosing a runtime or model. Firmware reported a 32 GB maximum, but usable upgrade capacity is unverified.
- The installed system SSD is only 128 GB-class, not the previously reported 256 GB. The 1 TB-class HDD can hold model files and bulk data, but its slower loading performance and backup role must be considered.
- Model size, quantization, context length, GPU offload, throughput, and concurrency must be selected from measured benchmarks on this host. Do not claim a model fits or performs adequately before testing it.
- Initial concurrency should be conservative; simultaneous contexts can increase memory demand substantially even when model weights are shared.

## Candidate platform shape

The operating-system choice preceded the reported installation; installation alone is not a compatibility test:

- The standard **Xubuntu 26.04 LTS Desktop, 64-bit ISO** was selected for the 128 GB-class SSD, and a Xubuntu installation was subsequently reported successful. Confirm the installed release. Its Xfce desktop and included applications support the intended local management/gaming use, subject to hardware tests. Xubuntu support runs through April 2029; schedule an upgrade before then. Use Ubuntu's packaged recommended NVIDIA driver rather than a vendor `.run` installer. Verify the GTX 1650, display switching, suspend, Wi-Fi, Ethernet, audio, and Minecraft Java on this machine before relying on it. See the [Xubuntu release and notes](https://xubuntu.org/release/26.04/) and [Ubuntu 26.04 NVIDIA guidance](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/#nvidia-drivers). The [Minecraft launcher](https://www.minecraft.net/en-us/download) provides a Debian-based Linux download; Java Edition is supported on Linux.
- The [26.04 release notes](https://xubuntu.org/releasedocs/26.04/release-notes/) list an installer issue that may select two root partitions. Inspect the final partition summary and actual drive model/capacity before committing any disk change. Its reported graphical SSH-agent issue also means SSH key convenience in the desktop should be tested rather than assumed.
- The OS was intended for the Kingston SSD; confirm its post-install partition layout and health before treating that placement as verified. Keep the Toshiba HDD as a separately mounted data/game/model volume only after its backup gate passes; do not put active services, swap, or system files there by default. Free-space targets, filesystem, mount points, encryption, and any later HDD erase scope remain `TODO`. An SSD replacement may be a later improvement if updates, applications, and model caches outgrow 128 GB.
- Start with the local desktop and basic administration. Reassess the AI deployment scope at the retained 8 GB before adding inference, a web UI, or API exposure; driver verification, access design, and sustained thermal tests remain required. Desktop gaming and inference share the 4 GiB GPU; define a reliable pause/resume procedure for gaming before accepting any later AI service.
- If the packaged NVIDIA driver or sustained cooling fails on this hardware, pause AI deployment and reassess the driver or platform choice.

### Hardware and power acceptance checks

**Power and battery:** The operator reported putting the battery back on 2026-12-09 and deferring AC-only conversion. The earlier AC-only startup lit the keyboard but showed no image; normal boot was later reported with one 8 GB module, indicating the memory configuration contributed to that incident. Before any later AC-only conversion, test stable operation, cold boot after AC loss, wired Wake-on-LAN from the intended power states, and safe shutdown on the selected APC UPS. Keep the built-in display, keyboard, and touchpad checks open. Measure the Acer after recovery and after commissioning any GPU workload. See [Configure UPS Protection](configure-ups-protection.md) for shutdown and restart tests and [Establish Remote Recovery](establish-remote-recovery.md) for independent access.

**Touchpad follow-up:** The [2026-12-10 touchpad incident](../history/incidents/2026-12-10-acer-touchpad.md) has recovered in the reported session after RustDesk was stopped and Fn+F7 was pressed; the touchpad kept working after RustDesk restarted. Check function after a cold reboot. If the failure recurs, compare device detection and physical input before selecting a repair. Keep the USB mouse available as a fallback.

Xubuntu provides a [Power Manager](https://docs.xubuntu.org/user/C/hardware-devices.html) with separate display and laptop power settings. Configure the display to switch off after inactivity while automatic system suspend is disabled on AC power; then verify that SSH and a harmless test workload remain available after the screen goes dark. Screen blanking, screen locking, and system suspend are distinct outcomes. Closing the lid may be handled by both the desktop power manager and [systemd-logind](https://www.freedesktop.org/software/systemd/man/latest/logind.conf.html); verify the observed result rather than relying on a single setting. Prefer open-lid screen-off operation until closed-lid airflow and temperatures have passed a sustained workload check. If the lid blocks ventilation or causes excess heat, leave it open.

| Test stage | Required observations |
| --- | --- |
| Before erasing, Xubuntu live USB | UEFI boot; both disks identified by model/capacity; internal display and brightness; keyboard, touchpad, USB, Wi-Fi, Ethernet, Bluetooth, and audio. Under a modest, supervised workload, confirm that the fans respond without NitroSense; record any available temperatures. Note any untested webcam, external display, or special keys. Basic live graphics do not prove the proprietary NVIDIA driver or CUDA. |
| After installing the packaged driver | Secure Boot/MOK result if prompted; `nvidia-smi` detects the GTX 1650; local display, external display if used, brightness, Minecraft Java launch, and one small GPU workload. [Ubuntu's supported packaged driver path](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/#nvidia-drivers) and [Secure Boot module signing](https://documentation.ubuntu.com/security/security-features/platform-protections/secure-boot/) apply. |
| Before calling the node always-on | On AC power, test display-off with network/SSH and workload still alive; test lid close and reopen separately; confirm no unintended suspend, reconnect, or NVIDIA GPU loss; check temperatures, fan operation, and airflow under sustained load. Ollama notes [possible GPU detection loss after Linux suspend/resume](https://docs.ollama.com/gpu), reinforcing the no-suspend service requirement. |

The Acer's precise firmware, cooling behavior, special-key support, and peripheral compatibility are `UNKNOWN` until these checks run. Acer's [NitroSense](https://community.acer.com/en/en/kb/articles/16481) is a Windows utility for temperature, fan-speed, and power-plan controls. It will not carry over with a Linux installation, and equivalent model-specific manual fan control is not established. The embedded controller is expected to manage fans automatically, but verify this on the Acer in the live USB and under sustained post-install load; do not treat that expectation as a measured result. Use observed automatic fan response and CPU/GPU temperatures, plus unobstructed vents and conservative workload limits, rather than an unverified third-party fan utility. The [AN515-54 manual](https://global-download.acer.com/GDFiles/Document/User%20Manual/User%20Manual_Acer_2.0_A_A.pdf?BC=ACER&LC=en&OS=ALL&SC=AAP_2&Step1=NOTEBOOK&Step2=NITRO&Step3=NITRO+AN515-54&acerid=637024736673988138) says not to obstruct its base ventilation openings. If automatic cooling proves inadequate, stop the planned continuous workload and revisit cooling or platform choice before wiping or commissioning, as applicable. A passing live USB is necessary but does not establish full compatibility for the final NVIDIA and 24/7 configuration.

### Distribution comparison (2026-11-26)

| Option | Benefit for this Acer | Reason it was not selected first |
| --- | --- | --- |
| [Xubuntu 26.04 LTS](https://xubuntu.org/release/26.04/) | Xfce desktop, Ubuntu NVIDIA packaging, and an LTS release suitable for an unattended service plus local browser/game use. | Support ends April 2029, sooner than Ubuntu's base LTS; the live USB and packaged driver must still pass hardware checks. |
| [Xubuntu 26.10](https://xubuntu.org/release/26.10/) | Newer kernel and Xfce fixes, including a Power Manager brightness-device fix; a useful fallback if 26.04 has a demonstrated hardware issue. | Regular nine-month release with support ending July 15, 2027, requiring an earlier version upgrade on an intended always-on node. Neither release supplies Acer NitroSense on Linux. |
| [Ubuntu Desktop 26.04 LTS](https://documentation.ubuntu.com/release-notes/26.04/summary-for-lts-users/) | Direct Ubuntu documentation, NVIDIA packaging, and longer base support. | GNOME is a heavier desktop than this 8 GB RAM, 128 GB SSD node needs for its mainly service-oriented role; its desktop features are not required here. |
| [Linux Mint 22.3 Xfce](https://linuxmint.com/download_all.php) | Familiar desktop, Ubuntu-family packages, graphical driver manager, and support through April 2029. | It is based on Ubuntu 24.04, so Xubuntu 26.04 provides a newer Ubuntu base while retaining Xfce. Mint remains a reasonable fallback if the operator prefers its desktop workflow. |
| [Debian 13 with Xfce](https://www.debian.org/News/2025/20250809) | Conservative server foundation, Xfce option, and approximately five years of project support. | [NVIDIA driver packaging](https://wiki.debian.org/NvidiaGraphicsDrivers) requires more care for the intended CUDA/gaming mix; Ubuntu's packaged-driver path is simpler for the first installation. |
| [Fedora Xfce 44](https://fedoraproject.org/spins/xfce/download/) | Current kernel/desktop stack and an Xfce spin. | Fedora's [roughly 13-month release lifecycle](https://fedoraproject.org/wiki/FAQ) means more frequent major upgrades for an intended 24/7 node; NVIDIA/CUDA setup would need a separate compatibility review. |

These differences affect maintenance and setup effort more than the Acer's AI ceiling. The 4 GiB GPU VRAM and installed/planned RAM remain the primary model-fit limits on every distribution.

### Capacity, upgrades, and later replacement

- **Initial OS phase:** The Acer should be a graphical Lab management terminal and occasional Minecraft Java client after hardware/driver checks. It is not yet an AI service. The existing 128 GB-class SSD can hold the OS and routine applications if current drive health is acceptable and model/game storage is managed. Its limited capacity and the HDD's slower loading are constraints, not reasons to delay a clean OS install automatically.
- **Possible first AI phase:** The earlier 16 GB upgrade is deferred after a memory slot was reported nonworking. Decide whether a limited trial at the retained 8 GB is worthwhile before relying on local AI. The GTX 1650's 4 GiB VRAM is the hard GPU residency limit; the desktop also uses some VRAM. Any trial should begin with one user, one small quantized text model, a modest context, and no parallel requests. For scale only, Ollama lists a [4B quantized model at 2.5 GB](https://ollama.com/library/qwen3:4b) and an [8B quantized model at 5.2 GB](https://ollama.com/library/qwen3:8b) on disk; inference also needs context and runtime memory, so neither is a fit guarantee. [Ollama supports GPU/CPU split and reports placement](https://docs.ollama.com/faq); larger models may spill to system RAM and respond more slowly. Model quality, speed, context, and thermal limits remain unmeasured on this Acer. Large-model quality, multiple simultaneous users, image generation, and sustained camera/video workloads are not accepted capabilities.
- **Optional Acer upgrades:** A larger SSD is worth considering if OS updates, Minecraft/modpacks, caches, or frequently used models outgrow the 128 GB SSD. Keep bulk models/datasets on the 1 TB HDD if its health is good, accepting slower load times; [Ollama can use a separate model directory](https://docs.ollama.com/faq). Reassess the reported nonworking slot before considering any later RAM purchase; the firmware-reported 32 GB maximum is not evidence that both slots are usable. RAM does not increase GPU VRAM. Cooling maintenance and sustained thermal behavior may matter more than additional RAM.
- **Future stronger PC:** Decide later whether it replaces the Acer's AI role or becomes a second node. Keep valuable prompts, configuration, project data, and knowledge sources backed up independently of the laptop; use a stable service name/interface and avoid clients hardcoding the Acer's physical identity. Benchmark the new PC, migrate the service and approved access path, then repurpose the Acer as a management/gaming terminal, fallback node, or remove it from continuous service. This is a migration direction, not a deployed second host or a hardware purchase recommendation.
- **Gaming:** Pause or unload the AI workload before playing, verify the GPU memory is released, and resume it afterward; define and test the exact mechanism when the runtime is selected. [Ollama documents model unload and keep-alive controls](https://docs.ollama.com/faq). No simultaneous game/inference performance target is required.

Future service candidates, not deployment decisions:
- Ollama is a candidate inference manager with a local API. Its current hardware documentation supports NVIDIA GPUs with compute capability 5.0 or newer subject to driver requirements; the Acer's exact compatibility must be verified. See [Ollama hardware support](https://docs.ollama.com/gpu).
- `llama.cpp` is a candidate when lower-level control over quantization, GPU-layer offload, context, and an OpenAI-compatible local server is valuable. See its [official CUDA build documentation](https://github.com/ggml-org/llama.cpp/blob/master/docs/build.md).
- Open WebUI is a candidate multi-user browser interface compatible with Ollama and OpenAI-compatible APIs. See [Open WebUI documentation](https://docs.openwebui.com/).

Specific model families and quantizations remain `TODO` until current candidates are evaluated and benchmarked on the Linux installation.

## Security boundaries for future agentic use

- Keep the inference API and host management interfaces on the private Lab path. When the AI service is hosted, decide whether a distinct authenticated chat-UI route for other clients is needed; a public Cloudflare route has not been approved. See the [segmentation decision](../decisions/0003-segmented-services-and-remote-access.md).
- Separate research/chat capability from device actuation. The model should not receive unrestricted router, hypervisor, Home Assistant, camera, lock, alarm, or network-administration credentials.
- Use a dedicated integration identity, least-privilege permissions, action allowlists, validation, audit logs, and explicit human approval for consequential actions.
- Start Home Assistant integration read-only. Add narrowly scoped actions only after threat modeling and testing.
- Keep tokens outside prompts, model context, chat logs, source control, and repository-managed configuration. Home Assistant's REST API uses bearer tokens, which must remain in private secret storage. See the [Home Assistant REST API documentation](https://developers.home-assistant.io/docs/api/rest/).
- Define retention and consent rules before storing microphone audio, camera imagery, transcripts, or observations about household members and guests.

## Verification gates

- [x] Collect and sanitize the Acer pre-install inventory.
- [ ] Review remaining backup categories and recovery information after the SSD installation; NAS retrieval and an independent-copy retrieval were operator-reported passed on 2026-11-27, but full coverage was not confirmed before installation.
- [x] Select the Linux distribution direction and document the decision (Xubuntu 26.04 LTS).
- [x] Install Xubuntu on the Acer SSD (operator-reported successful 2026-11-28; post-install verification pending).
- [ ] Verify NVIDIA driver and GPU compute support.
- [ ] Install and benchmark candidate runtime/model combinations.
- [ ] Select model, quantization, context limit, and concurrency from measured results.
- [ ] Configure lid/display behavior without suspending the 24/7 service unintentionally.
- [ ] Measure sustained CPU/GPU temperatures and verify unobstructed airflow before approving closed-lid inference.
- [ ] Restrict and verify local/Tailscale access before enabling integrations.
- [x] Test private remote control of the Acer's physical Xfce desktop over Tailscale (operator-reported successful 2026-11-28; temporary session stopped).
- [ ] Configure and verify persistent remote control across screen lock, logout, reboot, and display-off; preserve a local recovery path.
- [ ] At AI deployment, decide and test any approved non-Tailscale chat access while denying unrelated Lab and inference endpoints.

## Historical pre-install file-preservation guidance

The SSD installation was reported complete on 2026-11-28. This section records the earlier backup and imaging procedure; it is not an instruction to image the former Windows SSD now. The Toshiba HDD's post-install contents remain unverified and must be reviewed before any later erase or format.

Before erasing either drive, the operator was advised to review both the Windows system drive and the secondary drive. The 2026-09-14 storage snapshot and media-size mismatch are preserved in [Acer pre-install history](../history/acer-preinstall.md). Selected files from both drives were reported copied to the NAS; opening important files from that copy and retrieving a second independent copy were reported passed on 2026-11-27. Email and browser coverage and complete copy scope remain `UNKNOWN`. The read-only [Windows backup audit](../../scripts/audit-windows-backup.ps1) was available to inspect common and non-standard locations before the SSD erase; no audit result was reported. Raw reports belong in the private reference directory. The Toshiba 1 TB HDD remains intended for AI model/data storage, but its post-install contents have not been checked. A full SSD image was considered as an optional temporary fallback, but none was reported created before Xubuntu replaced the Windows SSD.

**Historical image sizing:** The SSD was last measured at 119.24 GiB, and the Windows C: volume at 118.12 GiB; approximately 2 GB free was reported on 2026-11-26. A raw image of the entire SSD would have been about 119.24 GiB before metadata/format overhead. A used-block image of C: would have started from roughly 116 GiB of occupied volume data before compression; its final size could not be known from free space alone. No such image was reported created.

**Historical optional offline SSD-to-HDD image:** This option was considered before the SSD installation; no image was reported created. It is no longer a way to recover the former Windows SSD. The contemplated method was [Clonezilla Live AMD64](https://clonezilla.org/downloads.php) `device-image` > `local_dev` > `savedisk`, storing a whole-Kingston-SSD image as files on the Toshiba data partition rather than cloning to or erasing the HDD. The estimate was at least approximately 130 GiB of HDD free space. Any such image would have remained in the same laptop and required an independent verified copy. See [Clonezilla's save-disk procedure](https://clonezilla.org/show-live-doc-content.php?topic=clonezilla-live%2Fdoc%2F01_Save_disk_image).

- Review `%USERPROFILE%\Desktop`, `Documents`, `Downloads`, `Pictures`, `Videos`, `Music`, and `Saved Games`, plus OneDrive equivalents. Confirm Files On-Demand items are actually downloaded or synchronized before relying on a removable copy.
- Review selected `%APPDATA%` and `%LOCALAPPDATA%` data: browser profiles, editor settings, game saves (especially Minecraft worlds, screenshots, resource packs, modpacks, and launcher profiles under `%APPDATA%\.minecraft` and any third-party launcher location), and application databases. Do not blindly restore all Windows app data into Linux.
- Review repositories, scripts, VM disks, databases, media libraries, and project folders outside the standard profile. Inventory and export WSL distributions and containers separately.
- Check locally stored email archives (`.pst`, `.ost` only if actually needed and recoverable), contacts, notes, financial/tax records, creative work, save files for other games, and application-specific projects or export formats. Confirm whether sync/cloud copies can be retrieved on another device rather than relying on their visible names on C: or D:.
- Check every user account and the top level of both drives for non-standard folders, unpushed Git work, local-only databases, installers or configuration that cannot easily be recreated, and files inside application-managed libraries. Keep a private include/exclude list; do not publish personal filenames.
- Preserve browser bookmarks and required profile data through supported sync or explicit export. Preserve existing SSH keys only if needed and only in encrypted private storage; replacement keys may be safer.
- Keep any required BitLocker recovery key, Windows license/account information, and software-license records in a suitable secret manager or other protected location, never in this repository.

Do not copy `C:\Windows`, `Program Files`, `Program Files (x86)`, or all of `ProgramData` as an application backup. Reinstall applications on the destination OS. Verify the backup by opening representative files from the removable drive before erasing either internal disk. Microsoft identifies Desktop, Documents, Pictures, Videos, and Music as standard Windows Backup folders; OneDrive folder status still needs explicit review. See [Microsoft Windows Backup](https://support.microsoft.com/en-us/windows/experience/backup-recovery/back-up-and-restore-with-windows-backup) and [OneDrive folder backup](https://support.microsoft.com/en-us/onedrive/back-up-your-folders-with-onedrive).

## Historical operator installation sequence

The following sequence records the installation plan used before the reported Xubuntu installation. Do not repeat its erase steps as post-install maintenance.

1. Finish the file audit on both drives, especially email and browser data. Inspect the NAS copy directly, open examples from each important category, and test retrieval from an independent copy of irreplaceable files. Record privately what was excluded and whether any account, license, recovery key, browser, email, game, WSL, or application export is still needed. If choosing the optional SSD image, create and check it before erasing the SSD. Keep the laptop intact if any essential item cannot be recovered.
2. Check current SMART/health, actual capacity, and free space for both Acer disks. Prepare a different, working installation USB from the official Xubuntu 26.04 LTS **Desktop 64-bit** image, verify its checksum and the written media/boot, and retain a Windows recovery path if an exact return to Windows matters. The prior 58 GB USB with a persistent current read-only state is not the installer target. The USB is installer media, not the sole backup.
3. Boot the Xubuntu live environment without installing. Check local display, keyboard, touchpad, Wi-Fi, wired Ethernet, sound, USB, and whether both internal disks appear by their expected model and capacity. Check firmware storage mode, Secure Boot behavior, and power settings. Stop on an unexplained disk, boot, or device mismatch.
4. At the operator-run installer **on the Acer**, review the final disk/partition summary before accepting any erase. Identify the 128 GB-class Kingston SSD and 1 TB-class Toshiba HDD by model and capacity, not by drive letters or disk numbers from another Windows computer. Put the OS on the Kingston SSD and leave the Toshiba HDD untouched during this first installation; format it separately only after its own backup/category gate is complete and the data layout is understood. Avoid the release-note two-root-partition issue. Record the actual choices privately.
5. After the first boot, apply updates and the Ubuntu-packaged recommended NVIDIA driver; complete any Secure Boot module-signing enrollment prompted by Ubuntu. Verify the display and `nvidia-smi`, storage mounts, network, suspend/lid behavior, and one Minecraft Java launch. Then configure local administration and backups. Defer the AI service and 24/7 closed-lid operation until RAM, thermals, and access tests pass.

If the installer fails before a disk change, leave the internal disks untouched and revise the plan. If installation has erased a disk, recover only from a verified backup and reinstall; do not assume the NAS migration copy is a full Windows recovery image.

## Physical-desktop remote control

**Status:** A temporary TigerVNC/`x11vnc` session over the Acer's direct tailnet connection was operator-reported successful on 2026-11-28, then stopped with Ctrl+C. [RustDesk](../services/rustdesk.md) 1.5.5 was installed and screen control was reported working on 2026-12-10 from a Windows laptop on the HomeLab LAN using the Acer's RustDesk ID; direct-versus-relay transport and reboot persistence remain unverified. The operator intends the Acer to be a wired Lab device without a permanent direct tailnet identity; external clients should reach its Lab address through an approved subnet router. This target has not been implemented or tested. The current HP-hosted subnet router is a failure dependency until an independently powered recovery path is deployed. Keep remote-control ports unforwarded on the household router.

1. On the Acer, verify a successful SSD boot, network connection, installed release (`cat /etc/os-release`), and X11 desktop session (`echo "$XDG_SESSION_TYPE"`). Resolve any failed installer state before remote setup.
2. The Acer was reported joined directly to the tailnet on 2026-11-28, with inbound SSH from the personal laptop working. [Linux subnet-route acceptance](https://tailscale.com/docs/features/client/manage-preferences) was then enabled, and outbound lab access was reported working. Verify membership, intended targets, and policy before relying on this path. Do not publish authentication URLs or private addressing.
3. The one-session test used the Ubuntu-packaged [x11vnc](https://packages.ubuntu.com/resolute/x11vnc) server and TigerVNC viewer. Its [upstream description](https://github.com/LibVNC/x11vnc) confirms it shares a real X display. A private VNC password and Tailscale-bound listener were instructed; their final settings were not independently inspected. Keep the VNC password out of the repository. Verify whether the screen remains controllable after locking and after the display powers off. Do not assume access before graphical login or after a reboot; plan a separate recovery path for those cases.
4. Verify RustDesk's startup service and whether the ID-based session uses direct or relayed transport. If the intended long-term path is the Acer's Lab address, configure and test that mode from an external tailnet client through the subnet router, including after screen lock, logout, display-off, and reboot. Only after that path and a local recovery path work should the operator remove the Acer's direct tailnet enrollment. Review the host firewall and access policy for the chosen connection mode. [xrdp](https://packages.ubuntu.com/resolute/xrdp) is an alternative if a separate remote desktop session is acceptable; it does not meet the current same-screen requirement by default.

**Deferred desktop customization:** The operator wants to revisit RustDesk's running-window and tray icons on Xubuntu. No icon change is reported complete. After remote-access recovery is verified, inspect the installed RustDesk version and packaged icon assets, distinguish the Xfce launcher from the running-window and tray icons, and choose a reversible change that survives package updates where possible. Keep a working local access path before restarting RustDesk.

**Recovery:** If the screen service fails, use the Acer's retained display and keyboard with the touchpad or external USB mouse locally. If tailnet enrollment fails, retain ordinary local access and revisit the tailnet policy or network connection before depending on remote access.

## Desktop automation evaluation

The official Linux ChatGPT app is installed, and direct Dot terminal and repository access has been verified. The standalone X11 adapter passed a follow-up screenshot, click, and text test in a disposable Xfce display with temporary compatibility helpers. Targeted input and window capture were then verified on a dedicated non-admin physical desktop without RustDesk. The operator account has a separate attended launcher that is off by default. Live browser-window capture was verified after operator enablement, and window-only region capture was verified in both sessions. Reboot recovery remains open. Codex tool UI registration was not configured. See the [test record](../history/acer-x11-computer-use-evaluation.md) for the evidence and deployment gates.

## Unattended Webster VM migration

**Status:** Guest and desktop deployed and tested on 2026-12-11. Routine work with the physical host awake and locked is verified. **ChatGPT reconnect after reboot is not fully unattended**: the operator still unlocks the encrypted guest keyring. The former physical account and old VNC components remain in place. The [host record](../hosts/acer-nitro-5.md#webster-desktop-vm) owns current configuration and the [dated test record](../history/acer-x11-computer-use-evaluation.md#2026-12-11--webster-vm-rollout) owns implementation evidence.

### Operator access and reboot recovery

1. Reach the physical Acer with RustDesk or its local console and sign into the operator's desktop. Open **Webster VM**, or select the guest in Virtual Machine Manager's local system QEMU connection. Follow any normal desktop trust prompt only after verifying that the launcher opens the expected local console. Closing the viewer does not shut down the guest.
2. After an Acer reboot, allow the guest and Xfce to start automatically. If ChatGPT is offline and the guest prompts to unlock its login keyring, the operator enters the **guest** keyring password directly in that prompt, not the physical account password. Verify that the guest appears as a distinct connected device and that capture and input work. If the VM is not running, diagnose libvirt before opening the viewer; distinguish host boot, guest boot, and desktop-app authentication.
3. Keep the Acer awake for unattended tasks. The operator may lock the physical screen and leave its screensaver on. The guest is configured for continuous desktop work, separately from the host's lock policy. Keep the control adapter's session and lock checks in place. Actual display-off without suspend and long idle recovery are still to be verified under the intended AC and lid settings.

### Remaining verification

- Evaluate a protected startup method for the guest keyring, beginning with read-only inspection of the Acer's physical TPM and encrypted storage. Do not write the keyring password to a script or make the keyring passwordless. If a protected design is approved and implemented, run a cold boot test with no host login, viewer, or guest input; verify reconnect, screenshot, and a disposable input test. Keep the manual unlock path as fallback.
- Verify guest egress against the lab's approved access policy; do not treat NAT as outbound isolation. Verify the local console has no LAN listener. Preserve RustDesk and existing host routes; obtain approval before any network changes.
- Measure host and guest memory pressure while Firefox and ChatGPT run and the viewer is open. Check whether the host stays awake on AC while the physical display is blank and whether guest interaction leaves the locked host unaffected. Do not decide on a RAM purchase or local GPU inference from one idle snapshot. The HDD, physical drivers, disk/key management, and local inference remain separate work.

### Rollback and cleanup

Retain the old physical Webster account until the operator approves cutover cleanup and any remaining local work has been reviewed and backed up. If the guest stops being usable, the operator can disable guest autostart and return to the original account without changing the physical desktop's lock or RustDesk. Audit the unused `x11vnc` package, launchers and user configuration before removal; test the VM console, guest controls and RustDesk afterwards. In a separate approved step, retire the old device connection and host account. Do not uninstall the system-wide ChatGPT app just to remove one account.

### References

- [Ubuntu: libvirt and KVM](https://ubuntu.com/server/docs/how-to/virtualisation/libvirt/)
- [libvirt: local guest console options](https://libvirt.org/formatdomain.html#graphical-framebuffers)
- [libvirt: NAT and firewall behavior](https://libvirt.org/firewall.html)
- [libvirt: guest autostart](https://www.libvirt.org/manpages/virsh.html#autostart)
- [GNOME Keyring: login unlocking](https://wiki.gnome.org/Projects/GnomeKeyring/Pam)
- [Architecture decision](../decisions/0007-separate-webster-acer-vm.md)
