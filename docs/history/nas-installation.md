# NAS Installation History

Related: [UGREEN NASync DXP2800](../hosts/ugreen-nasync-dxp2800.md) and [Establish NAS Storage](../plans/establish-nas-storage.md).

## 2026-11-23 — Hardware installation reported

The operator reported that the UGREEN NASync DXP2800 L1 refurbished enclosure was installed in the HomeLab with a Seagate IronWolf `ST4000VN006` 4 TB HDD and Patriot P300 `P300P512GM28` 512 GB M.2 NVMe SSD. The operator thought the NAS was on switch port 5, but had not confirmed the cable trace and might move it. This superseded the earlier purchase-only status. Drive recognition/health, UGOS Pro version, pools, volumes, folders, services, backup jobs, and restore tests were not supplied or verified. No Acer file copy or laptop wipe was reported.

## 2026-12-20 — Storage layout verified

Operator-provided screenshots of the UGOS Pro Storage app showed both recognized drives in Normal status, along with two existing, separate Basic pools, each containing one ext4 volume.

- M.2 SSD 1: displayed 476.9 GB and 36°C. Storage Pool 1 displayed 461.5 GB; Volume 1 displayed 453.2 GB.
- Hard Drive 1: displayed 3.6 TB and 31°C. Storage Pool 2 displayed 3.6 TB; Volume 2 displayed 3.5 TB.
- Both pools and volumes displayed Normal status. Free capacity, detailed drive health-test results, drive model labels, and firmware version were not shown.

The existing ext4 layout differed from the earlier Btrfs proposal. [Establish NAS Storage](../plans/establish-nas-storage.md) will use these volumes, with Volume 2 intended for Minecraft backup storage. Network shares, permissions, backup copies and restore tests remained pending. The screenshots established existing conditions; no storage creation or formatting was performed in this inspection.

A subsequent Files app screenshot showed an existing `Backup` shared folder. The operator proposed using an individually permissioned Minecraft subfolder. Its volume placement, contents, effective permissions and SMB access still required verification.

The operator subsequently reported completing the Volume 2 placement check and creating the `minecraft-backups` subfolder. The backup identity, per-folder restrictions, SMB connectivity and test write/read remained pending.

The operator then clarified that a separate shared folder was needed. Screenshots of the creation and permission dialogs showed `minecraft-backups` on Volume 2, with network browsing hidden, unauthorized-content hiding enabled, administrator-only recycle bin access, no configured quota, and folder encryption disabled. The displayed effective permissions granted read/write to administrators and a dedicated standard backup user, with unrelated standard users denied. Final confirmation of these settings, access to other shares, SMB connectivity and backup tests remained pending. The dedicated share superseded the nested-folder approach.

A subsequent Files screenshot confirmed the separate share existed and was grouped using the Backup and Automation tags. This provides administrative organization while retaining a dedicated share access boundary. SMB access checks and backup/restore testing remained pending.

The operator subsequently selected the nested-folder layout for organization after reviewing UGOS parent and child permission behavior. The existing dedicated share was retained as a fallback during the proposed test. The nested layout requires parent read-only permission for the backup user, explicit child read/write access, sibling restrictions and verified SMB inheritance behavior before use. No nested access changes or dedicated-share retirement were confirmed at this point.

The operator reported setting the backup-users group to read-only on the `Backup` share and granting its dedicated Minecraft standard user, a member of that group, explicit read/write on the nested `minecraft-backups` folder. Export, Import and blue Automation tags were also reported in use. Effective access at the nested destination, parent write restrictions, sibling-folder read restrictions, transfer tests and retirement of the separate share remained pending.

The operator subsequently reported a successful laptop test while signed in as the dedicated backup user: opening the parent, creating/editing/renaming/deleting a test file within the nested folder, inability to create at the parent level, and denial of other backup folders and unrelated shares. The access protocol used for the laptop test was not specified. Pi SMB connectivity and a verified archive transfer still remained pending.

The UGOS Pro General screen subsequently showed firmware `1.22.1.0022`, Intel N100 with four cores and four threads, 8 GB Samsung memory displayed at 4800 MHz, CPU temperature 45°C, and LAN1 negotiated at 1 Gbps full duplex with MTU 1500. The device name and address were visible but remain private. The operator reported that hostname-based access had stopped working and selected private IP access until name resolution can be configured later.

The initial Pi SMB-client package installation encountered 404 responses for archived package versions. After receiving instructions to refresh APT metadata, install the client and connect to the private NAS address with the dedicated backup identity, the operator reported SMB working. The instructed test targeted the nested Minecraft folder beneath the backup share. A verified world archive transfer, isolated restore and backup scheduling were still pending.

## 2026-12-21 — Minecraft SMB archive transfer

Operator-provided SMB client output confirmed authentication using the dedicated backup account, access to the nested Minecraft backup destination, upload of the cold archive under a temporary filename and download back to the Pi. The operator reported the archive was visible in the NAS Files app. The read-back checksum and completed-file publication were pending. [Minecraft backup history](minecraft-java.md#2026-12-21--first-cold-backup-attempt).

The subsequent SHA-256 comparison matched the original and downloaded archive. The verified content awaited final rename and checksum-sidecar publication on the NAS.

On 2026-12-22, operator-provided listing confirmed the final archive and checksum sidecar. The SMB capacity listing returned 3,828,670,584 blocks of 1,024 bytes with 3,820,024,812 blocks available (approximately 3.56 TiB available). The first independent backup was published, with isolated restore pending. [Minecraft publication evidence](minecraft-java.md#2026-12-22--first-independent-backup-published).

The operator later reported the isolated restore and private gameplay checks passed. See the [Minecraft recovery evidence](minecraft-java.md#2026-12-22--isolated-restore-reported-successful).
