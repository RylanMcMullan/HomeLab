# Harden Minecraft Server

**Status:** First in the current work sequence. Inventory the running service, prove an independent backup and isolated restore, then improve performance and routine administration before moving to UPS installation. Network segmentation is separate. The [Minecraft Java server](../services/minecraft-java.md) is already public through playit.gg; this plan does not authorize a new public route.

**Related plans:** [Segment HomeLab Network](segment-homelab-network.md) may affect the Raspberry Pi's placement; [Deploy Management Services](deploy-management-services.md) may later link to or monitor a private web panel; [Establish NAS Storage](establish-nas-storage.md) provides a later backup target.

Verify the world save, service stop, and startup behavior for the [UPS outage drill](configure-ups-protection.md#configure-and-validate-orderly-shutdown) before enabling automatic Pi shutdown.

## Inventory before changes

Collect privately from the Raspberry Pi and service configuration; publish only sanitized findings. This precedes tuning, panel migration, or a game-VLAN decision.

1. Record Pi OS/kernel, update status, CPU/RAM/temperature at idle and under player load, SSD model/capacity/free space/health, filesystem, and power stability.
2. Record Java runtime, exact Minecraft version/distribution, mods/plugins and versions, world names/sizes, server configuration, launch flags, and actual player count/load pattern.
3. Record service user, file ownership/permissions, process supervisor and startup order, start/stop/restart method, console/log access, update method, scheduled tasks, and crash recovery.
4. Map the playit.gg client/outbound dependency, firewall/listening services, present Tailscale client/subnet path and grants, and who can administer the host. Keep endpoints, credentials, raw logs, and player data private.
5. Determine backup method, destination, retention, available SSD capacity, world consistency during backup, and a representative restore on non-production data.

The external USB SSD currently holds the Pi OS and server environment. Available space is a candidate for interim backups only after capacity, separation from live world files, retention, and restore are verified. A same-device copy may help recover from a bad update or accidental deletion but cannot survive SSD failure; an independent copy is required for durable recovery.

## First operator session: read-only baseline

Connect to the Pi through the established private admin path. Confirm the Pi and the checkout are distinct: the Windows repository is for code and documentation; run the checks below only on the Pi. Keep output private, especially effective unit configuration, logs, and anything that could expose an environment value or player data.

```bash
uname -r
findmnt --target /opt/minecraft
df -h -- /opt/minecraft
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS
java -version
systemctl show minecraft.service playit.service \
  -p LoadState -p ActiveState -p UnitFileState -p FragmentPath -p DropInPaths
systemctl show minecraft.service -p User -p Group -p WorkingDirectory -p MainPID
systemctl list-timers --all
sudo journalctl -u minecraft.service -u playit.service -n 50 --no-pager
sudo stat -c '%A %U:%G %n' /opt/minecraft /opt/minecraft/start.sh /opt/minecraft/paper.jar
```

If a unit is absent or stopped, inspect the actual supervisor or operator-run session rather than enabling a presumed unit. Review launch flags, the effective stop signal and timeout, the current game connector, the active world, settings and plugin data, and any other scheduler privately. Compare with the [setup record](../history/minecraft-java.md). Reconcile the findings before using names or paths in automation.

## First verified backup and restore

1. **Agree on a downtime window and verify storage.** Confirm space for a backup and separate restore copy, capture the effective server launcher and relevant non-secret config, and verify the independent destination is mounted and writable. Keep any live credentials out of the backup design or cover them separately with an approved recovery method.
2. **Make a cold backup.** Ask players to exit, use the verified clean save/stop procedure, and confirm the server process has exited after the final world save. Include every active world/dimension plus settings, access-list files, plugin state, and the exact versions or binaries needed for rollback. Preserve necessary ownership/modes. Write to a temporary archive outside the live tree, check its contents, compute a checksum, then publish the completed archive atomically. Restart through the existing supervisor and verify private access and public gameplay; do not change the tunnel.
3. **Prove recoverability before scheduling.** Copy the archive to verified storage on a separate device and compare checksums. Restore to an isolated clean directory under the proper service identity, never over production. Use a separate test listener bound privately or an isolated test machine with no Playit mapping. Check a known landmark and representative inventory/dimensions, note elapsed time and the date, and retain the last known-good archive if a step fails.

### Automation handoff

Use the existing supervisor and a separate, narrowly scoped backup job (a systemd timer is a candidate). Make overlapping runs impossible; validate the filesystem/mount and free space before writing; treat save/stop, archive, transfer, verification, and restart failures separately. Alert on a failed or stale run and never prune the last known-good copy after a failure or prune before validating the new independent copy. Establish restore cadence and retention after measuring real archive size and change rate. Adopt online backups only after the save/flush/resume behavior for the exact stack has been tested and the job can safely resume saving after a failure. Do not expose remote admin ports for a backup or add a second supervisor.

### Dashboard decision

Start with a private status link and monitoring if the need is simply reachability and last successful backup. A management panel is a separate decision: approve its host and permissions, back up and verify restore first, and test a migration with a rollback to the existing supervisor. Only one component should own the live Minecraft process. Keep the panel private and authenticated, and verify it is not reachable through the public game route.

## Easier administration

[Crafty Controller](https://docs.craftycontrol.com/) is a Minecraft-focused web-panel candidate with server import, console, file/server configuration, and role controls. Inventory the existing start method and make a restorable backup before choosing installation or migration; verify compatibility with the exact server distribution. Keep the panel on a private Lab/Tailscale path with its own authentication and narrowly scoped Pi access. Homepage can link to it and Uptime Kuma can monitor it, but neither replaces server management. Panel placement, authentication, and rollback remain `TODO`.

## Network and recovery gates

The Raspberry Pi is reported on switch port 4. A dedicated game VLAN is a candidate in [Segment HomeLab Network](segment-homelab-network.md), not a selected setting. Before moving the Pi, back up the switch configuration and verify its cable/port path. After any move, verify the outbound playit.gg tunnel, private Tailscale administration, and only necessary monitoring/backup paths from Lab. If the router VM supplies the game gateway, its outage may interrupt the public game service; test the actual failure behavior and rollback.

Document a non-secret operational runbook after inventory: start/stop, backup/restore, update, log location, health check, and maintenance responsibility. Establish baseline performance and a tested backup before changing JVM/server tuning. Exact Minecraft version, distribution, world/mod/plugin inventory, resource limits, backups, and patch status are `UNKNOWN` until inventoried. Never publish playit.gg credentials, tunnel IDs, endpoint, listening port, or raw player data without a separate disclosure decision.
