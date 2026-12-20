# RustDesk Remote Desktop

**Status:** Remote screen control of the [Acer Nitro 5 AN515-54](../hosts/acer-nitro-5.md) was operator-reported working on 2026-12-10. The Acer runs RustDesk 1.5.5, installed from a local Debian package. Package setup enabled `rustdesk.service`; Automatic startup and reconnection after a remote Acer reboot passed on 2026-12-20, as reported by the operator. [Reboot record](../history/acer-x11-computer-use-evaluation.md#2026-12-20--rustdesk-reboot-recovery)

## Reported access method

1. On the personal Windows laptop, connected to the HomeLab LAN, open the RustDesk client.
2. Enter the Acer's RustDesk ID and authenticate using the configured method. Keep the ID and any credentials out of this public repository.
3. The operator reported successful interactive screen control of the Acer's Xubuntu desktop. This is the current reported GUI access method; the earlier TigerVNC/`x11vnc` test was temporary and ended with Ctrl+C.

The working session used a RustDesk ID rather than a manually entered LAN address. The transport used for that session (direct peer connection or relay), identity/relay server configuration, authentication and permission settings, client version, and behavior from outside the HomeLab LAN remain `UNKNOWN`. Presence of both computers on the HomeLab LAN does not by itself prove that RustDesk used a direct LAN path. No router port forwarding is documented.

## Recovery and verification still needed

- Verify `rustdesk.service` state and reconnect after graphical logout, screen lock, and display-off. Repeat the reported reboot check after legacy VNC cleanup.
- Verify the intended private access route from an external tailnet client through the approved Lab subnet path before removing the Acer's temporary direct tailnet enrollment. Keep a working local display, keyboard, and touchpad recovery path.
- Verify local SSH access separately; the earlier confirmed SSH session used the Acer's direct Tailscale address.

The installation output and successful-session report are in [Acer Linux installation history](../history/acer-linux-installation.md#2026-12-10--rustdesk-remote-screen-test). Remaining acceptance checks are in [Convert Acer to AI Node](../plans/convert-acer-to-ai-node.md#physical-desktop-remote-control).
