# 0007 - Run Webster in a separate Acer VM

**Status:** Accepted; guest deployed, with manual keyring recovery after reboot

**Date:** 2026-12-11

## Context

The Acer is the lab's headed server. The operator wants to keep its physical desktop for attended administration, see Webster's real desktop when needed, and let routine Webster work continue while the physical console is locked. The earlier physical Webster session shared the host's display and login lifecycle.

## Decision

Run a fresh Xubuntu Minimal guest on the Acer SSD under system-managed KVM/libvirt. The operator views it through the local VM console from the separate physical desktop. Keep guest administration separate from the non-admin Webster session. Do not bridge the guest, forward guest management ports, share host credentials or folders, or pass through the GPU. Guest NAT is not a substitute for limiting guest egress.

## Consequences

The guest survives closing the viewer and can work with the Acer awake and locked. Host suspend pauses it. After a physical reboot, the VM and guest desktop start automatically, but ChatGPT's encrypted keyring currently requires operator unlock. Preserve the old account as a fallback until recovery and cleanup are approved. The SSD carries the live VM disk; the secondary HDD and local GPU inference are separate decisions.

## Related documentation

- [Acer host](../hosts/acer-nitro-5.md#webster-desktop-vm)
- [VM rollout test record](../history/acer-x11-computer-use-evaluation.md#2026-12-11--webster-vm-rollout)
- [Migration and remaining work](../plans/convert-acer-to-ai-node.md#unattended-webster-vm-migration)
