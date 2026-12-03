---
title: Common Device.mk — Master Build Configuration
sidebar_position: 3
description: Complete line-by-line walkthrough of common/device.mk (1,144 lines) — the master build configuration for RadxaRock5BGen2, covering product selection, module inheritance, hardware feature flags, and Gen2-specific outcomes.
---

# Common Device.mk — Master Build Configuration

This page provides a complete line-by-line walkthrough of `common/device.mk` (1,144 lines), the master build configuration for the RadxaRock5BGen2 platform. It is included at `RadxaRock5BGen2.mk:26` via `$(call inherit-product, device/rockchip/common/device.mk)`.

This is the largest single file in the BSP and the primary entry point for platform-wide build configuration. It selects the product config ladder, inherits module `.mk` files, sets property overrides, and defines the package list copied into the system and vendor partitions.

---

## Why It Matters for Gen2

- **Product selection**: `TARGET_BOARD_PLATFORM_PRODUCT ?= tablet` and `BUILD_WITH_GO_OPT := false` force the normal tablet branch (`full_base.mk` + `Launcher3QuickStep`), not Go-optimized variants.
- **Non-A/B updates**: `BOARD_USES_AB_IMAGE := false` and `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false` make the entire A/B OTA infrastructure dead code; Gen2 updates via full OTA packages.
- **Kernel config**: `BOARD_BOOT_HEADER_VERSION = 2` gates out GKI; Gen2 uses kernel-5.10 built from source with DTB embedded in `boot.img`.
- **HDMI-in support**: `BOARD_HDMI_IN_SUPPORT := true` activates `hdmi_in.mk`, adding TV input HAL and live TV support.
- **4G modem**: `BOARD_HAS_RK_4G_MODEM := true` activates `4g_modem.mk`, adding RIL, radio HAL, and EM05 modem support.
- **No GMS**: `BUILD_WITH_GOOGLE_MARKET := false` means partner_gms inherit is skipped; Gen2 has no GMS packages.
- **No Widevine L1**: `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` means only clearkey DRM is active.
- **No memtrack**: `BOARD_MEMTRACK_SUPPORT` not set (defaults false) → memtrack HAL absent.
- **Thermal/vibrator**: Flags not set → HAL packages not added despite `.mk` inclusion.
- **Vendor defaults**: File includes `vendor/rockchip/common/BoardConfigVendor.mk` for vendor-wide defaults.

---

## Line-by-Line Walkthrough

### device.mk:1-15 — Apache License Header

Standard Rockchip Apache 2.0 license header. Compressed to one line in the output since it only appears at the top of the first assigned file.

---

### device.mk:16 — Vendor BoardConfig

```makefile
include vendor/rockchip/common/BoardConfigVendor.mk
```

Reaches outside `device/rockchip` into `vendor/rockchip/common/BoardConfigVendor.mk`. Sets vendor-wide defaults (`PRODUCT_HAVE_IPP`, `PRODUCT_HAVE_RKVPU`, `PRODUCT_HAVE_RKTOOLS`, `PRODUCT_HAVE_RKAPPS`, etc.) evaluated when `TARGET_BOARD_PLATFORM` contains `rk%`. Gen2 inherits these vendor defaults; they are not overridden later.

---

### device.mk:17-21 — GPU Platform Selection

```makefile
ifneq (,$(filter  mali-tDVx mali-G52 mali-G610, $(TARGET_BOARD_PLATFORM_GPU)))
    BOARD_VENDOR_GPU_PLATFORM := bifrost
endif
ifneq (,$(filter  mali-t860 mali-t760, $(TARGET_BOARD_PLATFORM_GPU)))
    BOARD_VENDOR_GPU_PLATFORM := midgard
endif
```

Selects GPU platform token (`bifrost` vs `midgard`) based on `TARGET_BOARD_PLATFORM_GPU`. Gen2 has `mali-G610` → `bifrost`. This token is consumed by `gralloc.device.mk` and graphics allocator/mapper packages (Gralloc 4.0 path).

---

### device.mk:22-31 — Arm64 Base Product

```makefile
ifeq ($(strip $(TARGET_ARCH)), arm64)
    $(call inherit-product, $(SRC_TARGET_DIR)/product/core_64_bit.mk)
endif
```

Arm64 base product selection. Gen2 is `arm64` → `core_64_bit.mk` inherited, providing arm64-optimized build foundations.

---

### device.mk:32-36 — AAPT Configuration

```makefile
PRODUCT_AAPT_CONFIG ?= normal large xlarge hdpi tvdpi xhdpi xxhdpi
PRODUCT_AAPT_PREF_CONFIG ?= xhdpi
```

AAPT configuration flags. The `?=` operator means these are set only if not already defined. Gen2 ends up with these defaults since no prior file overrides them.

---

### device.mk:37-42 — Prebuilt Kernel Copy

```makefile
ifdef TARGET_PREBUILT_KERNEL
# Copy kernel if exists
PRODUCT_COPY_FILES +=     $(TARGET_PREBUILT_KERNEL):kernel
endif
```

Conditional kernel copy. `TARGET_PREBUILT_KERNEL` is not set in Gen2 (kernel built from source via `TARGET_KERNEL_SOURCE`), so this block is effectively dead.

---

### device.mk:43-55 — Build-Wide Property Overrides

```makefile
PRODUCT_PROPERTY_OVERRIDES +=     ro.rksdk.version=ANDROID$(PLATFORM_VERSION)_RKR14
TARGET_SYSTEM_PROP += device/rockchip/common/build/rockchip/rksdk.prop
PRODUCT_VENDOR_PROPERTIES += ro.soc.manufacturer=Rockchip
```

Sets build-wide property overrides. `ro.rksdk.version` encodes Rockchip SDK version; `TARGET_SYSTEM_PROP` points to board-specific property file; `ro.soc.manufacturer` set to Rockchip as vendor property.

---

### device.mk:56-62 — Filesystem Tools and HIDL Service Manager

```makefile
PRODUCT_PACKAGES +=     fsck.f2fs     mkfs.f2fs     fsck_f2fs
PRODUCT_PACKAGES +=     vndservicemanager
```

Unconditionally included: `fsck.f2fs`, `mkfs.f2fs`, `fsck_f2fs` (F2FS filesystem tools), and `vndservicemanager` (HIDL service manager).

---

### device.mk:63-69 — Core Module Inheritance

```makefile
$(call inherit-product, device/rockchip/common/modules/preinstall.mk)
$(call inherit-product, device/rockchip/common/modules/optimize.mk)
$(call inherit-product, device/rockchip/common/modules/build_dm.mk)
```

Inherits three module files: `preinstall` (pre-installed/bundled apps), `optimize` (compilation speed settings), `build_dm` (dex metadata handling). All unconditionally inherited for Gen2.

---

### device.mk:70-73 — Small Utility Packages

```makefile
PRODUCT_PACKAGES +=     ExactCalculator     wakeup-alarmalign-whitelist.xml
```

Small utility packages included unconditionally; minimal functional impact on Gen2.

---

## Base Product Selection Ladder (device.mk:67-92)

This is the critical if/else chain selecting the base product configuration:

```makefile
ifeq ($(strip $(TARGET_BOARD_PLATFORM_PRODUCT)), atv)
  $(call inherit-product, device/google/atv/products/atv_base.mk)
  ...
else ifeq ($(strip $(TARGET_BOARD_PLATFORM_PRODUCT)), box)
  $(call inherit-product, device/rockchip/common/tv/tv_base.mk)
else ifeq ($(strip $(TARGET_BOARD_PLATFORM_PRODUCT)), car)
  $(call inherit-product, device/rockchip/common/car/car.mk)
else ifeq ($(strip $(BUILD_WITH_GO_OPT))|$(strip $(TARGET_ARCH)) ,true|arm)
  # For arm Go tablet
  $(call inherit-product, $(SRC_TARGET_DIR)/product/generic_no_telephony.mk)
  ...Go-optimized packages...
else ifeq ($(strip $(BUILD_WITH_GO_OPT))|$(strip $(TARGET_ARCH)) ,true|arm64)
  # For arm64 Go tablet
  $(call inherit-product, $(SRC_TARGET_DIR)/product/full_base.mk)
  PRODUCT_PACKAGES += Launcher3QuickStepGo
else
  # Normal tablet, add QuickStep for normal product only.
  $(call inherit-product, $(SRC_TARGET_DIR)/product/full_base.mk)
  PRODUCT_PACKAGES += Launcher3QuickStep
endif
```

**Gen2 path**: `TARGET_BOARD_PLATFORM_PRODUCT=tablet` (not atv/box/car), `BUILD_WITH_GO_OPT=false`, `TARGET_ARCH=arm64`.

- First three ifeq branches don't match (product is "tablet", not "atv"/"box"/"car").
- Go-if branches check `$(BUILD_WITH_GO_OPT)|$(TARGET_ARCH)` → expands to "false|arm64", does NOT equal "true|arm64" → skipped.
- **Final else branch taken**: `full_base.mk` + `Launcher3QuickStep`.

---

## Module Inheritance Chain (device.mk:93-223)

After the base product selection, device.mk inherits a series of module files:

```makefile
# PCBA, Optee, TEE, Sepolicy, TWRP
$(call inherit-product, device/rockchip/common/modules/pcba.mk)
$(call inherit-product, device/rockchip/common/modules/optee.mk)
$(call inherit-product, hardware/rockchip/keymaster4/wait_for_tee/wait_for_tee.mk)
$(call inherit-product, device/rockchip/common/modules/sepolicy.mk)
$(call inherit-product, device/rockchip/common/modules/twrp.mk)

# GMS, Media, Android Go, AVB
$(call inherit-product, device/rockchip/common/modules/gms.mk)
$(call inherit-product, device/rockchip/common/modules/mediacodec.mk)
$(call inherit-product, device/rockchip/common/modules/android_go.mk)
$(call inherit-product, device/rockchip/common/modules/avb.mk)
```

**Gen2 specifics**:
- **pcba.mk**: Unconditionally inherited (PCBA test config)
- **HDMI-IN**: `BOARD_HDMI_IN_SUPPORT := true` → `hdmi_in.mk` activated (TV input HAL, live TV permission)
- **Screen orientation**: `SF_PRIMARY_DISPLAY_ORIENTATION = 0` → no rotation property override
- **Module chain**: pcba, optee, keymaster4/tee, sepolicy, twrp, gms, mediacodec, android_go, avb
- Each module conditionally active based on BoardConfig flags

---

## PCBA, HDMI-IN, Screen Orientation (device.mk:95-121)

```makefile
$(call inherit-product, device/rockchip/common/modules/pcba.mk)
# PCBA test config, unconditionally inherited

ifeq ($(strip $(BOARD_HDMI_IN_SUPPORT)), true)
    $(call inherit-product, device/rockchip/common/modules/hdmi_in.mk)
endif
```

**Gen2**: `BOARD_HDMI_IN_SUPPORT := true` → `hdmi_in.mk` **IS activated**. Adds:
- TV input HAL packages (`rockchip.hardware.tv.input@1.0-service`, `rockchip.hardware.tv.input@1.0-impl`, `tv_input.rockchip`)
- Live TV permission (`android.software.live_tv.xml`)
- Framework manifest entries

**Screen orientation**: `SF_PRIMARY_DISPLAY_ORIENTATION = 0` (from rk3588/BoardConfig.mk:31) → no orientation property override.

---

## Keymaps, Graphic Policy, WiFi Configs (device.mk:122-137)

Multiple `PRODUCT_COPY_FILES` blocks copying:
- Keylayout files (.kl)
- Graphic profiles.conf
- WiFi overlay configs (bcmdhd, realtek, ssv6xxx)
- wpa_config.txt

Gen2 inherits all since none are gated by conditional flags evaluating false for Broadcom/ap6xxx.

---

## Bluetooth and WiFi Firmwares (device.mk:138-153)

**Gen2**: `BOARD_CONNECTIVITY_VENDOR := Broadcom`. The filter at device.mk:174 checks if vendor is one of MediaTek_mt7601, MediaTek, RealTek, Espressif. **Broadcom is NOT in that list** → filter returns empty → `ifeq ,` compares two empty strings (TRUE) → body **SKIPPED**.

Realtek and ssv6xxx firmwares NOT included. `bcmdhd` overlays (Broadcom-specific) ARE included via separate unconditional block.

---

## WiFi Packages (device.mk:154-162)

Unconditionally includes: `iperf`, `libiconv`, `libwpa_client`, `hostapd`, `wificond`, `wifilogd`, `wpa_supplicant`, `wpa_cli`, `wpa_supplicant.conf`, `dhcpcd.conf`, `libwifi-hal-package`.

---

## Connectivity Vendor Filter and init.rc (device.mk:163-172)

```makefile
ifeq ($(filter MediaTek_mt7601 MediaTek RealTek Espressif, $(strip $(BOARD_CONNECTIVITY_Vendor))), )
PRODUCT_COPY_FILES +=     $(LOCAL_PATH)/init.connectivity.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.connectivity.rc
endif
```

**Gen2**: `BOARD_CONNECTIVITY_Vendor := Broadcom` → filter returns empty → `ifeq ,` with two empty strings is TRUE → body **SKIPPED**. `init.connectivity.rc` NOT copied for Gen2.

---

## Audio Configuration (device.mk:173-311)

### Multi-audio / default audio policy (device.mk:173-183)

```makefile
ifeq ($(strip $(BOARD_SUPPORT_MULTIAUDIO)), true)
    ...multi-audio...
else
    ifeq ($(TARGET_BOARD_PLATFORM_PRODUCT), car)
        ...car audio...
    else
        PRODUCT_COPY_FILES +=             $(LOCAL_PATH)/audio_policy_configuration.xml:$(TARGET_COPY_OUT_VENDOR)/etc/audio_policy_configuration.xml
    endif
endif
```

**Gen2**: `BOARD_SUPPORT_MULTIAUDIO` not true → else branch → product is "tablet" (not car) → default `audio_policy_configuration.xml` copied to `vendor/etc/`.

---

### Audio Policy Configs (device.mk:184-195)

Unconditionally copies default audio policy configs (volume tables, A2DP, r_submix, usb, audio_effects).

---

### fstab and Boot Header (device.mk:196-222)

```makefile
# Copies fstab.rk30board to vendor and ramdisk
# fstab header V3 copy conditioned on BOARD_BOOT_HEADER_VERSION >= 3
```

**Gen2**: `BOARD_BOOT_HEADER_VERSION = 2` → V3 fstab copy **SKIPPED**. Only first fstab copy (to vendor) and ramdisk copy active.

---

### Audio JNI Packages (device.mk:218-222)

```makefile
libsrec_jni and libwebrtc_audio_coding
```

Included unconditionally for Gen2.

---

## Sensor/Hardware Feature Permissions (device.mk:223-269)

Series of `ifeq`/`ifndef` blocks copying hardware feature permission XMLs, each gated by `BOARD_*_SUPPORT` flag.

**Gen2 outcomes**:
- `BOARD_NFC_SUPPORT := false` → `android.hardware.nfc.xml` NOT included
- `BOARD_HAVE_GPS := false` → GPS XML NOT included
- `BOARD_COMPASS_SENSOR_SUPPORT := false` → compass XML NOT included
- `BOARD_WIFI_SUPPORT := true` → `android.hardware.wifi.xml` AND variants included
- Remaining sensors (compass, proximity, light, opengles.aep) → false/unset → excluded

---

## USB/VR/Laptop Hardware IDs (device.mk:270-280)

Based on `TARGET_BOARD_PLATFORM_PRODUCT` and flags. Gen2 = tablet → VR and laptop paths skipped. `ifndef BUILD_WITH_GO_OPT` (false for Gen2) → `tablet_core_hardware.xml` IS included.

---

## Live Wallpapers, Health, Filesystems (device.mk:281-294)

Unconditionally includes:
- Live wallpapers: NoiseField, PhaseBeam, `librs_jni`, `libjni_pinyinime`
- Health: `android.hardware.health@2.1-service` and `@2.1-impl`
- Filesystem tools: `mke2fs`, `e2fsck`, `tune2fs`, `resize2fs`
- Audio libs: `libasound`, `alsa.default`, `acoustics.default`, `libtinyalsa`, `tinymix`, `tinyplay`, `tinycap`, `tinypcminfo`

---

## ALSA Lib/Utils (device.mk:269-273)

```makefile
$(call inherit-product-if-exists, external/alsa-lib/copy.mk)
$(call inherit-product-if-exists, external/alsa-utils/copy.mk)
```

Included via if-exists (typically exist in AOSP source tree).

---

## Bluetooth Configuration (device.mk:274-301)

```makefile
ifeq ($(strip $(BOARD_HAVE_BLUETOOTH)),true)
    PRODUCT_PROPERTY_OVERRIDES += ro.rk.bt_enable=true
else
    PRODUCT_PROPERTY_OVERRIDES += ro.rk.bt_enable=false
endif
```

Gen2: `BOARD_HAVE_BLUETOOTH ?= true` → `ro.rk.bt_enable=true` (confirmed in build.prop).

`MT6622_BT_SUPPORT` and `BLUETOOTH_USE_BPLUS` not set for Gen2 → chip properties not added.

---

## Flash, HDMI, WiFi Chip Properties (device.mk:302-323)

- `BOARD_HAVE_FLASH ?= true` → `ro.rk.flash_enable=true` (confirmed)
- `MT7601U_WIFI_SUPPORT` not set for Gen2
- `BOARD_SUPPORT_HDMI ?= true` → `ro.rk.hdmi_enable=true` (confirmed)

---

## Tags, UMS, CDROM (device.mk:324-330)

- `PRODUCT_TAGS += dalvik.gc.type-precise`
- `BUILD_WITH_UMS` / `BUILD_WITH_CDROM` not set → `ro.factory.hasUMS=false`, `ro.factory.without_battery=false`

---

## Sensor HAL Packages (device.mk:331-339)

Gen2 (`tablet`, not atv/box) → sensor HAL packages ARE included:
- `android.hardware.sensors@1.0-service`, `@1.0-impl`, `sensors.rk30board`

---

## Thermal and Vibrator HAL (device.mk:340-348)

```makefile
$(call inherit-product, device/rockchip/common/modules/thermal.mk)
$(call inherit-product, device/rockchip/common/modules/vibrator.mk)
```

Both inherited unconditionally, BUT internal `ifeq` checks `BOARD_ROCKCHIP_THERMAL` and `BOARD_ROCKCHIP_VIBRATOR`. **Gen2: neither flag set** (defaults false) → HAL packages NOT added to `PRODUCT_PACKAGES`. Files processed but content gated off.

---

## Media DRM and USB Controller (device.mk:349-351)

```makefile
$(call inherit-product, device/rockchip/common/modules/media_drm.mk)
$(call inherit-product, device/rockchip/common/modules/usb.mk)
```

- `media_drm.mk`: Sets `drm.service.enabled=true`. `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` → Widevine L1 TA block skipped, only clearkey DRM active.
- `usb.mk`: Adds `rockchip_udc_detector` and `recovery_udc_detector` unconditionally.

---

## GKI Modules (device.mk:352-354)

```makefile
$(call inherit-product, device/rockchip/common/modules/gki_common.mk)
```

Internal `ifeq` checks `BOARD_BOOT_HEADER_VERSION >= 4`. **Gen2: version = 2** → **entire GKI block SKIPPED**. No GKI settings applied. Kernel builds normally from source (`TARGET_KERNEL_SOURCE := kernel-5.10`), DTB included in `boot.img` via `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`.

---

## Power, AKMD, Light AIDL (device.mk:355-369)

- Power: `android.hardware.power`, `android.hardware.power-service.rockchip`
- `akmd` (AKM8961 magnetometer driver)
- Lights: `android.hardware.lights`, `android.hardware.lights-service.rockchip` (conditional: if `!= atv`). **Gen2 (tablet) → lights packages INCLUDED**.

---

## Gralloc 4.0 (device.mk:370-382)

```makefile
TARGET_RK_GRALLOC_VERSION := 4 (rk3588/BoardConfig.mk:37)
```

**Gen2 takes Gralloc 4.0 path**:
- Packages: `arm.graphics-V1-ndk_platform.so`, `android.hardware.graphics.allocator@4.0-impl-bifrost`, `android.hardware.graphics.mapper@4.0-impl-bifrost`, `android.hardware.graphics.allocator@4.0-service`
- `vendor_gpu_platform` token = `bifrost` (from Mali-G610 GPU)
- `DEVICE_MANIFEST_FILE` gains `@4.0` allocator and mapper XMLs

If `TARGET_RK_GRALLOC_VERSION != 4`: @2.1 path taken (NOT for Gen2).

---

## Gralloc/Mapper Manifests (device.mk:383-408)

Gen2 takes @4.0 manifest path (`TARGET_RK_GRALLOC_VERSION = 4`).

---

## VNDK-SP Packages (device.mk:409-422)

Large list of vndk-sp packages unconditionally included (appears twice in file at lines 409-422 and 833-857, same effect).

---

## IEP Build Flag (device.mk:423-431)

```makefile
Gen2: TARGET_BOARD_PLATFORM := rk3588 NOT in filter list
```

Therefore `BUILD_IEP := true` and `libiep` IS included.

---

## Charger, Healthd, Platform Properties (device.mk:432-449)

- Charger: `charger`, `charger_res_images` unconditionally included
- Healthd: `ro.enable_boot_charger_mode=0` set
- Platform: `ro.board.platform := rk3588`, `ro.target.product := tablet`
- `PRODUCT_CHARACTERISTICS := tablet` → affects zram, RAM optimization, tablet-specific behaviors

---

## Audio Packages (device.mk:450-468)

Unconditionally includes: `audio_policy`, `audio.primary`, `audio.alsa_usb`, `a2dp`, `r_submix`, `usb.default`, `libaudioroute`, `libanr`.

---

## Zmodem, libstdc++.vendor (device.mk:502-513)

- `io`, `sz`, `sz` packages: only userdebug/eng builds
- `libstdc++.vendor`: unconditionally included (confirmed in PRODUCT_PACKAGES)

---

## Bluetooth/HDMI/Flash Properties (device.mk:514-528)

Properties (with some duplication in file):
- `ro.rk.bt_enable=true`
- `ro.rk.flash_enable=true`
- `ro.rk.hdmi_enable=true`

All confirmed in build.prop.

---

## WiFi Chip Property (device.mk:529-538)

`MT7601U_WIFI_SUPPORT` not set for Gen2.

---

## UMS/CDROM (device.mk:542-571)

`BUILD_WITH_UMS` and `BUILD_WITH_CDROM` not set → `ro.factory.hasUMS=false`, `ro.factory.without_battery=false`.

---

## drmService (device.mk:572-578)

```makefile
ifeq ($(strip $(BUILD_WITH_DRMSERVICE)),true)
    PRODUCT_PACKAGES += rockchip.drmservice
endif
```

`BUILD_WITH_DRMSERVICE := true` (common/BoardConfig.mk:373) → `rockchip.drmservice` INCLUDED (confirmed in build.prop).

---

## GPS Factory Property (device.mk:579-582)

`BOARD_HAS_GPS := false` → `ro.factory.hasGPS=false` (confirmed).

---

## Ethernet Settings (device.mk:583-596)

```makefile
ifeq ($(strip $(BOARD_HS_ETHERNET)),true)
    PRODUCT_PROPERTY_OVERRIDES += ro.rk.ethernet_settings=true
endif
```

Gen2: `BOARD_HS_ETHERNET := true` → `ro.rk.ethernet_settings=true` (confirmed).

---

## NTFS Support (device.mk:597-612)

```makefile
ifeq ($(strip $(BOARD_IS_SUPPORT_NTFS)),true)
    ro.factory.storage_suppntfs=true
    PRODUCT_PACKAGES += ntfs-3g ntfsfix mkntfs
else
    ro.factory.storage_suppntfs=false
endif
```

Gen2: `BOARD_IS_SUPPORT_NTFS ?= true` → `ro.factory.storage_suppntfs=true` set, `ntfs-3g`, `ntfsfix`, `mkntfs` included. (Confirmed in build.prop).

---

## Build Without Battery (device.mk:613-623)

`BUILD_WITHOUT_BATTERY` not set → `ro.factory.without_battery=false` (confirmed).

---

## USB Accessory (device.mk:624-626)

`com.android.future.usb.accessory` unconditionally included.

---

## Recovery UI (device.mk:627-636)

`#PRODUCT_PACKAGES += librecovery_ui_$(TARGET_PRODUCT)` — commented out, NOT included.

---

## Boot Read-Ahead (device.mk:637-642)

`BOARD_BOOT_READAHEAD` not set → skipped.

---

## Commit ID Copy (device.mk:639-642)

`BOARD_RECORD_COMMIT_ID := false` (common/BoardConfig.mk:336) → skipped.

---

## NFC Configuration (device.mk:643-660)

```makefile
ifeq ($(strip $(BOARD_CONNECTIVITY_MODULE)), ap6xxx_nfc)
    ...NFC packages...
endif
```

Gen2: `BOARD_CONNECTIVITY_MODULE := ap6xxx` (not `ap6xxx_nfc`) → entire NFC block **SKIPPED**. No NFC packages, no firmware copies. Aligns with `BOARD_NFC_SUPPORT := false`.

---

## Bluetooth HAL and Vendor Variants (device.mk:662-691)

- Bluetooth HAL (`@1.0-impl`, `@1.0-service`, `@1.0-service.rc`, `libbt-vendor`) unconditionally included
- Realtek (`BOARD_HAVE_BLUETOOTH_RTK`) and AIC (`BOARD_HAVE_BLUETOOTH_AIC`) branches SKIPPED (flags not set)

---

## Screenoff Time (device.mk:692-680)

Gen2 (tablet): else branch sets `ro.rk.screenoff_time=60000` (60 seconds). Confirmed in build.prop. **Duplicate block** exists at device.mk:702-704.

---

## Incrementalfs, PlayReady, Vendor Device (device.mk:705-697)

- Incrementalfs: `if-exists` → silently skipped if absent
- PlayReady: not applicable (no vendor file)
- `vendor/rockchip/common/device-vendor.mk` included if exists (exists for Gen2)

---

## Remote Control / Skipverify (device.mk:698-724)

`BOARD_HAS_REMOTECONTROL` and `BUILD_WITH_SKIPVERIFY` not set → remote control disabled, skipverify not enabled.

---

## rktoolbox (device.mk:725-736)

```makefile
ifneq ($(filter atv box, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
    ...
    $(call inherit-product-if-exists, external/rktoolbox/rktoolbox.mk)
endif
```

Gen2 (tablet): filter returns empty → `ifneg` FALSE → body SKIPPED. `rktoolbox.mk` NOT included.

---

## HDMI CEC (device.mk:737-755)

`BOARD_SHOW_HDMI_SETTING := true`, CEC packages added, `ro.hdmi.device_type=4`, `ro.vendor.hdmi_settings=true` (confirmed in build.prop). Gating mechanism unusual (commented `#ifndef` at 739, actual `#ifndef/#endif` elsewhere).

---

## HDMI Settings and Resolution White (device.mk:756-765)

`BOARD_SHOW_HDMI_SETTING := true` (duplicate set at 740 and 756). `USE_PRODUCT_RESOLUTION_WHITE` checks for product-specific `resolution_white.xml`; for Gen2, default path taken.

---

## Output Manager, Hwui, RRO (device.mk:766-776)

- `rockrock.hardware.outputmanager@1.0-impl` and `@1.0-service` included
- `PRODUCT_PACKAGES += hw_output.default`
- `ro.hardware.egl`, hwcomposer packages, `rockchip.software.display.xml` copy
- `PRODUCT_ENFORCE_RRO_TARGETS := framework-res` (Gen2 = tablet → RRO enforcement ACTIVE)

---

## Box/ATV Low Memory (device.mk:777-784)

Only for atv/box products. Gen2 (tablet) → skipped.

---

## Hwui Properties (device.mk:785-798)

`ro.rk.screenshot_enable=true`, `ro.rk.hdmi_enable=true`, `sys.status.hidebar_enable=false` (all confirmed).

---

## Flash IMG Enable (device.mk:790-798)

Only for box product. Gen2 (tablet) → `BOARD_FLASH_IMG_ENABLE := false`, `ro.flash_img.enable = false` (confirmed).

---

## Boot/Shutdown Animation, Boot Video (device.mk:799-809)

Conditional flags not set for Gen2 → skipped.

---

## PMS Multi-Thread Scan (device.mk:810-814)

`ro.pms.multithreadscan=true` (confirmed in build.prop).

---

## Hwui Properties (device.mk:815-821)

`ro.rk.screenshot_enable=true`, `ro.rk.hdmi_enable=true`, `sys.status.hidebar_enable=false` (all confirmed).

---

## Treble and Compatibility Override (device.mk:822-824)

`PRODUCT_FULL_TREBLE_OVERRIDE := true` (set earlier at 822). `#PRODUCT_COMPATIBILITY_MATRIX_LEVEL_OVERRIDE := 27` commented out.

---

## RRO Targets (device.mk:825-830)

Filter checks for atv/box. Gen2 (tablet) → `PRODUCT_ENFORCE_RRO_TARGETS := framework-res` (else branch).

---

## VNDK-SP Packages (device.mk:831-857)

Repeat of earlier list (lines 409-422). Appears twice, same effect — Gen2 gets all vndk-sp packages.

---

## Target-Product-Specific Configs (device.mk:858-890)

```makefile
if box: ...
if atv: ...
if tablet (else): SoundRecorder, Music, WallpaperPicker (if not BUILD_WITH_GOOGLE_GMS_EXPRESS),
    InProcessNetworkStack, com.android.tethering.inprocess (if not BUILD_WITH_GOOGLE_MARKET),
    $(call inherit-product, device/rockchip/common/modules/rockchip_apps.mk)
```

**Gen2 (tablet)**:
- SoundRecorder, Music, WallpaperPicker included (BUILD_WITH_GOOGLE_GMS_EXPRESS = false)
- `BUILD_WITH_GOOGLE_MARKET := false` → InProcessNetworkStack and tethering.inprocess added
- `rockchip_apps.mk` inherited for tablet app list

---

## Rockchip Apps and GMS Conditional (device.mk:880-897)

```makefile
$(call inherit-product, device/rockchip/common/modules/rockchip_apps.mk)
```

`ifneq` at 883 checks `BUILD_WITH_GOOGLE_MARKET` (false) → InProcessNetworkStack and tethering.inprocess added. Car exclusion → GMS-excluded paths taken.

---

## Custom Audio Policy (device.mk:891-897)

`USE_CUSTOM_AUDIO_POLICY := 1` and `libaudiopolicymanagercustom` ONLY for atv/box. Gen2 (tablet) → NOT included.

---

## Zram Enable (device.mk:898-902)

```makefile
PRODUCT_PROPERTY_OVERRIDES += persist.sys.zram_enabled=1
```

Confirmed in build.prop.

---

## ADB Device Identification (device.mk:903-913)

`io` package and zmodem tools (`rz`, `sz`) only for userdebug/eng builds. Gen2 userbuild → NOT included. `libstdc++.vendor` already documented.

---

## XML Audio Policy, DRM, A/B OTA (device.mk:915-920)

- `USE_XML_AUDIO_POLICY_CONF := 1`
- `BOARD_USE_DRM := true` → `modetest` INCLUDED
- `BOARD_USES_AB_IMAGE := false` → entire A/B OTA block **SKIPPED**
- `BOARD_USB_ALLOW_DEFAULT_MTP` not set → `ro.usb.default_mtp` not added

---

## A/B OTA Deep Dive (device.mk:922-998)

**Gen2**: `BOARD_USES_AB_IMAGE := false` → **entire A/B OTA infrastructure DEAD CODE**:
- `update_engine`, `update_verifier`, `vbmeta`, `system_ext`, `vendor_dlkm`, `odm_dlkm`, `trust`, `resource`, `vendor_boot`, etc. — all dead code
- `AB_OTA_PARTITIONS` not set to A/B default list
- A/B packages (`bootctrl`, `update_engine`, etc.) not included

### Virtual A/B OTA (device.mk:949-960)

```makefile
ifeq ($(strip $(BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE)), true)
    ifeq ($(BOARD_BOOT_HEADER_VERSION) >= 3, ...)
        $(call inherit-product, .../virtual_ab_ota/compression.mk)
    else
        $(call inherit-product, .../virtual_ab_ota.mk)
    endif
else
    $(call inherit-product, .../virtual_ab_ota.mk)
endif
```

Gen2: `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false` → entire virtual A/B block SKIPPED.

### Virtual A/B Retrofit (device.mk:961-978)

`BOARD_USES_VIRTUAL_AB_RETROFIT` not set → SKIPPED.

### Remaining A/B Configs (device.mk:979-998)

All A/B infrastructure dead; lines not evaluated for Gen2.

---

## otapreopt_script and A/B Postinstall (device.mk:1007-1016)

```makefile
PRODUCT_PACKAGES += otapreopt_script
AB_OTA_POSTINSTALL_CONFIG += ... (gated by BOARD_USES_AB_IMAGE)
```

These lines appear **outside** the `BOARD_USES_AB_IMAGE` ifeq block. `otapreopt_script` IS included in PRODUCT_PACKAGES for Gen2. `AB_OTA_POSTINSTALL_CONFIG` variables set but no operational effect (non-A/B device).

---

## UiMode Config, AudioSetting (device.mk:1017-1034)

- `package_uimode_config.xml` copied unconditionally
- `rockchip.hardware.rkaudiosetting@1.0-service`, `@1.0-impl`, binary included unconditionally

---

## Flash IMG, PCIE Info (device.mk:1035-1064)

Repeated sections:
- Flash IMG: Gen2 → `BOARD_FLASH_IMG_ENABLE := false`, `ro.flash_img.enable = false`
- PCIE info read script repeated

---

## TV Low Memopt (device.mk:1065-1070)

`BOARD_TV_LOW_MEMOPT` not true for Gen2 (tablet) → `tv_low_ram_device.mk` skipped.

---

## BT Config for AP BT (device.mk:1071-1084)

Conditional on `PRODUCT_KERNEL_DTS`. Gen2 has `rk3588-rock-5b-gen2` → no vehicle DTS match → generic `bt_vendor.conf` copied.

---

## Camera Support (device.mk:1085-1089)

```makefile
ifeq ($(BOARD_CAMERA_SUPPORT),true)
    $(call inherit-product, device/rockchip/common/modules/camera.mk)
endif
```

Gen2: `BOARD_CAMERA_SUPPORT := true` (rk3588/BoardConfig.mk:96) → `camera.mk` inherited. Triggers camera module walk.

---

## Rockchip VINTF Manifests (device.mk:1090-1092)

```makefile
$(call inherit-product, device/rockchip/common/manifests/frameworks/vintf.mk)
```

Unconditionally included. Adds framework compatibility matrix entries for Rockchip proprietary HALs (rockit.hw, neuralnetworks, outputmanager, hdmi) to `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE`.

---

## Memtrack Support (device.mk:1093-1096)

```makefile
ifeq ($(BOARD_MEMTRACK_SUPPORT),true)
    $(call inherit-product, device/rockchip/common/modules/memtrack.mk)
endif
```

Gen2 does NOT set `BOARD_MEMTRACK_SUPPORT` (defaults false) → `memtrack.mk` NOT inherited. Memtrack HAL and manifest absent.

---

## PQ and IEP Libs (device.mk:1097-1108)

```makefile
ifeq ($(strip $(BOARD_HDMI_IN_SUPPORT))|$(strip $(BOARD_USES_LIBPQ)) ,true|true)
    PRODUCT_PACKAGES += libpq libiep
    PRODUCT_PROPERTY_OVERRIDES += vendor.gralloc.no_afbc_for_fb_target_layer=1
endif
```

Gen2: `BOARD_HDMI_IN_SUPPORT := true` → **IS ACTIVATED**. `libpq` and `libiep` included, AFBC property set. Triggered by HDMI-in flag even on tablet.

---

## Remaining Modules (device.mk:1109-1144)

- `libbaseparameter`: unconditionally included
- Display settings XML: `USE_PRODUCT_DISPLAY_SETTINGS` checks for device-specific file; Gen2 uses `LOCAL_PATH/display_settings.xml` (else branch)
- `libmpimmz` for rknn: unconditionally included (rk3588 platform)
- Prebuild camera tools (userdebug/eng only) / rkaiq tools: only userdebug/eng
- `parted` binary and `librockchipxxx`: unconditionally included

---

## GEN2 FACTS (from this session)

### Product & Architecture
- **Base product**: `full_base.mk` + `Launcher3QuickStep` (normal tablet branch)
- **Architecture**: arm64, `core_64_bit.mk` inherited
- **No A/B**: `BOARD_USES_AB_IMAGE := false`, virtual A/B also disabled → full OTA only
- **Kernel**: `kernel-5.10` built from source, header v2, DTB in `boot.img`
- **GKI**: Gated out (`BOARD_BOOT_HEADER_VERSION = 2`)

### Hardware Features
- **HDMI-in**: Enabled (`BOARD_HDMI_IN_SUPPORT := true`) → `hdmi_in.mk` activated
- **HDMI CEC**: Active, `ro.hdmi.device_type=4`, `ro.vendor.hdmi_settings=true`
- **HDMI display**: `ro.rk.hdmi_enable=true`
- **Ethernet**: `BOARD_HS_ETHERNET := true` → `ro.rk.ethernet_settings=true` (RTL8125 2.5GbE)
- **4G modem**: `BOARD_HAS_RK_4G_MODem := true` → `4g_modem.mk` activated (RIL, radio HAL, EM05)
- **WiFi/BT**: Broadcom `ap6xxx`, `ro.rk.bt_enable=true`
- **No NFC**: `BOARD_NFC_SUPPORT := false`
- **No GPS**: `BOARD_HAS_GPS := false`
- **Sensors**: Gravity true, compass/gyro/proximity/light all false/unset (excluded)
- **Thermal/vibrator**: Flags not set → HAL packages absent
- **Widevine**: `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` → clearkey only
- **No GMS**: `BUILD_WITH_GOOGLE_MARKET := false`
- **No memtrack**: `BOARD_MEMTRACK_SUPPORT` not set
- **No thermal/vibrator HAL**: Flags not set
- **NTFS**: `BOARD_IS_SUPPORT_NTFS ?= true` → `ntfs-3g`, `ntfsfix`, `mkntfs` included
- **No battery**: `ro.factory.without_battery=false`
- **Gralloc 4.0**: `TARGET_RK_GRALLOC_VERSION := 4` → bifrost GPU
- **IEP**: `BUILD_IEP := true` → `libiep` included
- **PQ/IEP libs**: Activated via HDMI-in → `libpq`, `libiep` included
- **Zram**: `persist.sys.zram_enabled=1`
- **Screen off**: `ro.rk.screenoff_time=60000` (60s)
- **Ethernet settings**: `ro.rk.ethernet_settings=true`
- **Flash enable**: `ro.rk.flash_enable=true`
- **HDMI enable**: `ro.rk.hdmi_enable=true`
- **Screen off time**: `ro.rk.screenoff_time=60000`
- **Screenshot**: `ro.rk.screenshot_enable=true`
- **Multithread PMS**: `ro.pms.multithreadscan=true`
- **Zram**: `persist.sys.zram_enabled=1`
- **modetest**: `BOARD_USE_DRM := true` → included

### A/B OTA
- **Fully disabled**: `BOARD_USES_AB_IMAGE := false`, `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false`
- A/B infrastructure dead code (update_engine, bootctrl, vbmeta, etc.)
- `otapreopt_script` still included (outside A/B block)

### Build Props Confirmed
- `ro.board.platform=rk3588`
- `ro.target.product=tablet`
- `ro.rk.bt_enable=true`
- `ro.rk.ethernet_settings=true`
- `ro.rk.flash_enable=true`
- `ro.rk.hdmi_enable=true`
- `ro.rk.screenoff_time=60000`
- `ro.rk.screenshot_enable=true`
- `persist.sys.zram_enabled=1`
- `ro.factory.hasUMS=false`
- `ro.factory.hasGPS=false`
- `ro.vendor.hdmi_settings=true`
- `ro.vendor.mpp_buf_type=1`

---

## OPEN QUESTIONS

1. **android-11.config duplication**: Exact mechanism by which PRODUCT_KERNEL_CONFIG ends up with `android-11.config` twice — intentional or deduplication bug?

2. **BOARD_HS_ETHERNET usage**: Exact mechanism beyond common/device.mk:114 — need to check RTL8125 driver setup.

3. **BOARD_BOOTCONFIG/BOARD_KERNEL_CMDLINE from PRODUCT_BOOT_DEVICE**: Exact mechanism by which these are set from `PRODUCT_BOOT_DEVICE = fe150000.pcie`.

4. **NTFS packages**: Build.prop shows `ro.factory.storage_suppntfs=true` but are `ntfs-3g`, `ntfsfix`, `mkntfs` actually in PRODUCT_PACKAGES?

5. **Duplicate blocks**: Several property overrides appear twice in device.mk (screenoff_time, hwui properties, VNDK-sp, audio libs, A/B OTA). Is this intentional or copy-paste artifact?

6. **PRODUCT_KERNEL_CONFIG duplication**: `android-11.config` appears twice — once from Gen2:55 `:=`, once appended from common:100. Is the build system handling this correctly?

7. **Virtual A/B compression**: BOARD_BOOT_HEADER_VERSION = 2 fails >= 3 check, but outer ifeq on VIRTUAL_AB_ENABLE being false means block never entered. What if header version were >= 3?

---

Next: Session 4 covers common/BoardConfig.mk (455 lines) — the platform-wide hardware defaults, AVB, partition layout, sensor defaults, 4G modem, and more.
