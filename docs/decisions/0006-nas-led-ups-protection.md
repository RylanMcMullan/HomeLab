# 0006 — NAS-led UPS protection

**Status:** Accepted, pending implementation and acceptance tests  
**Date:** 2026-12-02

## Context

The rack needs enough battery time for an orderly shutdown within three minutes of losing utility power. The UPS must fit beside the UGREEN NASync DXP2800. The switch has no reported PoE load and the Acer is intended to run on AC after its battery is removed. Whole-feed W and VA, UPS transfer under concurrent load, and the actual shutdown time still need measurements. The [selection history](../history/ups-evaluation.md) retains the alternatives and estimated load.

## Decision

The operator chose the **APC Back-UPS BVK950M2** for the six-device rack feed. Use the DXP2800's native USB integration and built-in Network UPS Tools (NUT) server if the exact pair can support authenticated clients and a shutdown sequence that leaves the NAS running until its dependents stop. Configure the Proxmox host, Acer, and Raspberry Pi 5 to stop cleanly based on that status. Use the Home Assistant VM for telemetry and alerts. Keep the spare Raspberry Pi 4B in reserve as an alternative NUT controller if the native NAS path fails.

## Consequences

The APC provides six battery-backed outlets in the smaller enclosure. Accept the unit only after measuring actual load and shutdown reserve and testing both power-transfer directions. Protect the network devices NUT needs during an outage. For automatic restart, verify which devices can start from a real input AC cycle, which support wired Wake-on-LAN, and what happens if utility returns while the outlets stay live and the NAS and HP are already off.

The NAS provides the preferred power-management role when it is up. The HP-independent management and recovery path in [decision 0005](0005-independent-management-recovery.md) still applies. Home Assistant depends on the HP and comes online after the host starts.

## Later proposal — 2026-12-16

The operator proposed the spare Raspberry Pi 4B as the USB-connected NUT server and recovery coordinator. Unlike a controller that shuts itself down after the clients, this Pi would remain running after the Proxmox host, Acer, and NAS stop and after the Minecraft service on the Pi 5 stops. If utility returns before UPS output is lost, it could observe the return and send Wake-on-LAN to tested hosts. If UPS output is lost, it would boot when power returns and then send wake packets after verifying fresh utility and LAN status. Whether the selected UPS, Pi storage, and software can support this safely and reliably remains untested. The proposed sequence and gates are in [Configure UPS Protection](../plans/configure-ups-protection.md); this later proposal does not change the accepted 2026-12-02 choice until validated.

The operator further proposed leaving the Minecraft Pi 5 powered after stopping its Minecraft service and confirming a completed world save. Like the Pi 4B, it would then lose power only if UPS output stops. This would allow in-place recovery from a shorter outage, but it leaves the Pi 5 operating system and USB SSD exposed to abrupt power loss. Filesystem resilience, backup/restore, restart behavior, and actual service shutdown timing remain acceptance gates.

In a further discussion on 2026-12-16, the operator identified the Pi 5 external power-button connector as a candidate for remote restart after a clean OS shutdown. This could avoid intentional abrupt cutoff of the Pi 5 SSD while allowing recovery when UPS outlets remain powered. The Pi 4B would still need storage protection and a verified boot after its own abrupt power loss. The unattended summer 2027 recovery path remains conditional on tests, including independent network access and a local fallback.

## Related documentation

- [Configure UPS Protection](../plans/configure-ups-protection.md) for commissioning, acceptance, fallback, and rollback.
- [UPS sizing and selection](../history/ups-evaluation.md) for the model comparison and estimated rack draw.
- [Establish Remote Recovery](../plans/establish-remote-recovery.md) for independent monitoring and access.
