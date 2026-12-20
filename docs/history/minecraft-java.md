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
