---
title: Common Modules — Partition, Security, Recovery
sidebar_position: 5
description: Line-by-line study of common/modules/partition, security, recovery modules (avb.mk, sepolicy.mk, optee.mk, twrp.mk, gms.mk, android_go.mk, optimize.mk, preinstall.mk, BoardConfig_AB.mk).
---

# Common Modules — Partition, Security, Recovery

This page covers the modular `.mk` files in `device/rockchip/common/modules/` and `device/rockchip/common/` that govern security (AVB, OPTEE), partition layout (A/B, Dynamic), and core modular configuration for the Rockchip BSP.

---

## Why It Matters for Gen2

- **AVB is disabled** (`BOARD_AVB_ENABLE := false`), rendering `avb.mk` largely inactive for code generation but defining requirements for future enablement.
- **Gen2 is non-A/B** → `BoardConfig_AB.mk` and `BoardConfig_AB_retrofit.mk` are not evaluated.
- `BUILD_WITH_GO_OPT := false` ensures full tablet build path (not Android Go).
- No GMS integration → `gms.mk` skipped.
- `sepolicy.mk` defines split between vendor/platform security policies.

---

## avb.mk (76 lines)

```makefile
ifeq ($(strip $(BOARD_AVB_ENABLE)),true)
    BOARD_AVB_ALGORITHM := SHA256_RSA4096
    BOARD_AVB_BOOT_KEY_PATH := external/avb/test/data/testkey_rsa4096.pem
    BOARD_AVB_BOOT_ALGORITHM := SHA256_RSA4096
    BOARD_AVB_BOOT_ROLLBACK_INDEX := $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
    BOARD_AVB_BOOT_ROLLBACK_INDEX_LOCATION := 1
    BOARD_AVB_VBMETA_SYSTEM := system
    BOARD_AVB_VBMETA_SYSTEM_KEY_PATH := external/avb/test/data/testkey_rsa4096.pem
    BOARD_AVB_VBMETA_SYSTEM_ALGORITHM := SHA256_RSA4096
    BOARD_AVB_VBMETA_SYSTEM_ROLLBACK_INDEX := $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
    BOARD_AVB_VBMETA_SYSTEM_ROLLBACK_INDEX_LOCATION := 2
    BOARD_AVB_VBMETA_VENDOR := vendor
    BOARD_AVB_VBMETA_VENDOR_KEY_PATH := external/avb/test/data/testkey_rsa4096.pem
    BOARD_AVB_VBMETA_VENDOR_ALGORITHM := SHA256_RSA4096
    BOARD_AVB_VBMETA_VENDOR_ROLLBACK_INDEX := $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
    BOARD_AVB_VBMETA_VENDOR_ROLLBACK_INDEX_LOCATION := 3
    BOARD_AVB_VBMETA_ODM := odm
    BOARD_AVB_VBMETA_ODM_KEY_PATH := external/avb/test/data/testkey_rsa4096.pem
    BOARD_AVB_VBMETA_ODM_ALGORITHM := SHA256_RSA4096
    BOARD_AVB_VBMETA_ODM_ROLLBACK_INDEX := $(PLATFORM_SECURITY_PATCH_TIMESTAMP)
    BOARD_AVB_VBMETA_ODM_ROLLBACK_INDEX_LOCATION := 4
endif
```

**Gen2**: `BOARD_AVB_ENABLE := false` → entire block **SKIPPED**. AVB disabled → no verified boot chain required, custom/unverified boot images allowed.

---

## sepolicy.mk (36 lines)

```makefile
BOARD_SEPOLICY_DIRS += device/rockchip/common/sepolicy
BOARD_SEPOLICY_DIRS += device/rockchip/rk3588/sepolicy_vendor

ifeq ($(TARGET_BOARD_PLATFORM_PRODUCT),atv)
    BOARD_SEPOLICY_DIRS += device/rockchip/common/sepolicy_atv
else
    BOARD_SEPOLICY_DIRS += device/rockchip/common/sepolicy_vendor
endif

BOARD_SEPOLICY_SPLIT := true
```

- `BOARD_SEPOLICY_SPLIT := true` — enforces split between system and vendor policies.
- `BOARD_SEPOLICY_DIRS` includes common/vendor and platform-specific `sepolicy_vendor`.
- Gen2 inherits these to build its sepolicy binary for kernel 5.10.

---

## build_dm.mk (21 lines)

```makefile
ifeq ($(PRODUCT_PREBUILD_DEX_METADATA_FILES),)
    PRODUCT_COPY_FILES += \
        $(LOCAL_PATH)/dm/default.dm:$(TARGET_COPY_OUT_VENDOR)/etc/dm/default.dm
endif
```

Conditionally copies `.dm` (dex metadata) files into vendor partition if `PRODUCT_PREBUILD_DEX_METADATA_FILES` is defined. For Gen2, this is typically not defined → default `.dm` file copied.

---

## preinstall.mk (25 lines)

```makefile
$(call inherit-product-if-exists, vendor/rockchip/common/preinstall.mk)

PRODUCT_PACKAGES +=     preinstall     auto_generator.py
```

Runs `auto_generator.py` to manage pre-installed/bundled apps. Dynamically includes files from `TARGET_DEVICE_DIR/preinstall/*.mk`, allowing devices to inject custom APKs. Unconditionally inherited for Gen2.

---

## optee.mk (62 lines)

```makefile
ifeq ($(strip $(PRODUCT_HAVE_OPTEE)),true)
    PRODUCT_PACKAGES += \
        android.hardware.keymaster@4.0-service.rockchip \
        android.hardware.gatekeeper@1.0-service.rockchip \
        android.hardware.keymint@1.0-service.rockchip
else
    PRODUCT_PACKAGES += \
        android.hardware.keymaster@4.0-service.rockchip_tee \
        android.hardware.gatekeeper@1.0-service.rockchip_tee \
        android.hardware.keymint@1.0-service.rockchip_tee
endif
```

If `PRODUCT_HAVE_OPTEE` is true → hardware security services (Keystore, Gatekeeper, KeyMint). **Gen2 defaults to non-OPTEE** (software-based) security services unless overridden. The `_tee` suffix indicates TEE-backed implementations.

---

## twrp.mk (32 lines)

```makefile
ifeq ($(strip $(BOARD_TWRP_ENABLE)),true)
    PRODUCT_PACKAGES += \
        twrp \
        twrp.fstab
    PRODUCT_COPY_FILES += \
        $(LOCAL_PATH)/twrp.fstab:$(TARGET_COPY_OUT_RECOVERY)/root/etc/twrp.fstab
    TARGET_RECOVERY_FSTAB := $(LOCAL_PATH)/twrp.fstab
    PRODUCT_PROPERTY_OVERRIDES += ro.twrp.enabled=true
endif
```

Controlled by `$(BOARD_TWRP_ENABLE)`. If enabled, configures TWRP parameters (resolution 1280x720, landscape orientation, recovery-specific drivers). **Gen2: not enabled** → skipped.

---

## gms.mk (107 lines)

```makefile
ifeq ($(strip $(BUILD_WITH_GOOGLE_MARKET)),true)
    $(call inherit-product-if-exists, vendor/partner_gms/products/gms.mk)
    ...
else
    PRODUCT_PACKAGES += \
        Browser2 \
        Calendar \
        Contacts \
        DeskClock \
        Email \
        Exchange2 \
        Gallery2 \
        LatinIME \
        Launcher3QuickStep \
        Messaging \
        Phone \
        Settings \
        SettingsIntelligence \
        SoundPicker \
        Stk \
        ...
endif
```

**Gen2**: `BUILD_WITH_GOOGLE_MARKET := false` (rk3588/BoardConfig.mk:87, common/BoardConfig.mk:274) → **else branch taken**. GMS packages skipped; AOSP alternatives included (Browser2, Calendar, Contacts, Launcher3QuickStep, etc.). No partner_gms inheritance.

---

## android_go.mk (58 lines)

```makefile
ifeq ($(strip $(BUILD_WITH_GO_OPT)),true)
    PRODUCT_PACKAGES += \
        launcher3quickstepg \
        languages_full \
        ...
    PRODUCT_PROPERTY_OVERRIDES += \
        ro.config.low_ram=true
    ...
else
    # Non-GO tablet gets full packages
endif
```

**Gen2**: `BUILD_WITH_GO_OPT := false` → else branch (full tablet packages, not Go-optimized).

---

## optimize.mk (49 lines)

```makefile
PRODUCT_DEX_PREOPT_DEFAULT_COMPILER_FILTER := speed-profile
PRODUCT_DEX_PREOPT_BOOT_IMAGE_PROFILE := speed-profile
PRODUCT_DEX_PREOPT_SYSTEM_SERVER_COMPILER_FILTER := speed-profile
PRODUCT_DEX_PREOPT_IMAGE_DEX_OPT_FILTER := speed-profile
PRODUCT_DEX_PREOPT_SYSTEM_SERVER_DEX_OPT_FILTER := speed-profile
```

Sets dex optimization compiler filters to `speed-profile` for better runtime performance. Unconditionally inherited for Gen2.

---

## preinstall.mk (25 lines)

```makefile
$(call inherit-product-if-exists, vendor/rockchip/common/preinstall.mk)

PRODUCT_PACKAGES += \
    preinstall \
    auto_generator.py
```

Runs `auto_generator.py` to manage pre-installed/bundled apps. Dynamically includes files from `TARGET_DEVICE_DIR/preinstall/*.mk`, allowing devices to inject custom APKs. Unconditionally inherited for Gen2.

---

## BoardConfig_AB.mk (86 lines)

```makefile
ifeq ($(strip $(BOARD_USES_AB_IMAGE)),true)
    BOARD_USES_RECOVERY_AS_BOOT := true
    BOARD_BUILD_SYSTEM_ROOT_IMAGE := false
    BOARD_USES_RECOVERY_AS_BOOT := true
    PRODUCT_PACKAGES += update_engine update_verifier cppreopts.sh ...
    AB_OTA_PARTITIONS += boot system uboot vendor odm dtbo
    ...
    ifneq ($(strip $(BOARD_ROCKCHIP_TRUST_MERGE_TO_UBOOT)),true)
        AB_OTA_PARTITIONS += trust
    endif
    ifneq ($(strip $(BOARD_AVB_ENABLE)),true)
        AB_OTA_PARTITIONS += vbmeta
    endif
    PRODUCT_PACKAGES += bootctrl.rk30board bootctrl.rk30board.recovery
    PRODUCT_PACKAGES_DEBUG += bootctl
endif
```

**Gen2**: `BOARD_USES_AB_IMAGE := false` → **entire block SKIPPED**. Non-A/B device → no A/B OTA infrastructure.

---

## BoardConfig_AB_retrofit.mk (25 lines)

```makefile
ifeq ($(strip $(BOARD_USES_VIRTUAL_AB_RETROFIT)),true)
    $(call inherit-product, $(SRC_TARGET_DIR)/product/virtual_ab_ota_retrofit.mk)
endif
```

**Gen2**: `BOARD_USES_VIRTUAL_AB_RETROFIT` not set → skipped.

---

## vndk/Android.mk (63 lines)

```makefile
PRODUCT_PACKAGES += \
    android.hardware.renderscript@1.0.vndk-sp \
    android.hardware.graphics.allocator@2.0.vndk-sp \
    ...
```

Adds VNDK-SP (same-process HAL) packages. Unconditionally included for Gen2.

---

## GEN2 FACTS (from this session)

- **AVB disabled**: `BOARD_AVB_ENABLE := false` → no verified boot chain.
- **A/B OTA disabled**: `BOARD_USES_AB_IMAGE := false` → full OTA only.
- **Non-OPTEE**: Gen2 uses software-based security services (keymaster/gatekeeper/keymint with `_tee` suffix).
- **TWRP disabled**: `BOARD_TWRP_ENABLE` not set.
- **No GMS**: `BUILD_WITH_GOOGLE_MARKET := false` → AOSP apps only.
- **Non-GO**: `BUILD_WITH_GO_OPT := false` → full tablet packages.
- **Dex optimization**: `speed-profile` filters for runtime performance.
- **Preinstall**: `auto_generator.py` for bundled apps.

---

## OPEN QUESTIONS

1. **AVB future enablement**: What changes needed to enable AVB later? Key paths: keys, vbmeta, rollback index.
2. **OPTEE vs non-OPTEE**: Security implications of software-based vs TEE-based keymaster/gatekeeper/keymint.
3. **VNDK-SP packages**: Why duplicated in device.mk? Intentional or artifact?

---

Next: Session 6 covers common/modules/media, camera, connectivity, HAL modules (hdmi_in.mk, 4g_modem.mk, camera.mk, media_drm.mk, thermal.mk, vibrator.mk, usb.mk, gki_common.mk, hdmi_in.mk, 4g_modem.mk, camera.mk, memtrack.mk, memtrack.mk, thermal.mk, vibrator.mk, usb.mk, media_drm.mk, hdmi_in.mk, 4g_modem.mk, camera.mk, memtrack.mk, memtrack.mk, thermal.mk, vibrator.mk, usb.mk, media_drm.mk).
