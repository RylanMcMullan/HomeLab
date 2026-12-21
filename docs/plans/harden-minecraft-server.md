# Harden Minecraft Server

**Status:** First in the current work sequence. Inventory the running service, establish NAS backups and prove an isolated restore, then improve browser administration, maintenance automation, and performance. The initial backup and graceful shutdown tests precede UPS installation. Network segmentation is separate. The [Minecraft Java server](../services/minecraft-java.md) is already public through playit.gg; this plan does not authorize a new public route.

**Related plans:** [Segment HomeLab Network](segment-homelab-network.md) may affect the Raspberry Pi's placement; [Deploy Management Services](deploy-management-services.md) may later link to or monitor the private web panel; [Establish NAS Storage](establish-nas-storage.md) supplies the backup target on the [UGREEN NASync DXP2800](../hosts/ugreen-nasync-dxp2800.md).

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

1. **Agree on a downtime window and verify storage.** Bring forward the Minecraft backup portion of the NAS storage plan. Verify HDD health, usable capacity, the intended volume and a private scoped backup share (`backups/minecraft/` or a separate `minecraft-backups` share, subject to the NAS access model). Give the backup job its own access instead of NAS administrator or general share permissions. Confirm capacity for backup and separate restore copies, test the mount and write access, and capture the effective launcher and configuration. Keep any live credentials out of general archives or protect them through an approved recovery method. Keep the live world on the Pi SSD.
2. **Make a cold backup.** Ask players to exit, use the verified clean save/stop procedure, and confirm the server process has exited after the final world save. Include every active world/dimension plus settings, access-list files, plugin state, and the exact versions or binaries needed for rollback. Preserve necessary ownership/modes. Write to a temporary archive outside the live tree, check its contents, compute a checksum, then publish the completed archive atomically. Restart through the existing supervisor and verify private access and public gameplay; do not change the tunnel.
3. **Prove recoverability before scheduling.** Copy the archive to verified storage on a separate device and compare checksums. Restore to an isolated clean directory under the proper service identity, never over production. Use a separate test listener bound privately or an isolated test machine with no Playit mapping. Check a known landmark and representative inventory/dimensions, note elapsed time and the date, and retain the last known-good archive if a step fails.

### Automation handoff

Use the verified supervisor and a narrowly scoped backup job (the panel scheduler or a systemd timer is a candidate). Make overlapping runs impossible; validate the filesystem/mount and free space before writing (including preventing a fallback write to the Pi if the NAS mount is absent); treat save/stop, archive, transfer, verification, and restart failures separately. Alert on a failed or stale run and never prune the last known-good copy after a failure or prune before validating the new independent copy. As a starting proposal, retain seven daily, four weekly and three monthly copies plus the last known-good pre-update backup on the NAS. Validate archive sizes, free space and restore cadence before adopting retention. Keep a further independent copy of important worlds outside the NAS as described in the storage plan. Adopt online backups only after the save/flush/resume behavior for the exact stack has been tested and the job can safely resume saving after a failure. Keep remote admin ports private and use a single Minecraft process supervisor.

## Browser administration and panel selection

**Requirements agreed on 2026-12-20:** Optimize for 1–5 simultaneous players and the highest sustainable view distance. Provide browser controls for routine Minecraft and Playit administration, including player access lists. Use Tailscale for administrative access, keep live worlds on the Pi SSD, and use the NAS for backups, archives and large optional data. Reuse existing HomeLab infrastructure and management tools. Detect updates automatically and notify the operator through the dashboard and Home Assistant for approval of each update. Postpone approved disruptive maintenance whenever players are online, with no automatic forced deadline. A paid panel is acceptable if its benefits justify its cost; custom development is also acceptable.

### Candidate comparison

Review dated 2026-12-20; these are documented product capabilities, pending tests on the actual Raspberry Pi 5 and Paper runtime.

| Candidate | Fit and trade-offs |
| --- | --- |
| **Crafty Controller (preferred first trial)** | Free, Minecraft-focused, with documented Pi OS support, imports, browser console, player permissions, file editor, metrics, configurable backups, cron and chained tasks, and an API. Verify named whitelist/ban controls and whether scheduling can defer until empty. Executable updates use a configured download URL, so an approved-build resolver may be needed. [Compatibility](https://docs.craftycontrol.com/pages/getting-started/compatibility/), [configuration](https://docs.craftycontrol.com/pages/user-guide/server-config/minecraft/), [scheduler](https://docs.craftycontrol.com/pages/user-guide/task-scheduler/), [roles](https://docs.craftycontrol.com/pages/user-guide/user-role-config/), [API](https://docs.craftycontrol.com/pages/developer-guide/api-reference/v2/). |
| **CubeCoders AMP (paid alternative)** | Native Linux ARM64 support, graphical Minecraft configuration, plugin management, backup and event-driven scheduling, including player events. Its licensing is one-time; evaluate the appropriate tier and current price against the remaining development effort. Verify Paper update detection, approve-and-defer behavior and full player-list workflows in the actual edition before purchasing. A reported Minecraft player-detection scheduler failure makes occupied-server testing essential. [Features](https://cubecoders.com/AMP), [ARM64 support](https://discourse.cubecoders.com/t/aarch64-arm64-compatibility/1870), [license terms](https://cubecoders.com/AMPTermsOfSale), [scheduler report](https://discourse.cubecoders.com/t/minecraft-schedule-task-player-detection-failure/43183). |
| **Pterodactyl / Pelican** | Free multi-game panels with containerized game servers, console, schedules and backups. Their panel and game-node architecture adds operational components; player management and maintenance conditions need evaluation. Better candidates if multiple games or hosts become a requirement. [Pterodactyl architecture](https://docs.pterodactyl.io/v2/project/how-it-works), [Pelican](https://pelican.dev/). |
| **Custom extension or dashboard** | Use the selected panel's supported API for game actions and a narrowly scoped local service interface for Playit and maintenance. If migration or panel API limitations outweigh the benefits, retain the verified existing supervisor and build a Minecraft-specific browser UI over it. This gives full control over the user experience, with responsibility for authentication, validation, queue persistence, testing and updates. |

Crafty plus a small extension is the initial cost-conscious approach. The platform decision remains `TODO` until the copy of the existing server passes the acceptance tests below. Avoid duplicating working panel functionality in custom code.

### HomeLab integration and placement

| Component | Proposed responsibility |
| --- | --- |
| [Raspberry Pi 5](../hosts/raspberry-pi-5.md) | Paper, Playit agent, sole local game supervisor and local command execution. Keep active world data, Java and essential configuration on the SSD. Measure the panel and maintenance service if installed here. |
| [UGREEN NASync DXP2800](../hosts/ugreen-nasync-dxp2800.md) | Versioned world/configuration backups, server and plugin artifact archives, and larger optional data such as restored test copies or generated map assets. Verify capacity, health, permissions and supported storage protocols before choosing the access method. Use a streaming or NAS-targeted backup path if local staging capacity is insufficient. |
| [Tailscale](../services/tailscale.md) | Private authenticated administration via the approved access path. Verify actual subnet routes, authorized devices, HTTPS and local recovery. The HP-hosted subnet router is a remote-access dependency; any change to direct Pi access belongs in [Establish Remote Recovery](establish-remote-recovery.md). |
| [Home Assistant](../services/home-assistant.md) | Send notifications for update availability, failed or stale backups, maintenance outcomes, and service outages. Integrate through a supported authenticated notification path, with approval links leading back to the private dashboard. Respect the network segmentation plan. |
| [Homepage and Uptime Kuma](deploy-management-services.md) | When deployed, add a Minecraft dashboard link and scoped read-only health/backup status. Monitor the game route, Pi and dashboard separately. An independently hosted observer should remain useful during an HP or Minecraft outage. |
| [UPS](configure-ups-protection.md) | Prioritize power-loss service stop and recovery through the same supervisor interface. Include NAS readiness and verified utility state in recovery checks. |

Prefer a local game-control endpoint on the Pi. If measurements show the panel or custom dashboard has material overhead, evaluate moving the browser frontend, maintenance status history or other non-latency-sensitive components to the NAS application volume (or HP guest) using supported APIs. A remote frontend outage should leave the game and local CLI operational. Gameplay should remain independent of NAS or HP service availability where the game route permits.

### Required controls

| Browser area | Acceptance criteria |
| --- | --- |
| Overview | Show game and Playit health separately, online players, running version/build, resource use, uptime, disk space, last successful NAS backup and pending maintenance. Show unavailable or stale information explicitly. |
| Server | Start, graceful stop, restart, send an announcement, save, view/search logs and use the full Minecraft console. The CLI uses the same supported panel API or supervisor through a command wrapper. Both entry points reflect the same process state and never start a second instance. |
| Players | Search online and known offline players, enable/disable whitelist, add/remove a username, list bans, ban/unban with reason, kick, and grant/revoke operator status. Verify changes against real Paper access lists and actual test joins, including persistence across restart. Use Minecraft identities as the default ban mechanism; verify whether player IPs are trustworthy through the game tunnel before relying on IP bans. |
| Configuration | Graphical controls for view distance, simulation distance, difficulty, game mode, max players and other common settings; advanced file editing for Paper configuration and plugins. Show when a restart is required, validate settings and confirm persistence. |
| Maintenance | Show installed and available versions/builds for Paper, Java, Playit and plugins, with release details and approval per update. View and edit schedules, pause/resume, run now with the same safety gates, cancel pending work, show deferral reason and next retry, and inspect job results. |
| Backups | Create, list, verify and download backups, manage schedules/retention, and display the last confirmed NAS copy. Restore requires an explicit selection and confirmation of the destination and save point. |
| Playit | Display local agent status, connection health and logs; start/stop/restart the agent and show available package updates. Link to the authenticated Playit web account for tunnel and endpoint management. |

Use native features where they pass these tests. For any missing controls, develop a thin private web page or supported panel integration using fixed actions and validated inputs. The Playit agent can remain under its verified systemd unit, managed via a narrowly scoped helper. [Cockpit](https://docs.cockpit-project.org/cockpit-guide/368/guide/feature-systemd.html) is an existing browser-based service-control fallback. The [documented Playit API](https://docs.playit.gg/) currently covers Premium firewall and tunnel-firewall assignments; full account-level tunnel CRUD is not established. Use the official account UI for those operations and test external joins separately from local service status. Do not grant the web process arbitrary root shell or unrestricted sudo, and keep console and file-management permissions limited to trusted administrators.

### Trial and cutover

1. After the verified backup and isolated restore, install the candidate on an approved host/private path and import a **copy** at the same Paper and Java versions using the [Crafty import guide](https://docs.craftycontrol.com/pages/user-guide/server-creation/minecraft/) or [AMP import guide](https://discourse.cubecoders.com/t/how-to-import-an-existing-minecraft-server-into-amp/1822). Prefer the Pi if CPU, memory, storage and OS compatibility permit. A separate trial host or test listener with no public game tunnel can establish functionality before cutover. Measure panel overhead with realistic player load.
2. Test every control above on the isolated instance, including a local CLI start/stop workflow. Decide whether to use the panel as sole game-process owner or retain the existing supervisor with a custom UI. Verify graceful stop, timeout, intentional-stop behavior, crash recovery, boot behavior, audit logs, authenticated private HTTPS/Tailscale access and MFA where supported. No public dashboard, admin console, RCON or NAS access via the game tunnel. Confirm that only approved admin clients can reach the panel.
3. Schedule an empty-server cutover, save/stop, verify another NAS backup, preserve the prior launcher/unit and migrate the final world and configuration. Disable or retire competing game auto-start controls only after deciding the owner, then verify one running process, the original game listener target, world/dimensions/inventory, access lists, private administration and external playit.gg joins. On failure, stop the new instance completely and restore the intact original deployment and supervisor, using the pre-cutover backup if necessary. Reconcile the [UPS service stop and recovery procedure](configure-ups-protection.md#minecraft-soft-shutdown) with the selected owner, including panel/API failure and deliberate-stop state.

## Player-aware maintenance

Use one persistent maintenance queue and one execution lock for updates, disruptive backups, restarts and other conflicting jobs. The operator sets schedules in the browser. Proposed initial settings are a daily update check, nightly backup window, weekly maintenance window and a 15-minute retry after a busy server. Use the local timezone and display the next run. Exact times, idle grace period, retention and Home Assistant notification configuration are `TODO`.

1. Discover updates without restarting. Show exact component, installed and available version/build, changelog and scope. For Paper, use the official [downloads service](https://docs.papermc.io/misc/downloads-service/) and select stable builds. Paper [recommends attended updates](https://docs.papermc.io/paper/updating/) because plugin incompatibilities may occur. Require explicit operator approval of the exact target build/version for Paper, Minecraft version upgrades, Java, plugins, Playit and panel updates. Recheck compatibility and integrity, including published checksums where available, and obtain new approval if the target changes.
2. At the next eligible maintenance window, use a fresh authoritative game-player count. If any player is connected or the count is stale, unavailable or ambiguous, keep the approved job pending, show the reason and retry. If the game is intentionally stopped, respect that state. After the last player leaves, wait for a short configurable idle grace, announce impending maintenance, recheck and use a tested admission gate for disruptive work so a late join cannot race the shutdown. Reopen admissions on cancellation or recovery. A pending job remains visible until completed or canceled; never force a restart due to age. UPS shutdown takes precedence over ordinary busy-player deferral.
3. Save and stop cleanly where required, verify a fresh NAS backup before applying a disruptive update, stage the approved artifact, apply it once, and restore expected service state. Check startup logs, game readiness, plugins, world and private/public reachability. If the new release fails, restore the matching pre-update world/configuration and binaries as needed, with operator review for potentially destructive restore. Never start an older Minecraft version on a world already migrated to a newer format. Persist success/failure, alert with actionable error details, and keep the last good backup. A NAS outage blocks updates requiring that backup; normal gameplay may continue.

Prefer built-in panel scheduling when it supports these guarantees. Otherwise, implement the scheduling/approval state in a small service using the panel API (or the verified existing supervisor) and expose it in the browser. Use the same job path for manual and scheduled actions. Test occupied and empty cases, stale/offline player data, last-minute joins, duplicate triggers, manual stop, scheduler reboot, NAS loss, failed download, failed startup, rollback and alerts on the isolated server before enabling automation on production. On a sustained UPS battery event, suspend ordinary maintenance and let the tested outage procedure save and stop Minecraft and its tunnel.

## Performance and chunk distances

The [Raspberry Pi 5 hardware record](../hosts/raspberry-pi-5.md) and the [runtime baseline](../services/minecraft-java.md) constrain tuning. Measure the actual Java heap and host memory, CPU, temperatures/throttling, disk usage and latency; current values are `UNKNOWN`. Measure Paper TPS, average and tail MSPT, GC pauses and chunk generation under up to five simultaneous players via [spark](https://docs.papermc.io/paper/profiling/). Test both existing terrain and simultaneous exploration of new terrain.

- Establish the existing settings as the baseline. The [Paper server properties reference](https://docs.papermc.io/paper/reference/server-properties/) documents `view-distance` (chunk data sent to players) and `simulation-distance` (active ticking radius), each with a supported range of 3–32 chunks. Check per-world overrides in [spigot.yml](https://docs.papermc.io/paper/reference/spigot-configuration/) and the client's render-distance setting.
- Increase view distance one step at a time, for example 12, 16, 20, 24 and beyond if benchmarks justify it, starting from the actual baseline. Keep simulation distance lower where gameplay allows; 6–8 is a candidate test range, not a configured value. Agree on the change to farms, mobs and redstone behavior. Change one variable per trial and retain the previous working settings. A viewing radius of 20 chunks is about 320 blocks; moving from 10 to 20 can approximately quadruple the per-player square chunk area before overlap. Higher distances increase memory, generation and network load.
- Aim for sustained 20 TPS, with 50 ms as the per-tick budget, no sustained tick backlog, no swap pressure or thermal throttling, adequate SSD headroom, and responsive movement during exploration. Track high-percentile tick time and player experience. Choose the highest repeatably stable setting for 1–5 players, including an optional lower-distance profile for busy sessions if needed.
- Evaluate [Chunky pregeneration](https://github.com/pop4959/Chunky/wiki/Pregeneration) for already planned exploration regions. Estimate disk growth and backup cost first, select a small initial region, and run the intensive generation in an empty-server window. Expand only after measurements; pause during player activity. Pregeneration reduces new-terrain generation work but still requires resources to load and transmit chunks. Recheck with and without the panel running.

## Network and recovery gates

The Raspberry Pi is reported on switch port 4. A dedicated game VLAN is a candidate in [Segment HomeLab Network](segment-homelab-network.md), not a selected setting. Before moving the Pi, back up the switch configuration and verify its cable/port path. After any move, verify the outbound playit.gg tunnel, private Tailscale administration, and only necessary monitoring/backup paths from Lab. If the router VM supplies the game gateway, its outage may interrupt the public game service; test the actual failure behavior and rollback.

Document a non-secret operational runbook after inventory: start/stop, backup/restore, update, log location, health check, and maintenance responsibility. Establish baseline performance and a tested backup before changing JVM/server tuning. Exact Minecraft version, distribution, world/mod/plugin inventory, resource limits, backups, and patch status are `UNKNOWN` until inventoried. Never publish playit.gg credentials, tunnel IDs, endpoint, listening port, or raw player data without a separate disclosure decision.
