# 2026-12-10 — Acer touchpad input failure

**Status:** `RECOVERED` (reported in current session; cause and reboot persistence `UNKNOWN`)  
**First observed:** 2026-12-10 (reported; exact onset `UNKNOWN`)  
**Last checked:** 2026-12-10  
**Affected system:** [Acer Nitro 5 AN515-54](../../hosts/acer-nitro-5.md)

## Symptom and impact

The built-in touchpad initially did not move the pointer or produce input events when touched. An external USB mouse worked. The operator later reported that physical touchpad function returned.

## Chronology and evidence

| Source | Observation | Detailed history |
| --- | --- | --- |
| Operator report | The touchpad failed before RustDesk was enabled; Fn+F7 and changing the Xfce disable-while-typing setting did not restore it. | [Dated observations](../acer-linux-installation.md#2026-12-10--touchpad-detection-and-input-failure) |
| Earlier boot output | The touchpad was absent from input-device listings; the kernel could not read its HID descriptor (`-121`). | [Dated observations](../acer-linux-installation.md#2026-12-10--touchpad-detection-and-input-failure) |
| Later boot output | Linux and Xfce detected an enabled ELAN touchpad, but the physical-input test produced no events. | [Dated observations](../acer-linux-installation.md#2026-12-10--touchpad-detection-and-input-failure) |
| Later operator report | After stopping RustDesk and pressing Fn+F7, the touchpad worked and continued working after RustDesk restarted. | [Recovery report](../acer-linux-installation.md#2026-12-10--touchpad-function-restored) |

## Diagnosis and remaining work

The touchpad works again in the reported session, including with RustDesk running. The root cause is `UNKNOWN`: the sequence does not isolate Fn+F7 from stopping and restarting RustDesk, and the earlier boot-time detection failure is unexplained. Persistence after a cold reboot remains unverified. If the problem recurs, compare detection and physical input across boots before choosing a repair path. Track that check in [Convert Acer to AI Node](../../plans/convert-acer-to-ai-node.md).
