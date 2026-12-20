# Evaluate X11 Computer Use on the Acer

**Date:** 2026-12-10
**Result:** Partial success in an isolated Xfce fixture. No adapter installed in the normal desktop session.
**Related plan:** [Convert Acer to AI Node](../plans/convert-acer-to-ai-node.md)

## What was tested

The Acer runs Xubuntu on an Ubuntu 26.04.1 LTS base. Direct Dot attachment supported local shell and repository access independently of RustDesk. That attachment does not confer native Linux Computer Use. The [official Linux preview](https://learn.chatgpt.com/docs/linux/linux-app#compatibility-and-limitations) does not provide that feature.

The [standalone X11 adapter](https://github.com/AlekseiSeleznev/codex-computer-use-x11) release `v0.1.3` was tested on the Acer without replacing ChatGPT. Source tag commit: `2c50ed6cd2c41e5f38627ef1208f2a65691d66dc`. The downloaded x64 release matched the SHA-256 pinned in the [separate X11 integration documentation](https://github.com/EricKrouss/chatgpt-desktop-linux/blob/main/linux-features/x11-ewmh-computer-use/README.md). A matching checksum is an integrity check, not a security audit.

The process ran under Bubblewrap with no real home directory, host desktop socket, network, or input devices. Ubuntu packages were extracted temporarily rather than installed. The fixture used Xvfb, the Xfce window manager, a private D-Bus session, and Mousepad opening a synthetic text file.

## Verified results

| Check | Result |
| --- | --- |
| MCP startup | Initialized and listed 14 tools. Not registered in the live Codex profile. |
| X11 discovery | Listed the Mousepad test window, class, and bounds. |
| Focus | The X11 root property showed the requested window ID followed by `0x0`, but the adapter returned `FocusNotVerified`. |
| Screenshot | Window capture returned `ScreenshotProviderFailed` inside the fixture. |
| Keyboard and text | The adapter reported `input_sent: false` after focus verification failed. The test file was unchanged. |
| Input backend diagnostic | The adapter reported no available development input backend. The fixture intentionally did not expose host input devices. |

These results are specific to the isolated fixture; the release's documented baseline is Mint Cinnamon on X11, not Xubuntu Xfce. The screenshot failure does not prove the real Xfce session would behave the same way.

## Decision and follow-up

Do not install this release into the signed-in desktop account on the basis of this test. Leave the focus verification guard intact and do not grant global input-device permissions to work around the failure. A follow-up should first reproduce exact focus verification and screenshots in a credential-free Xfce session, then demonstrate click and text against a disposable window, and finally confirm that an approved local Codex task can discover and call the adapter. Direct Dot shell and repository access remain available. RustDesk remains the verified temporary GUI path from Windows.

No packages, privileges, persistent services, application profiles, or RustDesk settings were changed.

## Follow-up: Xfce compatibility proof

A second isolated test traced the failures to two separate compatibility issues. The adapter tried to parse the entire `_NET_ACTIVE_WINDOW` value as one ID, while the Xfce fixture returned the active ID with a trailing zero entry. Its standalone screenshot code also requested a GNOME Shell service that the fixture did not provide.

Two temporary compatibility helpers were tested inside the same isolated display. The focus helper normalized only the observed trailing-zero form; the adapter still required a fresh match to the exact target window before sending input. The screenshot helper used Xfce Screenshooter, with PNG cropping for the window-capture command. It was limited to the disposable display and test output paths.

- The window-level command verified focus, captured a 640 × 480 window crop, and sent a click and keystrokes to Mousepad. The test file contained the expected replacement text after saving.
- A separate test through the adapter’s MCP interface discovered the target window, verified exact focus, captured and decoded a nonblank 1024 × 768 PNG, clicked, typed, and verified the saved file. **MCP app-state snapshots capture the whole display**, even when a window is selected. This is acceptable only for the disposable fixture and is a reason not to point the prototype at a signed-in desktop.
- The general readiness diagnostic still flags the missing development input backend. Successful X11 keyboard and pointer events were verified separately through the adapter's X11 path. No host-wide input permission was granted.

**Status:** GUI control is proven in the disposable Xfce display, not in the everyday desktop or a signed-in Codex task. The compatibility helpers were not installed or registered persistently. The next step is a dedicated desktop session with no personal browser sessions or lab credentials, then verification from Codex with permissions scoped to that session. Do not enable whole-display capture on the operator's normal session by default.

## Physical desktop validation

A separate non-admin Xubuntu account was connected through the official ChatGPT app. The original HomeLab checkout remained in the operator's account. The two connections were verified to run under different Linux users.

The checksum-verified standalone adapter and its extracted dependencies were placed under the dedicated account only. Its launcher checks that the connected account owns the active, unlocked local X11 session and that its display matches. Input requires an explicit window ID and exact focus verification. The screenshot route captures only the active target window; the whole-display MCP snapshot route is not enabled by the launcher.

The operator-facing demo opened Example Domain in Firefox. The launcher verified the Firefox window and produced a readable PNG. A separate disposable Mousepad test through the same launcher verified a click, typed text, and saved contents. The tests did not depend on RustDesk or sudo. Direct desktop use is available only while the dedicated session is active and unlocked and its ChatGPT app is connected. Recovery after lock, logout, or reboot and registration in the Codex UI were not tested. No autologin or login-screen control was configured.

## Attended controls and window snips

The operator has a separate user-local launcher. Run `webcontrol enable` from the active local desktop to allow attended input for the current login, and `webcontrol disable` to turn it off. There is no fixed timer, automatic startup, or change to sudo, login, or RustDesk. The launcher checks both logind and the Xfce screen saver. This is an operator handoff mechanism, not a privilege boundary between processes running under the same Linux account.

Both launchers accept a window ID and window-relative `x y width height` for a rectangular snip. The capture reads the selected window's compositor surface, not the visible desktop. The rectangle must fit inside the window. Region captures do not retain a full-window or desktop image. Testing verified that an overlapping window does not appear in a snip and that a locked Webster desktop refuses capture. A nonblank 460 × 200 Mousepad snip passed on the unlocked Webster desktop. The operator launcher rejected capture while disabled. With the operator’s explicit enablement, the live test opened and focused a new Firefox window and produced a verified 1000 × 430 region PNG of a local test page. It used neither sudo nor RustDesk. A window without an existing composited surface was temporarily redirected on that window alone, then restored; no display-wide capture was used.

One simulated keypress reset X11's display idle timer. The requested physical-screen sleep policy was not applied; a separate virtual display remains the next option for independent GUI activity.

## 2026-12-11 — Webster VM rollout

### Implementation

- The preflight verified VT-x, KVM, an Ubuntu 26.04.1 LTS base on the Acer, and approximately 88 GiB available on the SSD before staging the installer. The secondary HDD's NTFS partition was unmounted and left untouched. A low-load snapshot showed 7.6 GiB usable host RAM and some occupied swap; it did not measure active swapping or establish sustained performance.
- The operator installed Ubuntu's QEMU/libvirt and Virtual Machine Manager packages (`qemu-system-x86`, `libvirt-daemon-system`, `virt-manager`). The Xubuntu Minimal 26.04.1 installer matched the published SHA-256. The initial guest had no network adapter; the installer targeted only the new VirtIO virtual disk. After installation, the operator confirmed libvirt NAT and attached a VirtIO adapter for guest connectivity. The console used SPICE without a network listener, clipboard sharing, or file transfer.
- The operator created separate guest admin and non-admin accounts and signed into the guest ChatGPT app separately. A checksum-matched migration archive supplied the wallpaper, launchers, theme and user-local control files; browser profiles, tokens, keyrings, passwords and device registration were not transferred. The guest screenshot path was adapted for Xfce while keeping capture limited to the selected window and preserving the existing session and focus checks. The guest uses its own clean HomeLab reference clone.
- The operator enabled the guest's libvirt autostart. Guest LightDM auto-login is limited to the non-admin desktop, and an Xfce autostart entry starts ChatGPT in that session. The physical desktop's login and attended-control policy were not changed.

### Verification and limits

| Check | Observed result |
| --- | --- |
| Physical Acer reboot | Host journal showed QEMU started at boot before the VM viewer opened, and the guest obtained a DHCP lease. The guest showed a new boot time and an active non-admin X11 session. |
| ChatGPT reconnect | The guest desktop appeared automatically, but the device connection remained offline at the encrypted login keyring prompt. The connection returned after the operator unlocked the guest keyring. A region screenshot and typed input against a disposable window passed after reconnect. |
| Physical desktop locked | At the operator's request, Firefox opened a built-in test page in the guest and a browser-window capture succeeded while the Acer was awake and locked. In a follow-up, a disposable guest terminal received a typed test line and was captured while the operator reported the host screensaver was active. Host suspend interrupted the guest connection. Display blanking without suspend and long idle periods were not separately tested. |
| Local notifications | Xfce ChatGPT pop-ups were muted in the operator and guest sessions, and the app's local notification sound was set to None on both. The operator still reported hearing a chime; its source remains unverified, and audio troubleshooting was deferred. |

The existing physical Webster account is still available for recovery. Inventory found an installed but inactive `x11vnc` package and no installed TigerVNC package on the Acer; nothing was removed. See [the rollout plan](../plans/convert-acer-to-ai-node.md#unattended-webster-vm-migration) for gates before account retirement, VNC cleanup, and hardware-bound startup.

## 2026-12-20 — RustDesk reboot recovery

The operator reported remotely rebooting the Acer, then reconnecting to its physical desktop after RustDesk started automatically. This was a RustDesk host-access test, not a Webster VM test. The VM startup issue and unattended guest reconnect remained open. AC-loss recovery, direct-versus-relay transport and independent off-site access were not established by this test.
