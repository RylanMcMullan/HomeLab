# UPS sizing and selection

This record preserves the dated comparison and inferred load baseline. The selected operating plan is [Configure UPS Protection](../plans/configure-ups-protection.md). Purchase, vendor specifications, and bench results are recorded separately. No lab power measurement or UPS drill was recorded during the selection.

## 2026-12-01 — Rack, power feed, and candidates

The [rack](../network/topology.md) bay next to the [UGREEN NASync DXP2800](../hosts/ugreen-nasync-dxp2800.md) was reported to accommodate a UPS body up to **6 in wide × 8.75 in high × 16 in deep**. Approximately 10 in were open behind the placement. Side clearance was at least 2 in and could be increased to 4 in. The lab reportedly shared an eight-outlet basic PDU. Its exact model, rating, and any surge circuitry were unknown. No devices drew PoE from the TL-SG108PE. The household Zyxel gateway's power feed was unknown.

### Published equipment power data

| Device | Published power datum | How to use it |
| --- | --- | --- |
| [UGREEN NASync DXP2800](https://ai.ugreen.com/products/ugreen-nasync-dxp2800-nas-storage) | 16.38 W during the vendor's drive-access test; 12 V/5 A (60 W) adapter | Test used a different drive configuration. The adapter rating is output capacity, not measured wall draw. |
| [TP-Link TL-SG108PE](https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108pe/) | About 5.41 W without PoE clients in the vendor specification | Hardware revision and current wall draw are `UNKNOWN`; adding PoE devices changes this substantially. |
| [TP-Link Archer BE3500](https://www.tp-link.com/us/home-networking/wifi-router/archer-be3500/) | 12 V/2 A (24 W) supplied adapter | Maximum adapter output rating, not typical consumption. |
| [HP EliteDesk 800 G5 Mini](https://h10032.www1.hp.com/ctg/Manual/c06439994.pdf) | Maintenance guide lists 65 W, 90 W, and 150 W adapter options | The installed adapter and actual AC draw are `UNKNOWN`. |
| [Acer Nitro 5 AN515-54](https://store.acer.com/en-sg/acer135wpoweradaptor-cord-5-5phy-large-pin) | Acer lists a 135 W adapter compatible with some AN515-54 variants | This unit's installed adapter and actual draw are `UNKNOWN`; planned battery removal has not been verified. |
| [Raspberry Pi 5](https://www.raspberrypi.com/products/27w-power-supply/) and [Raspberry Pi 4B](https://www.raspberrypi.com/products/type-c-power-supply/) | Official supplies are rated 27 W and 15 W, respectively | Supply capacities do not establish actual draw, especially with the Pi 5's USB SSD. The Pi 4B is not yet deployed. |

The adapter values describe DC output capacity. A 425 W whole-lab ceiling came up in discussion as an unmeasured sizing scenario. The spare Pi 4B was available as a potential controller and had no load in the rack estimate.

### Vertiv candidate and integration research

The [Vertiv PowerUPS 200 Essential PSA6E-1500LVT](https://www.vertiv.com/en-us/products-catalog/critical-power/uninterruptible-power-supplies-ups/vertiv-powerups-200-line-interactive-desktop-series/) was the initial test candidate. Its [North American guide](https://www.vertiv.com/49dbfe/globalassets/shared/powerups-200-essential-series-120v_user-guide_nam_english_sl-80443_reva_03-26_web.pdf) rates it at 1440 VA / 850 W and 5.71 × 7.68 × 15.75 in (W × H × D). Some listings use 1500 VA shorthand. The six battery-backed outlets matched the intended core feed. The guide also lists two surge-only outlets, two 12 V/7 Ah batteries, and a 4 ft data cable. The body fits the bay when the installation also provides the required 4 in of clear space at the front, rear, and each side.

The rear USB-B port provides communication. The front USB ports charge devices. The [EPA ENERGY STAR record](https://data.energystar.gov/d/ifxy-2uty), available [as indexed for this SKU](https://device.report/energystar/4587263), identifies USB HID. The [NUT catalog](https://networkupstools.org/stable-hcl.html) search did not produce an exact-model report. Recognition, field mapping, commands, and UGOS interoperability remained unknown. A [standard NUT USB HID driver](https://networkupstools.org/docs/man/usbhid-ups.html) test on the NAS or spare Pi was the proposed first step. Debian distributes [NUT for ARM64](https://packages.debian.org/en/bookworm/arm64/nut-server). The NUT driver's `explore` mode can collect descriptor evidence if a device needs upstream mapping work.

[Vertiv Power Assist](https://www.vertiv.com/493bfe/globalassets/products/monitoring-control-and-management/software/vertiv-power-assist/vertiv-power-assist-data-sheet-sl-706022.pdf) documents Windows and Debian amd64 software, live UPS load percentage, and time-stamped alarms. Exact real-watt reporting and continuous load history for this model were unverified. Its [installation guide](https://www.vertiv.com/49d20b/globalassets/products/monitoring-control-and-management/software/vertiv-power-assist/power-assist-quick-installation-guide---multi-language-version2.pdf) also describes a REST API and multi-computer mode with the USB-connected primary shutting down last. Using the Linux vendor package would put that role on an x86 host such as the HP or Acer. The Pi's ARM64 architecture was outside that package's published requirements.

### Other compact candidates

| Model | Capacity and body dimensions (W × H × D) | USB/NUT evidence | Fit or other consideration |
| --- | --- | --- | --- |
| [Vertiv PSA6E-1000LVT](https://www.vertiv.com/49dbfe/globalassets/shared/powerups-200-essential-series-120v_user-guide_nam_english_sl-80443_reva_03-26_web.pdf) | 1000 VA / 550 W. 4.72 × 7.1 × 13.98 in | Rear USB data connection. Exact-model NUT support unverified. | Body fits. [B&H listed $149.99](https://www.bhphotovideo.com/c/product/1946305-REG/vertiv_liebert_psa6e_1000lvt_powerups_200_essential.html) on 2026-12-01. Vertiv lists 3.8 min at 412.5 W and 4.0 min at 440 W, leaving limited reserve near 425 W. |
| [APC BX1000M](https://www.se.com/us/en/product/BX1000M/apc-backups-pro-1000-compact-tower-1000va-120v-avr-lcd-8-nema-outlets-4-surge/) | 1000 VA / 600 W. 3.58 × 7.48 × 12.2 in | [Exact-model NUT report](https://networkupstools.org/ddl/APC/Back-UPS_XS_1000M.html) uses `usbhid-ups` and shows battery/runtime, load percent, and on-battery status. | Fits and has stronger NUT evidence, but [recent listed prices near $184](https://pcpricewatch.com/products/52845) exceed $150. |
| [CyberPower CP1000PFCLCD](https://www.cyberpowersystems.com/product/ups/pfc-sinewave/cp1000pfclcd/) | 1000 VA / 600 W. 3.94 × 9.7 × 10.24 in | [Exact-model NUT report](https://networkupstools.org/ddl/Cyber_Power_Systems/CP1000PFCLCD.html) uses `usbhid-ups`. | Height exceeds the 8.75 in rack limit. $199.95 manufacturer MSRP. |
| [APC BE600M1](https://www.se.com/us/en/product/BE600M1/apc-backups-600va-120v-1-usb-charging-port-7-nema-outlets-2-surge/) ([Amazon B01FWAZEIU](https://www.amazon.com/dp/B01FWAZEIU)) | 600 VA / 330 W, 10.8 × 5.5 × 4.1 in in APC's orientation | APC lists USB communications separately from the USB-A charger. Exact pairing with the DXP2800 was untested. | Five battery-backed outlets. The nominal width exceeds the side bay in its published orientation, and 330 W leaves little margin over the heavy-use estimate. APC specifies a [replaceable APCRBC154 cartridge](https://www.se.com/us/en/product/APCRBC154/apc-replacement-battery-cartridge-154/). |

The earlier price target was $150 before considering the 850 W Vertiv. The BX1000M had the strongest exact-model NUT evidence among the fitting alternatives reviewed. Product prices in this record are dated observations.

## 2026-12-02 — Purchases and APC selection

The operator reported ordering the **APC Back-UPS BVK950M2** ([Amazon B0B3F77R6N](https://www.amazon.com/dp/B0B3F77R6N)) for **$106 after tax** and the **Vertiv PSA6E-1500LVT** ([Amazon B0GHZ15CYH](https://www.amazon.com/dp/B0GHZ15CYH)) for **$160 after tax**. The operator subsequently reported canceling the Vertiv order and leaving the APC ordered. APC delivery, electrical installation, and device acceptance remained `UNKNOWN`. The operator prioritized battery-backed surge-protected outlets, smaller footprint, and adequate runtime for orderly shutdown. The BVK950M2 manual calls for floor placement during operation. Shelf suitability remained unconfirmed even though the body fit. The APC's 27% smaller body footprint and $54 lower cost favored it for the measured-load validation to follow. Vertiv provided 370 W more rated output and about 17% more rated watts per dollar at the reported prices.

### Estimated rack load

These are inferred AC loads at the UPS output for the six documented devices, assuming the Acer is on AC without charging its battery, the switch has no PoE clients, and the spare Pi 4B, household gateway, and any extra peripherals are outside this feed. Actual draw and the Acer's battery state remain `UNKNOWN`. The simultaneous heavy scenario includes the planned Acer GPU workload and is useful for sizing future use.

| Load | Normal current use | Simultaneous heavy use | Evidence used for the estimate |
| --- | ---: | ---: | --- |
| HP EliteDesk 800 G5 Mini | 12–25 W | 65–95 W | HP gives about 13 W at idle for a representative G5 Mini. The heavy range is inferred from a related G6 Mini with a 65 W CPU that was measured at 89–91 W under benchmarking. [HP QuickSpecs](https://device.report/m/ba1bbef101768a04ee20bc4bf412890dda4184f8ee78a8f935237f60c5a5da5a) · [ServeTheHome wall test](https://www.servethehome.com/hp-elitedesk-800-g6-mini-65w-review-tmm-more-power/3/) |
| Acer Nitro 5 AN515-54 | 8–25 W | 90–135 W | A specimen with the same i5-9300H and GTX 1650 drew 5–11 W idle and 89–132 W under load. Linux GPU power management and battery charging can change readings. [Notebookcheck wall test](https://www.notebookcheck.net/Acer-Nitro-5-Core-i5-9300H-GeForce-GTX-1650-Laptop-Review.420481.0.html) |
| UGREEN DXP2800 with HDD and NVMe | 10–22 W | 20–35 W | UGREEN recorded 16.38 W during drive access in a different drive configuration. An independent CPU, memory, and disk stress test of the DXP2800 reached 34.7 W. [UGREEN lab results](https://ai.ugreen.com/blogs/knowledge/how-much-power-does-your-nas-consume) · [OCinside measurement](https://www.ocinside.de/review/ugreen_dxp2800/4/) |
| Raspberry Pi 5 with USB SSD | 6–12 W | 10–18 W | The 8 GB board measured 3.5–5.5 W idle in an independent test. Raspberry Pi reports roughly 12 W for the board under its most intensive work. The estimate allows for the external SSD and power adapter. [CNX wall test](https://www.cnx-software.com/2024/08/27/comparison-of-raspberry-pi-5-with-2gb-and-8gb-ram-hardware-benchmarks-and-power-consumption/) · [Raspberry Pi](https://www.raspberrypi.com/news/introducing-raspberry-pi-5/) |
| Archer BE3500 and TL-SG108PE | 10–15 W | 11–17 W | TP-Link reports 5.63 W idle for the Archer and 5.4 W without PoE clients for the switch V3. [Router energy data](https://www.tp-link.com/us/landing/tp-link-sne-energy-information-2025/) · [Switch specifications](https://www.tp-link.com/us/business-networking/easy-smart-switch/tl-sg108pe/v3/) |
| **Rounded total** | **45–100 W** | **195–300 W** | About 70 W is a reasonable planning estimate in normal use. Both ranges describe scenarios and leave actual peak draw to be measured. |

The intended estimate covered the [HP EliteDesk](../hosts/hp-elitedesk.md), [Acer Nitro 5](../hosts/acer-nitro-5.md), [Raspberry Pi 5](../hosts/raspberry-pi-5.md), [UGREEN NASync DXP2800](../hosts/ugreen-nasync-dxp2800.md), and [Archer BE3500 and TL-SG108PE](../network/topology.md). Other devices and additional PoE would need their own measurements. The 425 W scenario would use approximately 89% of APC's output rating and leave 55 W of wattage headroom. The rating by itself gave no runtime at that load.

### Battery output and runtime

| Published characteristic | APC BVK950M2 | Vertiv PSA6E-1500LVT |
| --- | --- | --- |
| Rated output | 950 VA / 480 W | 1440 VA / 850 W |
| Body (W × H × D) | 4.72 × 6.30 × 13.98 in | 5.71 × 7.68 × 15.75 in |
| Battery-backed, surge-protected outlets | Six NEMA 5-15R | Six NEMA 5-15R |
| Battery waveform / transfer | Stepped sine approximation, 6 ms typical and 10 ms max | Simulated sine, 2–6 ms typical and 10 ms max |
| Battery | One 12 V/9 Ah | Two 12 V/7 Ah |
| U.S. battery service | Qualified service. Official replacement cartridge and out-of-warranty quote were unavailable | Owner-replaceable. Guide lists `VBATKIT203`, brochure lists `VBATKIT202`. Exact orderable kit and price were unconfirmed |
| U.S. published limited warranty | Three years hardware and 12 months battery per current service FAQ | Three years including battery per North American series announcement |

[APC data sheet](https://media.distributordatasolutions.com/xml_apc/2025q4/documents/0879aee4ff9d5b760498d4754dd0cec96feb96e9.pdf) · [APC user manual](https://cdn.cs.1worldsync.com/d0/b3/d0b3bfad-47a6-4250-8b97-332af7c273aa.pdf) · [APC U.S./Canada battery service](https://www.se.com/us/en/faqs/FAQ000276876/) · [APC U.S. warranty](https://www.se.com/us/en/faqs/FAQ000277525/) · [Vertiv model guide](https://www.vertiv.com/49dbfe/globalassets/shared/powerups-200-essential-series-120v_user-guide_nam_english_sl-80443_reva_03-26_web.pdf) · [Vertiv kit brochure](https://www.vertiv.com/49dbf9/globalassets/shared/vertiv-powerups-200-line-interactive-series_brochure_na-en_sll-80438_r0126.pdf#page=9) · [Vertiv warranty announcement](https://www.vertiv.com/en-us/about/news-and-events/corporate-news/2026/vertiv-introduces-backup-power-for-personal-devices-and-business-applications/)

APC's [series brochure](https://assets.gordonelectricsupply.com/datasheets/ts/SchneiderElectric-APC_04798_1-3_CAT.pdf#page=2) gives **76 min at 40 W, 39 min at 79 W, and 24.5 min at 119 W** for this SKU. Retailer high-load figures differed. No manufacturer data point comparable to the heavy-load estimate was identified for the APC. Schneider's data sheet gives six hours as typical recharge, and the operating manual allows ten hours to recharge after a complete discharge. The [Vertiv runtime table](https://www.vertiv.com/49dbfe/globalassets/shared/powerups-200-essential-series-120v_user-guide_nam_english_sl-80443_reva_03-26_web.pdf#page=23) contains the following new-battery resistive-load estimates at 25 °C.

| Output load | Approximate Vertiv runtime |
| ---: | ---: |
| 170 W | 21.3 min |
| 212.5 W | 13.0 min |
| 255 W | 12.7 min |
| 340 W | 7.9 min |
| 425 W | 4.5 min |
| 510 W | 3.9 min |
| 595 W | 2.8 min |

The common simulated-sine waveform category applies when running on battery. Both transfer time and adapter sensitivity can affect operation. HP publishes a 65 W adapter without PFC and 90 W and 150 W options with active PFC. The installed HP and Acer adapter models and the Acer PFC design were unknown. The NAS, Pi, router, and switch receive DC through their adapters. Live transfer under load was needed to check for host resets, USB SSD disconnects, storage errors, or network link drops. The [CyberPower CP1000PFCLCD](https://www.cyberpowersystems.com/product/ups/pfc-sinewave/cp1000pfclcd/) specifies true sine-wave battery output. Its height exceeded the bay limit. [HP maintenance guide](https://h10032.www1.hp.com/ctg/Manual/c06439994.pdf#page=14) · [Schneider transfer troubleshooting](https://www.se.com/us/en/faqs/FA158811/)

Typical lead-acid battery service life was estimated at **three to five years**. Heat and frequency of discharge affect that interval. Schneider's exact-SKU service FAQ and safety instructions specify qualified service even though older listings and the specification table mention user replacement and list `RBC17`. The U.S./Canada service FAQ says there is no orderable RBC for this SKU. Vertiv's conflicting kit identifiers require confirmation with its support team before purchasing parts. New cross-SKU retail prices and future service quotes were uncertain. [APC manual](https://cdn.cs.1worldsync.com/d0/b3/d0b3bfad-47a6-4250-8b97-332af7c273aa.pdf) · [Vertiv battery life](https://www.vertiv.com/en-us/insights/articles/blog-posts/5-common-ups-battery-mistakes-and-how-to-avoid-them/)

### Control and recovery assumptions at selection

The proposed controller was the DXP2800 running native UGOS USB UPS support and its built-in NUT server. Home Assistant on Proxmox would read the same data for telemetry. Recognition of the BVK950M2, network client permissions, USB data fields, input-loss notifications, shutdown ordering, and output cycling for unattended restart all remained unverified. Schneider's Windows PowerChute utility provided a bench-test option. Synology listed the BVK950M2 as **Vendor Recommended** for its DS723+. NUT lists the BVK series for `usbhid-ups` with a warning that it may need driver adjustments. A BVK750M2 report of spurious low-battery and replace-battery flags led to a series-wide driver change in the NUT 2.8.4 release. No exact-model BVK950M2 test result for NUT or UGOS was identified. [APC PowerChute compatibility](https://www.se.com/us/en/faqs/FA315835/) · [Synology DS723+ UPS list](https://www.synology.com/en-us/compatibility?category=upses&model=DS723%2B&search_by=products) · [UGOS hardware and power](https://support.ugnas.com/detail/article/en-US/94) · [NUT hardware list](https://networkupstools.org/stable-hcl.html?model=Back-UPS) · [NUT report and fix](https://github.com/networkupstools/nut/issues/2942)

One alternative explored using APC for the NAS and shared network and Vertiv for other hosts. USB would supply the NAS with APC state only. Each UPS and feed would have required an independent runtime, shutdown, and recovery check. The subsequent cancellation closed that option for this purchase. The comparison remains available for future sizing.

### Validation record to append

The operator will add the first measurement and outage-drill results as a later dated entry. Include meter model, connected devices, Acer battery and switch PoE states, representative and heaviest readings in W/VA, workload and duration, transfer and NUT events, each host's shutdown time, demonstrated battery reserve, and recovery outcomes. Keep raw readings and private configuration in the approved external HomeLab reference directory.

## 2026-12-20 — UPS delivered

Delivery of the selected APC Back-UPS BVK950M2 was reported. It was not yet installed or tested. The operator put installation after initial Minecraft administration improvements and requested a graceful Minecraft save/stop on a sustained UPS battery event. The [UPS plan](../plans/configure-ups-protection.md#minecraft-soft-shutdown) tracks validation.
