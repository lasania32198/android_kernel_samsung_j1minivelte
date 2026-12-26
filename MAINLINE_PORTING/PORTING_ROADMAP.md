# Cheip OS J106F porting roadmap

This roadmap is deliberately gated. Do not skip a gate because a kernel compiles.

## Gate 0 — identify the phone and preserve recovery
- [ ] Confirm SM-J106F model and board revision (rev00/rev01).
- [ ] Obtain stock boot image, recovery image if available, and full partition map.
- [ ] Record bootloader lock/unlock state and supported boot image format.
- [ ] Establish a tested recovery path before any experimental flash.
- [ ] Identify UART pads/console and capture bootloader output if practical.

**Exit condition:** known board revision, verified boot format, partition map and recovery route.

## Gate 1 — minimum ARM32 mainline boot
- [ ] Evaluate generic ARM32 multi-platform + DT before adding a custom architecture.
- [ ] CPU, RAM and GIC DT nodes.
- [ ] Working clocksource/timer (do not assume architected timer).
- [ ] UART driver and early console.
- [ ] Secondary CPU boot mechanism.
- [ ] Minimal DTS with no Android-specific initramfs arguments.
- [ ] Kernel image/DTB packaging compatible with the actual bootloader.

**Exit condition:** repeatable kernel boot with console and stable timer; SMP verified separately.

## Gate 2 — root filesystem
- [ ] eMMC host controller identified and supported.
- [ ] Root filesystem mounts read-write.
- [ ] Basic USB support for logs and networking.
- [ ] RAM/reserved-memory layout verified; modem and SMEM regions respected.

**Exit condition:** userspace shell on device, with logs retrievable.

## Gate 3 — hardware basics
- [ ] SCX35L clocks and reset/power sequencing.
- [ ] GPIO, EIC and pinctrl.
- [ ] SC2723 ADI/PMIC and regulators.
- [ ] SDIO Wi-Fi and Bluetooth module identification.
- [ ] Touchscreen, keys and USB role/PHY.

**Exit condition:** stable input, power management baseline and network access.

## Gate 4 — graphical desktop/mobile UI
- [ ] Identify DISPC register IP and DSI host/PHY.
- [ ] Mainline DRM/KMS driver and exact panel timings/initialization.
- [ ] KTD2801 backlight and panel power/reset sequence.
- [ ] Mali-400 Lima integration with clocks, reset, IRQ and DMA/CMA.
- [ ] Mesa userspace and compositor tested within 1 GiB RAM.

**Exit condition:** stable native display with touch; 2D first, then 3D acceleration.

## Gate 5 — phone features
- [ ] Battery, charger and thermal sensors.
- [ ] Audio codec/DAI.
- [ ] Camera, GPS and sensors.
- [ ] Bluetooth, modem and telephony.
- [ ] Suspend/resume and deep sleep.

**Exit condition:** feature checklist with tested status, not merely enabled Kconfig symbols.

## Gate 6 — Cheip OS
- [ ] Plain postmarketOS/mainline image boots and updates.
- [ ] Device tree and kernel changes are reproducible.
- [ ] Cheip OS userspace/UI runs on the device.
- [ ] Document unsupported features and performance constraints.

**Rule:** no flashing until Gate 0 is complete. No claim of "bootable" until Gate 1 or 2 is actually demonstrated.
