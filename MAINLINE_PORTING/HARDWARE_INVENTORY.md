# J106F SCX35L hardware inventory

**Target:** Samsung Galaxy J1 Mini Prime SM-J106F, device codename `j1minivelte`  
**SoC family in Samsung source:** SCX35L / SP9830I family; board compatible `sprd,sp8835eb`  
**Kernel baseline:** Samsung downstream Linux 3.10.65  
**Status:** source-derived inventory; not a verified live hardware dump.

This document separates what the J106F's own Samsung source explicitly describes from what still needs physical/device confirmation. It is not a device tree ready for mainline.

## 1. Board identity and memory

| Item | Source evidence | Status |
|---|---|---|
| Board compatible | `sprd,sp8835eb` | Confirmed in both J106F DTS revisions |
| SoC ID | `sprd,sc-id = <9830 0 0x20000>` in rev00; `<9830 1 0x20000>` in rev01 | Two source revisions; phone's actual revision unknown |
| CPU | Four Cortex-A7 CPU nodes | Confirmed in DTS |
| RAM | 1 GiB at physical `0x80000000` | Confirmed in DTS; still verify against live device / bootloader |
| GIC | ARM GIC at `0x12001000`, distributor and CPU interface ranges | Confirmed in DTS |
| Board boot style | Legacy ARM `MACHINE_START`, vendor map/IRQ/timer/clock hooks | Confirmed in board source; must be removed/replaced for modern DT boot |

The rev00 and rev01 trees are almost identical in their main hardware description but differ in board revision and SIM-slot configuration. Do not select one until the actual device revision is identified.

## 2. Core platform blocks

| Block | J106F source description | Mainline assessment |
|---|---|---|
| Interrupt controller | `arm,cortex-a15-gic`, fallback `arm,cortex-a9-gic` | Standard GIC driver should be reusable after validating GIC version/register layout and IRQ numbering |
| Timer / clocksource | Vendor `sprd,scx35-timer`; several SYSCNT/GPTIMER/APTIMER windows and IRQs | No evidence that this is the ARM architected timer. Needs a compatible timer driver or a proven alternate timer source |
| Clocks | `sprd,scx35-clock`, plus `sprd,scx35l-clocks` include with PLLs, fixed-factor clocks and many peripheral clocks | No SCX35L clock-controller driver in current upstream clock tree; substantial SoC clock work is required |
| Reset / power domains | Early board code directly manipulates AHB/AON/MM/GPU power and clock registers | Reset-controller and power-domain topology not yet fully described as standard DT providers |
| SMP | Four Cortex-A7 nodes; board code attaches vendor `sprd_smp_ops` | Secondary CPU bring-up mechanism must be reverse-engineered or matched to a supported generic mechanism; CPU nodes alone do not prove SMP works |
| GPIO | Digital GPIO controller at `0x40280000`, 256 lines; EIC GPIO at `0x40210000`, 16 lines; ADI GPIO banks | Vendor drivers/numbering need replacement or porting; do not map these numbers to mainline GPIO offsets without checking |
| Pinctrl | Controller at `0x402a0000`, vendor `sprd,pinctrl` and proprietary properties | Current upstream SC9860 pinctrl is not automatically compatible with SCX35L |
| ADI / PMIC bus | ADI block at `0x40030000`; ADI bus at `0x40038000`; nested watchdog, RTC, EIC and GPIO | SC2723-era integration is vendor-specific; needs MFD/regmap/regulator/RTC/interrupt design |
| DMA | Vendor DMA nodes around `0x20100000`; one DTS node uses `sprd,sharkl64-dma` | That compatible is a warning: verify actual SCX35L DMA register layout before reusing any newer SharkL64 driver |

## 3. Storage, connectivity and buses

- **eMMC:** SD host node at `0x20600000`, labelled `sdio_emmc`, interrupt 60, vendor compatible `sprd,sdhost-3.0`. It has board-specific clock and timing properties.
- **Removable SD:** SD host at `0x20300000`, interrupt 57, detect GPIO 144, vendor compatible `sprd,sdhost-3.0`.
- **Wi-Fi SDIO:** host at `0x20400000`, interrupt 58, labelled `sdio_wifi`; the actual Wi-Fi chipset/module and power/reset sequence still need identification.
- **UART:** four ports at `0x70000000` through `0x70300000`, interrupts 2–5, vendor compatible `sprd,serial`. UART1/2/3 are described with 26 MHz clocks; UART0 with 48 MHz. The Bluetooth wake-type property appears on these nodes, but which port is physically wired to Bluetooth must be verified.
- **I²C:** controllers at `0x70500000`, `0x70600000`, and `0x70700000`. Source lists camera devices, Melfas MIP4 touchscreen, SM5701 charger/LED controller and BMA2x2 accelerometer. A software I²C bus at GPIO 155/154 connects an SM5504 accessory switch.
- **SPI:** three controllers at `0x70a00000`, `0x70b00000`, and `0x70c00000`.
- **USB:** controller node at `0x20200000`, compatible `sprd,usb`; no matching mainline binding was established in this pass. Need PHY, role, charger-detection and connector wiring details.
- **Bluetooth:** likely UART-attached from the board's wake metadata, but chipset, UART assignment, rfkill and firmware details are not yet confirmed.
- **Modem:** extensive SIPC/shared-memory and LTE coprocessor regions are reserved. This is not a prerequisite for first Linux boot and should remain disabled/unclaimed until memory ownership and firmware handoff are understood.

## 4. Display and graphics

### Display controller / panel

The J106F DTS uses:

- Framebuffer/display node `sprd,sprdfb` at `0x20800000`, with a second register window at `0x21800000`.
- Three display interrupts (46, 48, 49).
- DISPC-related clocks, plus a reserved framebuffer region at `0x9EFFC000` of size `0x600000`.
- A separate GSP block at `0x20a00000`, interrupt 51.
- A panel node compatible `sprd,sprdfb-dsi-panel`, with external panel reset and supply sequencing, ESD GPIO 140, and a KTD2801 backlight controlled by GPIO 138.
- The generic panel child is empty in the DTS include; the exact panel controller/model and DSI mode/timings are not identified by this node alone.

**Assessment:** the old framebuffer driver is not a modern DRM/KMS driver. The newer upstream Spreadtrum DRM driver is not a drop-in replacement: its DPU match table currently names `sprd,sharkl3-dpu`, not this old SCX35L DISPC. The old DSI block may share protocol-level IP with newer Spreadtrum DSI hardware, but register compatibility must be proven before reuse. A display driver and panel description are a major porting gate.

### GPU

The J106F DTS explicitly identifies:

- `compatible = "arm,mali-400", "arm,mali-utgard"`
- GPU register window at `0x60000000`
- Seven IRQ entries, all represented by IRQ 39 in this vendor DTS, named GP/MMU/PP0/PPMMU0/PP1/PPMMU1/PMU
- GPU AXI/core clocks and a vendor frequency table reaching 512 MHz
- Vendor PMU/power-domain configuration properties

This confirms **Mali-400 (Utgard)** in the Samsung J106F source. It does not establish the exact GPU revision or working Linux clock/power sequencing.

Mainline's **Lima DRM driver** supports `arm,mali-400`; this is the most promising route for 3D acceleration. However, the SCX35L GPU clocks, power sequencing, reset and IRQ description must be translated into a valid Lima-compatible DT setup. A supported GPU core does not guarantee a working platform integration.

The ION heaps and two vendor IOMMU nodes are Android-era memory plumbing. Mainline should use the DMA/CMA and IOMMU framework appropriate to the actual hardware, not carry ION forward unchanged.

## 5. Power, battery, thermal and sensors

- **PMIC/regulators:** SC2723 regulator description is included from `sc2723-regulators.dtsi`. It defines DCDC/LDO rails and raw register/calibration data. These values are source evidence only, not a safe recipe for a new regulator driver.
- **Charging:** SM5701 is attached over I²C at address 0x49, with charger enable and IRQ GPIOs. This is separate from the SC2723 PMIC.
- **Battery:** board-specific battery data include is `sprd-scx35l_batterydata_j1minivelte_r00.dtsi`. Battery ID/thermistor calibration and fuel-gauge details need inspection and live validation.
- **Thermal:** three vendor thermal nodes and a CPU cooling node are present. Temperature sensor source and trip points need validation.
- **Sensors:** BMA2x2 accelerometer is listed; camera sensor devices are placeholders / board-specific endpoints; GPS is described as Broadcom BCM47520 with GPIO and regulator controls.
- **Audio:** `sprd-sound.dtsi` describes Spreadtrum codec/VBC/I²S components, but several codec and DAI nodes are explicitly disabled. A working mainline sound path is not established.
- **Keys:** a Spreadtrum keypad controller uses two EIC GPIOs and describes volume/home keys. Exact physical key wiring still needs checking.

## 6. Reserved memory and boot handoff

The J106F DTS reserves:

- SMEM: `0x87800000`, 5 MiB
- LTE modem: `0x89600000`, about 66.5 MiB as encoded
- Framebuffer: `0x9EFFC000`, 6 MiB
- ION: `0x9F5FC000`, about 3 MiB

The current chosen node contains Android initramfs addresses and Android boot arguments. These must not be copied into a postmarketOS/Cheip boot configuration. Preserve modem/SMEM regions only after understanding bootloader and modem ownership. A new Linux memory map should be generated from verified RAM, bootloader handoff, and actual reserved-memory requirements.

## 7. First-boot priority

1. Identify the exact board revision and obtain a reliable boot/recovery path.
2. Verify UART console wiring and bootloader handoff.
3. Implement minimum ARM32 DT boot: CPU, memory, GIC, working clocksource/timer, UART and early console.
4. Bring up eMMC and a root filesystem.
5. Add GPIO/pinctrl, regulators, SDIO/Wi-Fi and USB.
6. Solve DRM/KMS display and touchscreen.
7. Bring up Mali-400 through Lima only after clocks, power and memory are correct.
8. Add battery/charging, audio, sensors, Bluetooth, modem and deep sleep.

No kernel image has been built or booted as part of this inventory.
