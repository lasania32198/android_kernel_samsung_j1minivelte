# Mainline Linux gap analysis for J106F / SCX35L

**Snapshot checked:** Linux upstream `master` source files via the torvalds/linux GitHub repository.  
**Purpose:** distinguish generic upstream infrastructure from drivers that actually match the J106F.  
**Caution:** a Kconfig option or a similar SoC name is not proof of register-level compatibility.

## Executive conclusion

The most plausible long-term route is an **ARM32 device-tree port on the generic ARM multi-platform framework**, with new or adapted SCX35L platform drivers. Do not start by importing the J3's custom `ARCH_SPRD` fork as if it were upstream.

The current upstream `ARCH_SPRD` platform selection lives under ARM64 Kconfig. The J3 experiment added its own ARM32 `ARCH_SPRD` and `arch/arm/mach-sprd` path in a downstream 5.8-rc1-based tree. That is useful research material, but it is not upstream support and is not a proven complete port.

ARM's generic multi-platform ARM32 configuration exists and is designed for device-tree-based platforms. A Cortex-A7/GIC platform can in principle be integrated there, but J106F-specific timer, clock, SMP, pinctrl, PMIC and display support still have to be solved. We should not invent a new machine directory or architecture symbol unless a concrete requirement forces it.

## Driver-by-driver findings

| Subsystem | Current upstream state checked | J106F compatibility |
|---|---|---|
| ARM32 architecture | `ARCH_MULTIPLATFORM` exists in `arch/arm/Kconfig` | Candidate base. Needs DT, CPU/GIC and platform integration |
| Spreadtrum architecture | `ARCH_SPRD` is defined in `arch/arm64/Kconfig.platforms` | ARM64-only in the inspected upstream tree; not directly usable by the 32-bit SC9830I |
| Spreadtrum clocks | Common framework plus SC9860, SC9863A and UMS512 clock drivers | No SCX35L/SP9830I driver or matching old compatible. New clock controller work needed |
| Spreadtrum pinctrl | Generic Spreadtrum pinctrl plus SC9860-specific driver | SC9860 compatible is not J106F's `sprd,pinctrl`; no automatic reuse |
| UART | `sprd_serial.c` supports `sprd,sc9836-uart` and `sprd,sc9632-uart` | J106F uses `sprd,serial`; register layout/clock/IRQ behavior must be compared before adding a compatible |
| SD/eMMC | Upstream `sdhci-sprd.c` matches `sprd,sdhci-r11` | J106F uses `sprd,sdhost-3.0`; could be related but not established as the same SDHCI revision |
| DRM/KMS | Upstream Spreadtrum DRM has DPU and DSI components; DPU match table checked only includes `sprd,sharkl3-dpu` | J106F uses old `sprd,sprdfb` DISPC at 0x20800000. Not a drop-in match; likely new/ported display controller support |
| Mali GPU | Mainline Lima matches `arm,mali-400` and `arm,mali-450` | GPU core compatible matches. SCX35L clock, reset, power and IRQ wiring still need integration |
| Regulators/PMIC | No SC2723-specific upstream driver established in this pass | Vendor SC2723 register/calibration map requires careful port or MFD/regmap implementation |
| Timer | Generic ARM timer framework exists; J106F DTS uses `sprd,scx35-timer` | Must prove whether an architected timer exists/enabled. Otherwise port timer driver |
| USB | Mainline has generic USB frameworks and many PHY/DRD drivers | Vendor `sprd,usb` node lacks an established matching binding in this pass |
| DMA/IOMMU | Mainline DMA/IOMMU frameworks exist | Vendor DMA and IOMMU blocks need exact IP identification; do not reuse SharkL64 compatible blindly |
| Audio | Mainline ASoC framework exists | Vendor VBC/codec blocks are disabled or proprietary in this DTS; separate project after boot/display |

## Important correction: the J3 is a donor for research, not a kernel base

The J3 repo `kcxt/linux-j3xnlte` is a downstream kernel based on Linux 5.8-rc1 with one J3-specific commit. That commit adds an ARM32 Spreadtrum architecture path, a legacy board file, a small SC9830A DTS, register headers and selected drivers.

The J3 device tree says:

- `compatible = "sprd,sc9830a"`
- `sprd,sc-id = <9830 5 0x20000>`
- 1.5 GiB RAM at 0x80000000
- Four Cortex-A7 CPUs and a GIC at 0x12001000

The J106F says:

- `compatible = "sprd,sp8835eb"`
- SC ID revision 0 or 1
- 1 GiB RAM at 0x80000000
- Four Cortex-A7 CPUs and a GIC at the same base

Shared Cortex-A7/GIC and SC9830 family naming are useful clues. They do not prove that PLLs, clock gates, interrupt routing, pin muxes, DMA, SD host, display or PMIC registers are interchangeable. The J3 DTS itself is sparse and primarily contains CPU/GIC/memory/simple-framebuffer information; it is not a complete working phone hardware description.

Use J3 sources to compare register maps and initialization sequences one block at a time. Record every difference. Never transplant the J3 board ID, memory map, clocks or board init wholesale.

## Architecture decision

### Preferred starting point: generic ARM32 + DT

Investigate a mainline ARM32 multi-platform build with:

- `CONFIG_ARCH_MULTI_V7` / `CONFIG_ARCH_MULTIPLATFORM`
- `CONFIG_OF`
- standard Cortex-A7 CPU support and GIC
- a J106F DTB
- dedicated SCX35L clock, timer, pinctrl/GPIO, PMIC and SMP integration

This avoids reviving a legacy `MACHINE_START` platform architecture merely to reproduce Samsung's 3.10 design. It is a direction to test, not a claim that the current source boots this way today.

### When a custom ARM32 architecture path might be justified

Only if the SCX35L needs non-generic early initialization that cannot be expressed safely through existing ARM multi-platform and DT mechanisms, or if its secondary CPU boot/SoC integration requires platform hooks not otherwise available. Even then, design it for upstreamable DT-based drivers rather than copying the J3's one-off downstream architecture.

## Critical blockers / unanswered questions

1. **Boot chain:** bootloader unlock state, kernel image format, DTB handoff, partition map, recovery path and boot image header are unknown.
2. **Board revision:** rev00 vs rev01 is unknown.
3. **UART:** exact physical console port and pin mux are unknown.
4. **Timer/SMP:** no confirmed generic timer or CPU bring-up method.
5. **Clock/reset/power:** SCX35L PLL and gate maps need validation against J3 and other SCX35L sources, then hardware tests.
6. **Display:** old DISPC register IP and DSI PHY/controller compatibility with upstream DRM must be identified. Panel controller and timings are unknown.
7. **GPU:** Mali-400 is confirmed in the DTS; Lima is promising, but power/clock/reset and memory integration remain untested.
8. **PMIC:** SC2723 regulator data and ADI transport need a safe, documented driver path.
9. **Wi-Fi/BT:** actual module/chipset and firmware requirements are unknown.
10. **RAM reservations:** Android modem/SMEM/ION carveouts must be reconciled with bootloader and modem ownership before changing memory use.

## Recommended implementation order

### Phase A: prove the platform can boot
- Obtain stock boot image and partition map when data permits.
- Determine board revision and bootloader behavior.
- Capture bootloader/UART output.
- Build a minimal ARM32 DT kernel with CPU, RAM, GIC, timer, UART and eMMC.
- Keep modem, GPU, display and nonessential peripherals disabled initially.

### Phase B: establish a usable Linux base
- Root filesystem and eMMC.
- GPIO/pinctrl and regulators.
- USB gadget/host and SDIO.
- Touchscreen and input.

### Phase C: graphical system
- Identify DISPC and DSI IP precisely.
- Implement DRM/KMS and panel support.
- Enable Lima for Mali-400 after platform power/clock integration.
- Validate Mesa userspace and compositing performance on 1 GiB RAM.

### Phase D: phone features
- Battery/charger/thermal.
- Wi-Fi/Bluetooth.
- Audio.
- Sensors/GPS.
- Modem, telephony and suspend only if practical.

### Phase E: Cheip OS
First get a plain postmarketOS/mainline userspace booting. Only then layer Cheip OS on top. The OS's UI cannot compensate for a missing kernel display driver.

## Source files inspected

### Device-specific Samsung source
- `arch/arm/boot/dts/sprd-scx35l_sharkls_j1minivelte_rev00.dts`
- `arch/arm/boot/dts/sprd-scx35l_sharkls_j1minivelte_rev01.dts`
- `arch/arm/boot/dts/scx35l-sp9830iea-5m-clocks.dtsi`
- `arch/arm/boot/dts/sc2723-regulators.dtsi`
- `arch/arm/boot/dts/sprd-sound.dtsi`
- `arch/arm/mach-sc/board-j1minivelte.c`
- `arch/arm/configs/j1minivelte_defconfig`

### J3 comparison source
- `kcxt/linux-j3xnlte`, branch `j3xnlte`
- `arch/arm/boot/dts/sc9830a.dtsi`
- `arch/arm/boot/dts/sc9830a-j3xnlte.dts`
- `arch/arm/mach-sprd/board-j3xnlte.c`
- `arch/arm/configs/sc9830a_defconfig`

### Upstream Linux files
- `arch/arm/Kconfig`
- `arch/arm/Makefile`
- `arch/arm64/Kconfig.platforms`
- `drivers/clk/sprd/Kconfig`, `drivers/clk/sprd/Makefile`
- `drivers/pinctrl/sprd/Kconfig`
- `drivers/tty/serial/sprd_serial.c`
- `drivers/mmc/host/sdhci-sprd.c`
- `drivers/gpu/drm/sprd/sprd_dpu.c`, `drivers/gpu/drm/sprd/sprd_dsi.c`
- `drivers/gpu/drm/lima/lima_drv.c`
- `Documentation/devicetree/bindings/gpu/arm,mali-utgard.yaml`

## Bottom line

The J106F is not an impossible target simply because its stock kernel is 3.10.65. It has a standard ARMv7 CPU and GIC, and its Mali-400 core has a mainline Lima driver. But the old SCX35L platform glue, timer, clocks, pinctrl, PMIC and especially display controller are substantial missing pieces. The project should be treated as a new ARM32 SoC port with valuable vendor/J3 reverse-engineering references, not as a device-tree copy job.
