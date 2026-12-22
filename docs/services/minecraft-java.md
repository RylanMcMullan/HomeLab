# Minecraft Java Server

**Status:** Reported deployed on the [Raspberry Pi 5](../hosts/raspberry-pi-5.md). Public gameplay uses playit.gg; administrative access is separate and uses the private [Tailscale subnet router](tailscale.md). The [original setup record](../history/minecraft-java.md) is historical evidence, not a live inventory.

## How the pieces fit

- The Pi runs the Paper Java server from an external SSD that also holds the operating system. The local world was migrated rather than generated from scratch.
- The Playit agent connects outbound and forwards the public game tunnel to the local Minecraft listener. Keep SSH and any management dashboard off the public game tunnel.
- Use the approved private LAN or Tailscale path for SSH into the Pi, then inspect the service and journal. SSH access via Tailscale was reported working on 2026-12-20, with operator-provided command output from the Pi. The remote path depends on the existing HP-hosted subnet router; direct Pi enrollment and the exact route remain unverified. Keep a local fallback for maintenance.

## Files and runtime

| Item | Location or observed baseline | Live status |
| --- | --- | --- |
| Working directory | `/opt/minecraft` | Effective systemd working directory verified on 2026-12-20. The directory occupied approximately 660 MiB at the check |
| Launcher and server binary | `/opt/minecraft/start.sh`, `/opt/minecraft/paper.jar` | The running JVM command line contained `-Xms4G`, `-Xmx4G`, `/opt/minecraft/paper.jar`, and `--nogui` on 2026-12-20. Verify effective service launcher and Java executable |
| World data | `/opt/minecraft/world/level.dat` observed in the migrated world | The `world` directory occupied approximately 432 MiB on 2026-12-20. Verify active `level-name` and dimension layout |
| Java and Paper | Debian OpenJDK 25.0.4.1 headless; Paper 26.2 build 121 | Shell `java -version` showed OpenJDK 25.0.4.1 on 2026-12-20. The journal startup record matched the running systemd main process and identified Minecraft 26.2, Paper build 121 (stable API). Effective Java executable and update history remain `UNKNOWN` |
| Plugins | `/opt/minecraft/plugins` | The directory occupied approximately 632 KiB; a top-level JAR search returned no matches on 2026-12-20. Full plugin inventory remains `UNKNOWN` |
| Runtime identity | Dedicated `minecraft:minecraft` | Effective systemd user and group verified on 2026-12-20. Verify file ownership |
| Minecraft supervisor | `minecraft.service` | Loaded, active, enabled, and had a nonzero main process ID on 2026-12-20. Configured with `Restart=on-failure`, SIGINT (signal 2), and a two-minute stop timeout. A 2026-12-21 cold-backup attempt confirmed the final world save and unit restart. Both production services were reported active and client gameplay working after the 2026-12-22 trial. The exact external connection route remains unverified |
| Playit | APT-installed agent | Package version `1.0.9-1`; `playit.service` was loaded, active, enabled and had a nonzero main process ID on 2026-12-20. Verify game target and end-to-end reachability separately |
| Backups, monitoring, patch state | `/var/backups/minecraft` (initial local cold archive), NAS `Backup/minecraft-backups` | A 462 MiB archive passed its SHA-256, expected-member and archived credential-field checks on 2026-12-21. The NAS read-back matched the source SHA-256, and the final archive and checksum sidecar were published on 2026-12-22. An isolated restore and private gameplay test were reported successful on 2026-12-22. [Recovery evidence](../history/minecraft-java.md#2026-12-22--isolated-restore-reported-successful). No verified recurring Minecraft backup job or production management dashboard; patch availability remains `UNKNOWN` |

### Crafty Controller trial (2026-12-22)

Crafty Controller v4.11.1 was installed into a dedicated unprivileged account and virtual environment on the Pi; the tag and dependency check were command-verified. The operator reported successful browser reachability via HTTPS on the existing private administration path and supplied the authenticated server-create/import screen. An imported server copy successfully started, stopped and accepted a client join through the Crafty trial by operator report. The panel is under evaluation, with credential replacement/MFA, process/listener checks, CLI parity, player management and Playit integration still to be confirmed. The panel trial uses the transient `crafty-trial.service`; a boot-persistent deployment is planned after acceptance. Production ownership remains with `minecraft.service`. [Trial history](../history/minecraft-java.md#2026-12-22--crafty-trial-preflight).

### Game configuration (2026-12-20)

Operator-provided read-only output from `server.properties` showed the following configured values. Effective per-world overrides and performance under load are still unverified.

| Setting | Value |
| --- | --- |
| `view-distance` | 8 chunks |
| `simulation-distance` | 6 chunks |
| `max-players` | 20 |
| Account authentication (`online-mode`) | Enabled |
| Whitelist (`white-list`) | Enabled |
| RCON (`enable-rcon`) | Disabled |

During inventory, check `server.properties` for the active world and listener settings. Locate player-access lists, plugin configuration and data, any extra worlds, and logs without assuming every candidate file or directory exists. If the server is managed by systemd, inspect its journal first; also check whether Paper writes `logs/latest.log` in its working directory. Keep raw output, access lists, private addresses, operational endpoints, and credentials outside Git. Never remove a session lock or start a second Java process to troubleshoot a possibly active world.

The [inventory, backup, and dashboard plan](../plans/harden-minecraft-server.md) is the next stop for administration work. Nothing in this record changes the live server.
