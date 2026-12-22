# Minecraft Java Server History

## September 2026 — Pi installation and world migration

- The [Raspberry Pi 5](../hosts/raspberry-pi-5.md) ran 64-bit Raspberry Pi OS Lite from the external USB SSD. September 2 setup output showed an ext4 root and a vfat boot filesystem on the SSD, with ARM kernel 6.18.39 at the time.
- Setup output showed Debian OpenJDK 25.0.4.1 headless. Paper 26.2 build 121 was imported and renamed to `/opt/minecraft/paper.jar`. The launcher at `/opt/minecraft/start.sh` used `-Xms4G -Xmx4G` and `--nogui`, with a dedicated `minecraft:minecraft` identity.
- The local Lunar-client shared world was exported as an archive of about 127 MiB and moved onto the Pi. The migrated `/opt/minecraft/world/level.dat` was observed. LAN startup was reported; player inventories, all dimensions, and all world content were not individually verified.
- A prior background or detached Java instance was associated with a session-lock problem. After stopping it, the operator's checks showed no Java process and no Minecraft listener. That supported the diagnosis; it did not establish that a lock file should be removed or that a live world could be safely opened twice.
- The original chat proposed a `minecraft.service` running Java directly under the dedicated account, restarting on failure, sending SIGINT on stop and waiting up to 120 seconds. Treat those as proposed values until the live effective unit and shutdown behavior are checked.
- The APT-installed Playit agent was shown running in the foreground as v1.0.9 with a green tunnel indicator. The chat did not prove background persistence, boot startup, or an external client join. The later [current service record](../services/minecraft-java.md) records the reported public game route without publishing its endpoint.
- The private administration design used the existing HP-hosted [Tailscale subnet router](../services/tailscale.md), rather than enrolling the Pi directly. Hostname resolution and verified private access from outside the LAN were not established in the setup evidence.

Evidence summarized from the original setup conversation, separating operator reports and terminal output from suggested commands. No live checks were run while reconstructing this record. See [Harden Minecraft Server](../plans/harden-minecraft-server.md) for follow-up.

## 2026-12-20 — Initial read-only baseline

The operator reported connecting to the Pi through Tailscale and provided output from read-only commands in the SSH session. The commands showed Debian 13.6 (trixie), kernel `6.18.39+rpt-rpi-2712`, OpenJDK 25.0.4.1 in the shell, and both `minecraft.service` and `playit.service` loaded, active and enabled with nonzero main process IDs.

- RAM: 7.9 GiB total, 5.0 GiB used, 2.8 GiB available. Swap: 2.0 GiB total, zero used.
- Root filesystem containing `/opt/minecraft`: 117 GiB total, 5.5 GiB used, 107 GiB available, 5% used.
- Temperature: 46.6°C. Player count and workload at the time were `UNKNOWN`.

This was a point-in-time snapshot; effective Java launch flags, Paper and Playit versions, access controls, world size, NAS backups and representative player-load measurements remained pending. Current records: [Raspberry Pi 5](../hosts/raspberry-pi-5.md) and [Minecraft Java server](../services/minecraft-java.md).

Additional read-only checks in the same session showed the effective Minecraft working directory `/opt/minecraft` and systemd user/group `minecraft:minecraft`. The service was configured to restart on failure and use SIGINT with a two-minute stop timeout. The journal's September 4 startup record matched the active main process and identified Minecraft 26.2 and Paper 26.2 build 121 with the stable API. The Playit APT package query returned `1.0.9-1`. The Minecraft directory occupied approximately 660 MiB in total.

The server properties showed view distance 8, simulation distance 6, maximum players 20, authenticated online mode and whitelisting enabled, and RCON disabled. Per-world overrides, actual player-load performance, clean stop and restart, effective JVM flags, and the backup/restore path still required verification.

The final read-only checks in this session found the running JVM's initial and maximum heap set to 4 GiB, using `/opt/minecraft/paper.jar` and `--nogui`. The `world` directory occupied approximately 432 MiB of the 660 MiB server directory. The plugin directory occupied approximately 632 KiB; the top-level JAR search returned no entries. `vcgencmd get_throttled` returned `0x0`. Nine timers were listed with abbreviated names and no visibly identified Minecraft backup timer. Other schedulers and backup copies were not established by this evidence. NAS storage validation and isolated backup recovery were the next actions. Representative player load, public reachability and clean stop remained to be tested.

## 2026-12-21 — First cold backup attempt

With no players online as reported by the operator, the operator ran a cold-backup procedure that stopped `minecraft.service`, created a sanitized recovery archive and restarted the service. The shutdown log confirmed all dimensions were saved. The output listed a 462 MiB gzip archive and a SHA-256 sidecar in `/var/backups/minecraft`, both owned by root with mode `0600`, and the Minecraft unit returned `active`. The archive's timestamp was 2026-12-22 04:18:04 UTC.

The procedure was intended to clear populated credential fields in the archive's `server.properties` and omit runtime logs. The final output also included an error about a missing intermediate uncompressed archive after the completed files were listed. The intermediate file was scheduled for removal by the procedure, so the error's cause remains unverified; validate the final archive, expected members and sanitized properties before NAS transfer. End-to-end join, NAS checksum comparison and isolated restore remain pending.

A subsequent operator-provided check returned `OK` for the final archive's SHA-256 checksum and listed the expected `world/level.dat`, `paper.jar`, `start.sh` and `server.properties` members. This verified the local archive's checksum and key contents despite the earlier intermediate-file error. The archived credential-field check, NAS copy verification and isolated restore remained pending.

The operator then extracted only the archived `server.properties` into a value-filtering pipeline. Its management-protocol secret, management TLS keystore password and RCON password fields all reported cleared. No credential values were disclosed. NAS transfer and isolated restore remained pending.

Operator-provided `smbclient` output then showed successful upload to a temporary filename in the nested NAS Minecraft backup folder and successful download to a separate Pi verification file. The downloaded size was 484,022,765 bytes, with reported transfer rates around 114,000 KiB/s in each direction. The operator also reported seeing the uploaded file in the NAS Files app. The read-back SHA-256 comparison and final archive/checksum publication remained pending.

The operator-provided SHA-256 output for the original gzip archive and the NAS read-back file showed identical hashes. This verified the transferred temporary archive's content. Publication under the final filename, the checksum sidecar transfer and an isolated recovery test remained pending.

## 2026-12-22 — First independent backup published

The operator-provided SMB output showed successful upload of the 100-byte checksum sidecar, rename of the checksum-matched temporary archive to its final filename and a directory listing containing the 484,022,765-byte gzip archive and sidecar on the NAS. The archive timestamp was 2026-12-22 04:18:04 UTC. This completed publication of the first verified copy on independent storage. Isolated recovery, representative player load and scheduled backup automation remained pending. [NAS transfer history](nas-installation.md#2026-12-21--minecraft-smb-archive-transfer).

For the recovery trial, the operator downloaded the published archive and checksum sidecar into a separate Pi staging directory. The sidecar was initially saved under an unintended local name during a duplicated SMB command. After correcting its filename, the operator reported the downloaded archive's checksum returned `OK`. Extraction and isolated startup remained pending.

The operator then extracted the verified NAS copy to a newly created test directory under `/srv`, separate from the live server. The extracted Minecraft directory was owned by `minecraft:minecraft` with mode `0755`; the restored `world/level.dat` had mode `0600`, and `paper.jar` had mode `0644`, both under the same runtime identity. Isolated startup, client join and representative world/inventory checks remained pending.

The operator reported that configuring the restored copy for a separate loopback listener worked. The test launch procedure will verify the loopback binding, distinct unused port and disabled remote management settings before stopping production in an empty-server window.

## 2026-12-22 — Isolated restore reported successful

The operator reported that the prescribed restore launch, private SSH-forwarded client join, world and inventory checks, test-server stop and production restart worked exactly as expected. The trial used the separate restored directory and the existing Java/Paper runtime. Detailed startup and shutdown output, individual dimension checks, elapsed time and independent external gameplay verification were not supplied. The verified NAS archive and operator-reported recovery test complete the initial backup/restore gate for the panel evaluation.

## 2026-12-22 — Crafty trial preflight

Operator-provided commands showed both production services active, no TCP listeners on the proposed restore and Crafty trial ports, ARM64 package architecture, Python 3.13.5 and no installed Git command. The Pi had 7.9 GiB total RAM, 5.9 GiB available and zero swap used, with 105 GiB available on the root filesystem. This was a point-in-time reading after the recovery trial; representative player load remained unmeasured. The panel installation was still pending.

The operator subsequently reported installing the Git, Python development/virtual-environment, pip and native build prerequisites for a manual Crafty installation. Individual installed package versions and the panel installation remained pending.

The operator subsequently reported the dedicated unprivileged Crafty account, stable release checkout and isolated Python dependency installation completed successfully. Release identity, dependency integrity, listener restrictions and first startup remained to be verified.

The operator-provided follow-up confirmed the exact `v4.11.1` tag and a successful pip dependency check. Source inspection showed the HTTPS server calls `listen` with a port and no bind address. The Pi had the `nft` utility available and no existing nftables tables were listed at that check. The operator reiterated Tailscale as the administrative access path. The panel had not yet been started; its private listener restrictions and the actual subnet-router ingress path still required verification.

The SSH peer address supplied by the operator matched the Tailscale subnet-router entry in the private 2026-09-30 Archer client inventory. The operator selected authenticated HomeLab LAN and existing Tailscale subnet access for the trial, deferring host firewall and DNS changes. The panel will use the existing private game-host route and its own HTTPS authentication. No additional public route was authorized.

After starting the native trial service, the operator reported Crafty loaded in the browser using the explicit HTTPS scheme. The previously attempted link without the scheme had failed. The first login, replacement of generated credentials, and import of an isolated server copy remained to be confirmed.

The operator subsequently supplied a screenshot of the authenticated Create New Server screen. It offered a new-server builder and a browser ZIP-upload import. The trial will use a ZIP from a separate extracted copy of the verified backup, configured for a private loopback test listener before upload. The production server directory will remain under its existing supervisor during the trial.

The operator selected the uploaded archive's `minecraft` directory containing the Paper jar, properties and world, then reported pressing Start on the imported Crafty trial. The game-process state and effective listener configuration were not yet established. Because the trial was configured for the same 4 GiB heap as production, the operator was instructed to stop the trial and check active processes and memory before a controlled empty-server start test.

The operator subsequently reported that the imported Crafty trial worked, including successful client join and starting/stopping the Minecraft server. The exact client route, start/stop logs, process and memory measurements, production recovery status and final listener state were not supplied. The operator elected to pause the work here. The functional browser-controlled trial is complete by report; the remaining acceptance checks include effective production status, credential replacement/MFA, player-access management, CLI integration, Playit controls and player-aware maintenance before any supervisor cutover. Firewall and DNS configuration remain a separate later effort.

The operator then reported both production systemd services active and gameplay working from the client after the trial. The final trial listener state and exact gameplay route remain unverified. The next session will evaluate mod-loader requirements and the desired plugin set before final server selection, pursue a measured 32-chunk view distance, and automate verified NAS backup publication and retrieval. Production cutover remains pending.
