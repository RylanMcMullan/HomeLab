# Hosts

Host documents describe physical devices, installed hardware, capability limits, attached equipment, and currently installed OS/platform. Services have their own mutable [records](../services/README.md) and link to their host. Dated performance/free-space snapshots belong in [history](../history/README.md). Private addresses and endpoints stay outside the repository.

| Host | Current role | OS / platform | Status |
| --- | --- | --- | --- |
| [HP EliteDesk](hp-elitedesk.md) | Primary virtualization host | [Proxmox VE](../services/proxmox-ve.md), last version check 2026-09-14 | Deployed |
| [Raspberry Pi 5](raspberry-pi-5.md) | Minecraft Java server host | OS `UNKNOWN` | Deployed |
| [Acer Nitro 5 AN515-54](acer-nitro-5.md) | Existing laptop; AI conversion deferred | Windows 11 Home | Hardware inventoried; Linux/AI stack not deployed |
| [UGREEN NASync DXP2800](ugreen-nasync-dxp2800.md) | NAS hardware; storage setup pending | UGOS Pro intended; installed version `UNKNOWN` | Enclosure, HDD, and SSD reported installed 2026-11-23 |
