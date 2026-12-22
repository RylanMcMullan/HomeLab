# Raspberry Pi 5

**Status:** deployed physical host. Its current known workload is the [Minecraft Java server](../services/minecraft-java.md).

## Hardware

- Raspberry Pi 5.
- 8 GB RAM.
- External fanxiang S101 128GB SSD 2.5" SATA attached via USB 3.0 is used for the operating system and server environment.
- Connector: StarTech SATA to USB Adapter, USB 5Gbps, 2.5in SATA III (USB3S2SAT3CB)
- Setup output on 2026-09-02 showed ext4 for root and vfat for boot on the SSD; current partition layout and SSD health are `UNKNOWN`. See [Minecraft setup history](../history/minecraft-java.md).

## Software and workloads

- Operating system: Raspberry Pi OS Lite (64-bit). Operator-provided command output on 2026-12-20 identified Debian 13.6 (trixie), kernel `6.18.39+rpt-rpi-2712`. Patch availability remains `UNKNOWN`.
- Primary workload: [Minecraft Java server](../services/minecraft-java.md).
- Minecraft and Playit have active, enabled systemd units as verified by operator-provided command output on 2026-12-20. Other workloads, backup process and monitoring remain `UNKNOWN`.

### Resource snapshot (2026-12-20)

Operator-provided read-only command output showed 7.9 GiB total RAM, 5.0 GiB used, 2.8 GiB available, and 2.0 GiB swap with zero use. The root filesystem containing the Minecraft server had a capacity of 117 GiB, 5.5 GiB used, and 107 GiB available (5% used). CPU temperature was 46.6°C at the snapshot. A subsequent `vcgencmd get_throttled` check returned `0x0`. Player activity and CPU load at that moment are `UNKNOWN`. See [Minecraft baseline history](../history/minecraft-java.md#2026-12-20--initial-read-only-baseline).

On 2026-12-22, the panel trial preflight showed 5.9 GiB available RAM, no swap usage, 105 GiB available SSD space, ARM64 package architecture and Python 3.13.5. Minecraft and Playit were both active. This point-in-time reading was taken after the restore trial and is separate from the earlier resource snapshot. [Trial preflight](../history/minecraft-java.md#2026-12-22--crafty-trial-preflight).

## Access

- Minecraft public reachability is provided by playit.gg; administration is performed through [Tailscale](../services/tailscale.md).
- Reported switch connection: port 4 of the [managed switch](../network/topology.md#tp-link-tl-sg108pe-managed-switch). The cable path and present VLAN/PVID remain unverified.

## Compatibility information still needed

CPU/temperature under representative player load, SSD health, current partition layout, backup/restore status, and present switch configuration remain `UNKNOWN`. The inventory procedure is in [Harden Minecraft Server](../plans/harden-minecraft-server.md).
