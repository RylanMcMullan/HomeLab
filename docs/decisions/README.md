# Architecture decisions

Use this directory for major, durable decisions that affect topology, hosting, exposure, storage, identity/access, backup strategy, or platform choices. Do not create a decision record merely for a transient task or documentation wording change.

## Records

- [0001 — Run Home Assistant OS in a dedicated Proxmox VM](0001-home-assistant-os-vm.md) — accepted and deployed; operational hardening remains planned.
- [0002 — Home Assistant access to upstream IoT devices](0002-home-assistant-upstream-network-access.md) — superseded. The smart-device move to the Archer was reported on 2026-09-30; no router-VM or VLAN architecture change has been verified.
- [0003 — Segmented services and remote access](0003-segmented-services-and-remote-access.md) — accepted target design; implementation has not begun.
- [0004 — Portfolio launch hosting](0004-portfolio-launch-hosting.md) — conditional tunnel-first launch with a Pages fallback; implementation has not begun.
- [0005 — Independent management recovery](0005-independent-management-recovery.md) — accepted target for monitoring and recovery outside the HP host; implementation is planned.
- [0006 — NAS-led UPS protection](0006-nas-led-ups-protection.md) — APC BVK950M2 selected for a NAS-led deployment pending acceptance tests.
- [0007 - Run Webster in a separate Acer VM](0007-separate-webster-acer-vm.md) - accepted and deployed; unattended ChatGPT reconnect remains open.

## Record format

Create files using `NNNN-short-title.md`, for example `0001-remote-access-approach.md`.

```md
# NNNN — Decision title

**Status:** Proposed | Accepted | Superseded | Deprecated
**Date:** YYYY-MM-DD

## Context

What problem or constraint prompted the decision?

## Decision

What was chosen? Identify any unknowns explicitly.

## Consequences

What trade-offs, operating requirements, and follow-up work result?

## Related documentation

- Relevant record: `TODO — add a valid relative link`
```
