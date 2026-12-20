# Minecraft Java Server

**Status:** Reported deployed on the [Raspberry Pi 5](../hosts/raspberry-pi-5.md). Public gameplay uses playit.gg; administrative access is separate and uses the private [Tailscale subnet router](tailscale.md). The [original setup record](../history/minecraft-java.md) is historical evidence, not a live inventory.

## How the pieces fit

- The Pi runs the Paper Java server from an external SSD that also holds the operating system. The local world was migrated rather than generated from scratch.
- The Playit agent connects outbound and forwards the public game tunnel to the local Minecraft listener. Keep SSH and any management dashboard off the public game tunnel.
- Use the approved private LAN or Tailscale path for SSH into the Pi, then inspect the service and journal. This path depends on the existing HP-hosted subnet router when connecting remotely; direct Pi enrollment and current SSH reachability were not verified. Keep a local fallback for maintenance.

## Files and runtime

| Item | Location or observed baseline | Live status |
| --- | --- | --- |
| Working directory | `/opt/minecraft` | Original shell and launcher used this path; confirm before scripting |
| Launcher and server binary | `/opt/minecraft/start.sh`, `/opt/minecraft/paper.jar` | Launcher used `-Xms4G -Xmx4G` and `--nogui`; verify effective launch flags and jar |
| World data | `/opt/minecraft/world/level.dat` observed in the migrated world | Verify active `level-name`, other dimensions/world directories and actual disk usage |
| Java and Paper | Debian OpenJDK 25.0.4.1 headless; Paper 26.2 build 121 at setup | Current versions, update history, and plugin/mod inventory are `UNKNOWN` |
| Runtime identity | Dedicated `minecraft:minecraft` at setup | Confirm effective account and file ownership |
| Minecraft supervisor | `minecraft.service` was proposed | Verify effective unit, working directory, boot enablement, and stop behavior |
| Playit | APT-installed agent; v1.0.9 foreground dashboard showed a green tunnel in the setup chat | Verify whether `playit.service` is enabled, its configured game target, and real end-to-end reachability separately |
| Backups, monitoring, patch state | No scheduled job, verified restore, or dashboard established by the evidence reviewed | `UNKNOWN`; do not assume a copy exists |

During inventory, check `server.properties` for the active world and listener settings. Locate player-access lists, plugin configuration and data, any extra worlds, and logs without assuming every candidate file or directory exists. If the server is managed by systemd, inspect its journal first; also check whether Paper writes `logs/latest.log` in its working directory. Keep raw output, access lists, private addresses, operational endpoints, and credentials outside Git. Never remove a session lock or start a second Java process to troubleshoot a possibly active world.

The [inventory, backup, and dashboard plan](../plans/harden-minecraft-server.md) is the next stop for administration work. Nothing in this record changes the live server.
