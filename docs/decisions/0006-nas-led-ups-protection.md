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

## Related documentation

- [Configure UPS Protection](../plans/configure-ups-protection.md) for commissioning, acceptance, fallback, and rollback.
- [UPS sizing and selection](../history/ups-evaluation.md) for the model comparison and estimated rack draw.
- [Establish Remote Recovery](../plans/establish-remote-recovery.md) for independent monitoring and access.
