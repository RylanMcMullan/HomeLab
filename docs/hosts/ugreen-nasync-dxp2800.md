# UGREEN NASync DXP2800 (L1 refurbished)

**Status:** Installed in the HomeLab, reported 2026-11-23. The NAS and both drives are reported physically installed; UGOS Pro setup, drive health, pool/volume creation, shared folders, applications, and backup/restore have not been verified. See [Establish NAS Storage](../plans/establish-nas-storage.md) for the proposed configuration.

| Component | Current reported hardware |
| --- | --- |
| Enclosure | UGREEN NASync DXP2800, L1 refurbished |
| HDD | Seagate IronWolf `ST4000VN006`, 4 TB, 5400 RPM, 256 MB cache, SATA 6 Gb/s, 3.5-inch; installed |
| SSD | Patriot P300 `P300P512GM28`, 512 GB, M.2 2280 PCIe Gen3 x4 NVMe 1.3; installed |
| CPU, memory, network port | Manufacturer specifications and purchase assessment are in the [NAS plan](../plans/establish-nas-storage.md); installed memory and negotiated network speed are `UNKNOWN` |

The NAS is thought to be connected to port 5 of the [TP-Link switch](../network/topology.md#tp-link-tl-sg108pe-managed-switch), but that assignment is unconfirmed and may change. Its current IP, hostname, firmware version, volume layout, filesystem, application location, and data protection state are `UNKNOWN`. No service is documented as deployed on this NAS yet.

Wake-on-LAN and power-on when AC is supplied were reported enabled on 2026-12-16. Wake behavior and startup after an actual AC interruption remain unverified. See [Configure UPS Protection](../plans/configure-ups-protection.md#configure-and-validate-utility-return-startup).
