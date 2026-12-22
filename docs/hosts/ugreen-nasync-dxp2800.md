# UGREEN NASync DXP2800 (L1 refurbished)

**Status:** Installed in the HomeLab, reported 2026-11-23. Operator-provided UGOS Pro Storage screenshots on 2026-12-20 verified both drives and separate Basic pools with ext4 volumes in Normal status. The dedicated `minecraft-backups` shared folder on Volume 2 was visible in the Files app, categorized with the Backup and Automation tags. Creation and permission screens showed administrator and dedicated backup-user read/write access. SMB upload and read-back of the archive in the nested `Backup/minecraft-backups` target were command-verified on 2026-12-21 and its SHA-256 matched the source. The final archive and checksum sidecar were published on 2026-12-22, and an isolated Minecraft restore was reported successful. See [Establish NAS Storage](../plans/establish-nas-storage.md) for the remaining setup.

The operator subsequently reported configuring the nested `Backup/minecraft-backups` folder with read-only parent access for the backup-users group and explicit read/write on the Minecraft subfolder for its dedicated standard user, a member of that group. A laptop access test was reported passing, including denied access to unrelated folders and no writes to the parent. The laptop test protocol was unspecified. The operator reported that the Pi SMB test worked after receiving connection and nested directory probe instructions. The operator also reported using Export, Import and blue Automation tags for storage organization.

| Component | Current reported hardware |
| --- | --- |
| Enclosure | UGREEN NASync DXP2800, L1 refurbished |
| HDD | Seagate IronWolf `ST4000VN006`, 4 TB, 5400 RPM, 256 MB cache, SATA 6 Gb/s, 3.5-inch; installed |
| SSD | Patriot P300 `P300P512GM28`, 512 GB, M.2 2280 PCIe Gen3 x4 NVMe 1.3; installed |
| CPU | Intel N100, 4 cores/4 threads, verified in the UGOS Pro General screen on 2026-12-20; CPU temperature was 45°C at the check |
| Memory | Samsung 8 GB, displayed 4800 MHz, verified on 2026-12-20 |
| Network | LAN1 displayed 1 Gbps, full duplex, MTU 1500 on 2026-12-20. Manufacturer port specifications are in the [NAS plan](../plans/establish-nas-storage.md) |
| Firmware | UGOS Pro `1.22.1.0022`, verified on 2026-12-20 |

## Storage layout (2026-12-20)

The Storage app showed the following values. Capacities use the interface's displayed units.

| Drive | Drive status and displayed capacity | Pool | Volume |
| --- | --- | --- | --- |
| M.2 SSD 1 | Normal, 476.9 GB, 36°C | Storage Pool 1, Basic, Normal, 461.5 GB | Volume 1, ext4, Normal, 453.2 GB |
| Hard Drive 1 | Normal, 3.6 TB, 31°C | Storage Pool 2, Basic, Normal, 3.6 TB | Volume 2, ext4, Normal, 3.5 TB |

Both pools have one drive each and no confirmed redundancy. The 2026-12-22 SMB listing for the HDD-backed Minecraft target showed approximately 3.56 TiB available. Exact drive model labels, health-test/SMART details and SSD free capacity remain `UNKNOWN`. [Storage history](../history/nas-installation.md#2026-12-20--storage-layout-verified), [SMB transfer history](../history/nas-installation.md#2026-12-21--minecraft-smb-archive-transfer).

The NAS is thought to be connected to port 5 of the [TP-Link switch](../network/topology.md#tp-link-tl-sg108pe-managed-switch), but that assignment is unconfirmed and may change. Its device name and private LAN address were observed in the Control Panel on 2026-12-20 and are kept outside the public documentation. Name resolution was reported failing; the operator selected direct private IP access for the interim. Pi SMB read/write was verified via operator-provided command output on 2026-12-21. Application placement and recurring backup protection remain unverified; the [Minecraft recovery trial](../history/minecraft-java.md#2026-12-22--isolated-restore-reported-successful) was reported successful.

Wake-on-LAN and power-on when AC is supplied were reported enabled on 2026-12-16. Wake behavior and startup after an actual AC interruption remain unverified. See [Configure UPS Protection](../plans/configure-ups-protection.md#configure-and-validate-utility-return-startup).
