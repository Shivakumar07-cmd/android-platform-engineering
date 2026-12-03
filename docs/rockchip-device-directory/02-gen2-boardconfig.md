---
title: RadxaRock5BGen2 BoardConfig Inheritance Chain
sidebar_position: 2
description: Line-by-line study of the RadxaRock5BGen2 BoardConfig inheritance chain, covering rk3588/BoardConfig.mk, Gen2 BoardConfig.mk, and common/BoardConfig.mk with NVMe boot and sensor flags.
---

# RadxaRock5BGen2 BoardConfig Inheritance Chain

This session walks the three-file BoardConfig chain for RadxaRock5BGen2 in bottom-up override order. Understanding this chain is critical for any Gen2 BoardConfig overrides.

## The Big Idea

A Radxa Rock5B Gen2 BoardConfig is built from **three files included in a specific order**:

1. **`rk3588/BoardConfig.mk`** — SoC defaults (133 lines)
2. **`RadxaRock5BGen2/BoardConfig.mk`** — Gen2 overrides (65 lines)
3. **`common/BoardConfig.mk`** — common defaults (455 lines), included **after** both

The order matters crucially. Gen2 files are included **before** common, so Gen2 values are seen first, and common can see and branch on them.

## The BoardConfig Inheritance Chain

```
rk3588/BoardConfig.mk
   |
   └─ RadxaRock5BGen2/BoardConfig.mk
          |
          └─ common/BoardConfig.mk
```

## rk3588/BoardConfig.mk (SoC defaults, lines 1-100)

- Lines 1-5: Apache license header
- Line 6: `CURRENT_SDK_VERSION := rk3588_ANDROID12.0_MID_V1.0`
- Lines 7-19: Target architecture: arm64, cortex-a76, armv8-a
- Lines 20-24: `PRODUCT_*` `?=` assignments — product defaults that Gen2 can override
- Line 25: `#PRODUCT_BOOT_DEVICE := fe2e0000.mmc` (commented out)
- Line 26: `#BOARD_AVB_ENABLE := true` (commented out)
- Line 27: `#PRODUCT_BOOT_DEVICE := fe2e0000.mmc` (commented out)
- Line 28: `PRODUCT_SDMMC_DEVICE := fe2c0000.mmc` (eMMC controller address)
- Lines 29-31: Target platform and DTS defaults
- Lines 51-53: Sensor flags — Gen2 will override several of these
- Line 54: `BOARD_USES_GENERIC_INVENSENSE := false`
- Line 55: `TARGET_BOARD_PLATFORM_PRODUCT := tablet`
- Lines 56-57: `ENABLE_CPUSETS := true`
- Lines 58-60: Google Services `?= false`

## RadxaRock5BGen2/BoardConfig.mk (Gen2 overrides, lines 16-65)

Key overrides from Gen2:

- **Line 16**: `include device/rockchip/rk3588/BoardConfig.mk` — pulls in SoC defaults
- **Line 17**: `BUILD_WITH_GO_OPT := false` **overrides** rk3588 line 101
- **Lines 19-21**: AB image disabled — Gen2 is non-A/B
  - `BOARD_USES_AB_IMAGE := false`
  - `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false`
- **Lines 23-25**: `BOARD_USES_SPI_NVME_BOOT := true` and `BOARD_USES_ROOT_PERMISSION := true`
  - Since `BOARD_USES_SPI_NVME_BOOT := true`, Gen2 **boots from NVMe**
  - `PRODUCT_BOOT_DEVICE := fe150000.pcie`
  - `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme`
- **Lines 27-33**: Sensor flags all `true` — Gen2 overrides rk3588 defaults
- **Lines 35-42**: HDMI and HDMI support
- **Lines 42-47**: 3G dongle and modem enable
- **Lines 49-52**: `PRODUCT_KERNEL_CONFIG` — the kernel config list
  - `PRODUCT_KERNEL_CONFIG := rockchip_defconfig android-11.config rock5b_gen2.config rtl8125.config bcm_sdio_wifi.config`
  - Line 55 `:=` replaces; line 56 `+=` appends `rtl8125.config bcm_sdio_wifi.config`
- **Lines 57-58**: Kernel DTS and DTB
  - `PRODUCT_KERNEL_DTS := rk3588-rock-5b-gen2`
  - `BOARD_BUILD_DTBO_IMAGE := false` (DTB in boot.img)
  - `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`
- **Lines 59-65**: Sensor and HDMI configuration
  - Sensors all `true`
  - `BOARD_HDMI_IN_SUPPORT := true`

## BoardConfig inheritance order matters

The include order is **critical**. Gen2 files are included **before** common, so Gen2 values are seen first, and common can see and branch on them.

If the order were reversed (common included first, then Gen2), several things would break:

1. **BUILD_WITH_GO_OPT**: common:93 `?= false` would be the initial value, but Gen2:17 `:= false` would still override it. However, the common:95-101 `ifeq` check would have already set the GO branch, and Gen2's `:55 :=` would lose the android-11.config that common already appended.

2. **Sensor flags**: common:373-383 defaults most to `?= false`. If common runs first, Gen2:35-39 `:= true` would override, but the common:95-101 `ifeq` would have already decided the wrong path.

3. **BOARD_HS_ETHERNET**: common:333 `?= false`. Gen2:65 `:= true` would override, but the include order matters for variable resolution.

The **critical trap**: Gen2's `BUILD_WITH_GO_OPT := false` at line 17 must be included **before** common/BoardConfig.mk is included. If the order were swapped so common is included first, the GO/non-GO kernel config branch would take the wrong path and the kernel config list would be incomplete.

## GEN2 FACTS (from this session)

- **Non-A/B device**: `BOARD_USES_AB_IMAGE := false`, `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false`
- **NVMe boot**: `BOARD_USES_SPI_NVME_BOOT := true`, `PRODUCT_BOOT_DEVICE := fe150000.pcie`, `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme` → **boots from NVMe**, not eMMC
- **Kernel DTS**: `rk3588-rock-5b-gen2`, DTSes: `rockchip_defconfig`, `android-11.config`, `rock5b_gen2.config`, `rtl8125.config`, `bcm_sdio_wifi.config`
- **DTB in boot.img**: No separate dtbo partition; `BOARD_BUILD_DTBO_IMAGE := false`, `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`
- **HDMI primary**: `BOARD_HDMI_IN_SUPPORT := true` activates `common/modules/hdmi_in.mk`
- **Sensors all `true`**: gravity, compass, AK8963-64, gyroscope, proximity, light
- **No GO**: `BUILD_WITH_GO_OPT := false`, so tablet (not GO) kernel config
- **AVB disabled**: `BOARD_AVB_ENABLE defaults to false` via common/BoardConfig.mk:58
- **RTL8125 2.5GbE**: `BOARD_HS_ETHERNET := true` overrides common `?= false`
- **android-11.config appears twice**: once from Gen2:55 `:=`, once appended from common:100

OPEN QUESTIONS

- Whether the exact mechanism by which PRODUCT_KERNEL_CONFIG ends up with android-11.config twice is intentional or a deduplication bug.
- Whether the exact mechanism by which BOARD_HS_ETHERNET beyond common/device.mk:114 is used; would need to check the RTL8125 driver setup.
- The exact mechanism by which BOARD_BOOTCONFIG and BOARD_KERNEL_CMDLINE are set from PRODUCT_BOOT_DEVICE = fe150000.pcie.

---

Next: Session 3 covers common/BoardConfig.mk (455 lines) and common/device.mk (1144 lines). These include the sensor defaults, 4G modem, camera, GPS, and the full GPIO defaults.
