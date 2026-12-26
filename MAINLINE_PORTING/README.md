# J106F Mainline Linux / Cheip OS research

> Research notes only. This branch is based on Samsung's downstream J106F kernel repository so the device evidence stays beside the notes. It is **not** an upstream Linux tree, a bootable kernel, or a claim that the J106F is supported by mainline Linux. The default `main` branch is unchanged.

## Target

- Device: Samsung Galaxy J1 Mini Prime, SM-J106F
- Device codename: `j1minivelte`
- SoC family reported by Samsung source: Spreadtrum SC9830I / SCX35L
- CPU: four ARM Cortex-A7 cores
- RAM described by both Samsung DTS revisions: 1 GiB at `0x80000000`
- Samsung vendor kernel: Linux 3.10.65
- Board compatible: `sprd,sp8835eb`
- Board IDs: `sprd,sc-id = <9830 0 0x20000>` (rev00) and `<9830 1 0x20000>` (rev01)

Primary device evidence:
- [J106F rev00 DTS](https://github.com/lasania32198/android_kernel_samsung_j1minivelte/blob/main/arch/arm/boot/dts/sprd-scx35l_sharkls_j1minivelte_rev00.dts)
- [J106F rev01 DTS](https://github.com/lasania32198/android_kernel_samsung_j1minivelte/blob/main/arch/arm/boot/dts/sprd-scx35l_sharkls_j1minivelte_rev01.dts)
- [J106F board file](https://github.com/lasania32198/android_kernel_samsung_j1minivelte/blob/main/arch/arm/mach-sc/board-j1minivelte.c)
- [J106F defconfig](https://github.com/lasania32198/android_kernel_samsung_j1minivelte/blob/main/arch/arm/configs/j1minivelte_defconfig)

## Findings: the Spreadtrum J3 experiment

Reference: [kcxt/linux-j3xnlte](https://github.com/kcxt/linux-j3xnlte), branch `j3xnlte`.

The branch history has a Linux 5.8-rc1 base commit dated 2020-06-14 and one device-enablement commit dated 2020-07-15:
- [Linux 5.8-rc1 base](https://github.com/kcxt/linux-j3xnlte/commit/b3a9e3b9622ae10064826dccb4f7a52bd88c7407)
- [J3 bring-up commit](https://github.com/kcxt/linux-j3xnlte/commit/a630289004bd38c91474db03c700da338e103db1)

The J3 commit adds/changes 40 files, including:
- ARM architecture Kconfig and Makefile changes to introduce a custom `ARCH_SPRD` path for 32-bit ARM.
- A new legacy `arch/arm/mach-sprd/` directory and `board-j3xnlte.c`.
- `sc9830a.dtsi`, `sc9830a-j3xnlte.dts`, and a device defconfig.
- A large set of SCX35L register maps and clock-tree headers.
- A Spreadtrum global-register helper and regulator implementation.

This is useful reverse-engineering material, but it is **not evidence of accepted upstream support**. It is a downstream fork of Linux 5.8-rc1 with a substantial vendor-code import. The repository does not, from the inspected branch history alone, establish a successful boot or a complete Linux phone.

### J3 is not an interchangeable donor

The J3 device tree identifies itself as:
- `compatible = "sprd,sc9830a"`
- `sprd,sc-id = <9830 5 0x20000>`
- 1.5 GiB RAM at `0x80000000`

The J106F Samsung DTS identifies itself as:
- `compatible = "sprd,sp8835eb"`
- SC ID revision 0 or 1, not 5
- 1 GiB RAM at `0x80000000`

The shared SC9830/SCX35L naming and Cortex-A7 CPU family are clues, not proof that clock, reset, PMU, interrupt, pinctrl, or peripheral register layouts match. Do not copy the J3 memory map, board ID, or device tree wholesale.

## What the J106F vendor source tells us

The J106F defconfig enables:
- `CONFIG_ARCH_SCX35`
- `CONFIG_ARCH_SCX35L`
- `CONFIG_MACH_J1MINIVELTE`
- `CONFIG_MACH_SP9830I`

It disables DRM and enables the legacy framebuffer stack. The board file uses old ARM machine initialization (`MACHINE_START`) and Spreadtrum-specific early clock, PMU, timer, and board hooks.

The J106F DTS describes legacy vendor-compatible devices such as:
- `sprd,scx35-clock`
- `sprd,scx35-timer`
- `sprd,sdhost-3.0`
- `sprd,sprdfb` / `sprd,sprdfb-dsi-panel`
- `sprd,pinctrl`
- Spreadtrum EIC/GPIO, ADI bus, and SC2723 PMIC-related nodes

These strings are not automatically handled by modern upstream drivers. Each node must be mapped to a real upstream binding/driver or a new driver must be developed. The Samsung DTS also contains Android-era reserved memory for modem, SMEM, framebuffer and ION; these carve-outs must be reconciled with the actual bootloader memory map and the Linux memory model before any new DTS is used.

## Current upstream architecture gap

The current upstream kernel exposes `ARCH_SPRD` under `arch/arm64/Kconfig.platforms`. The existing SoC-specific Spreadtrum clock drivers in `drivers/clk/sprd/Kconfig` are selected for ARM64 Spreadtrum platforms (or compile testing). Existing upstream Spreadtrum UART, SDHCI, and common pinctrl support is useful infrastructure, but the inspected upstream files do not provide a complete SC9830I 32-bit platform port.

Useful upstream source locations:
- [ARM64 Spreadtrum platform Kconfig](https://github.com/torvalds/linux/blob/master/arch/arm64/Kconfig.platforms)
- [Spreadtrum clock Kconfig](https://github.com/torvalds/linux/blob/master/drivers/clk/sprd/Kconfig)
- [Spreadtrum pinctrl Kconfig](https://github.com/torvalds/linux/blob/master/drivers/pinctrl/sprd/Kconfig)
- [Spreadtrum SDHCI Kconfig](https://github.com/torvalds/linux/blob/master/drivers/mmc/host/Kconfig)
- [Spreadtrum serial Kconfig](https://github.com/torvalds/linux/blob/master/drivers/tty/serial/Kconfig)

A January 2026 SC9832E clock-driver patch series is adjacent ecosystem activity, not SC9830I support. SC9832E is a different SoC; do not reuse its register definitions without evidence.

## Porting strategy

The goal is a clean device port on a current upstream Linux base, not a forward-port of the entire 3.10 kernel and not a copy of the J3's experimental ARM machine code.

### Phase 0: establish facts before coding

1. Obtain the exact J106F hardware revision (rev00 or rev01).
2. Obtain a stock boot image and partition map when practical; identify boot header, DTB placement, initramfs expectations, and bootloader constraints.
3. Capture UART boot logs if a safe, supported method is available.
4. Inventory panel controller, touch controller, Wi-Fi/BT chipset, PMIC, audio codec, sensors, modem, and storage controller from the actual device and stock source.
5. Compare SC9830I register definitions against J3 SC9830A and other SCX35L vendor sources. Record every match as confirmed, probable, or unknown.

### Phase 1: minimum kernel bring-up

Work from upstream generic ARM platform support and standard subsystem drivers where possible. Establish, in order:
1. Boot protocol, early console/UART, memory and DTB handoff.
2. GIC, timer, CPU bring-up and SMP.
3. Clock/reset/power controller support.
4. Pin control, GPIO and regulators/PMIC.
5. eMMC and basic USB.
6. Display controller/panel and touchscreen.

Do not begin with modem, camera, or Android compatibility layers. A serial console and reliable storage are the first meaningful milestones.

### Phase 2: graphical Linux

Cheip OS needs a usable modern graphics stack. The Samsung defconfig has DRM disabled and uses a proprietary framebuffer path. We must identify the actual display controller and determine whether it can be supported by upstream DRM/KMS. The Mali-400 GPU is a separate investigation: establish the exact GPU core/revision, kernel interface, firmware needs, and Mesa driver viability. A working framebuffer alone does not prove accelerated graphics or a usable Cheip OS shell.

### Phase 3: device functionality and Cheip OS

After the base system boots reliably:
- Wi-Fi and Bluetooth
- Battery, charging and thermal monitoring
- Audio
- Sensors
- GPS
- Modem/telephony
- Suspend/resume and power management

Then bring up postmarketOS first, followed by Cheip OS integration.

## Rules for this project

- Keep Samsung's `main` branch untouched as the vendor reference.
- Keep Android bring-up branches untouched.
- Do not transplant J3 board IDs, memory sizes, clocks, regulator values, or peripheral nodes without J106F evidence.
- Do not invent register offsets or clock rates.
- Do not flash experimental images until the boot chain and recovery path are understood.
- Label all hardware assumptions as confirmed, probable, or unknown.
- A successful kernel compile is not a successful boot; a boot is not a usable phone; a framebuffer is not a complete graphics stack.

## Detailed research documents

- [Hardware inventory](HARDWARE_INVENTORY.md): J106F peripherals, memory reservations, display, GPU and confidence levels.
- [Upstream gap analysis](UPSTREAM_GAP_ANALYSIS.md): actual upstream driver matches, architecture decision and missing SCX35L support.
- [Porting roadmap](PORTING_ROADMAP.md): gated bring-up plan from bootloader discovery to Cheip OS.

## Current status

- [x] Locate and inspect the J3 Linux 5.8-rc1 experiment.
- [x] Compare J3 and J106F identifiers, RAM map and major device-tree differences.
- [x] Inventory J106F peripherals from both Samsung DTS revisions and related includes.
- [x] Inspect J106F board init, defconfig, clocks and SC2723 regulator descriptions.
- [x] Inspect current upstream Spreadtrum clock, pinctrl, UART, SDHCI and DRM driver match tables.
- [x] Confirm Mali-400 from the J106F DTS and identify upstream Lima as the candidate DRM GPU driver.
- [ ] Identify actual J106F board revision.
- [ ] Obtain stock boot image / partition map.
- [ ] Establish UART/bootloader path.
- [ ] Verify SCX35L timer, SMP, clock and reset behavior.
- [ ] Identify the exact DISPC/DSI IP and panel controller.
- [ ] Start upstream ARM32 kernel configuration and first boot attempt.

This is still a research baseline. No SCX35L driver has been written, no kernel has been built, and no J106F mainline boot has been demonstrated.
