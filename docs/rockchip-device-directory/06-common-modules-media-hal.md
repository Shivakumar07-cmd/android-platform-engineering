---
title: Common Modules — Media, Camera, Connectivity, HAL
sidebar_position: 6
description: Line-by-line study of common/modules/media, camera, connectivity, HAL modules — camera.mk, mediacodec.mk, media_drm.mk, memtrack.mk, thermal.mk, vibrator.mk, usb.mk, hdmi_in.mk, gki_common.mk, 4g_modem.mk, openxr.mk, and manifests/ directory.
---

# Common Modules — Media, Camera, Connectivity, HAL

This page covers the `common/modules/*.mk` files that add media, camera, DRM, thermal, vibrator, USB, HDMI-in, 4G modem, OpenXR, GKI, and memtrack functionality, plus the `common/manifests/` directory containing VINTF fragments.

---

## Why It Matters for Gen2

- `BOARD_HDMI_IN_SUPPORT := true` → `hdmi_in.mk` IS inherited, adding TV input HAL and live TV support.
- `BOARD_HAS_RK_4G_MODEM := true` → `4g_modem.mk` IS inherited, adding RIL, radio HAL, and EM05 modem support.
- `BOARD_CAMERA_SUPPORT := true` and `BOARD_CAMERA_SUPPORT_EXT := true` → `camera.mk` IS inherited, selecting external camera provider manifest and USB camera config.
- `BOARD_ROCKCHIP_THERMAL`, `BOARD_ROCKCHIP_VIBRATOR`, `BOARD_MEMTRACK_SUPPORT`, `BOARD_OPENXR_RUNTIME` are NOT set → those modules are NOT inherited (gated off).
- GKI is INACTIVE for Gen2 (`BOARD_BOOT_HEADER_VERSION = 2` < 4).
- RadxaRock5BGen2 has NO product-level manifest.xml; device manifest composed entirely from `common/manifests/` fragments.
- `ROCKCHIP_USE_LAZY_HAL` defaults to false → non-lazy HAL services used.
- `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` (L3) → only clearkey DRM, no Widevine L1 TA.

---

## camera.mk (120 lines)

### Lines 17-20 — Hardware Config Inheritance
```makefile
$(call inherit-product-if-exists, hardware/rockchip/camera/Config/rk32xx_camera.mk)
$(call inherit-product-if-exists, hardware/rockchip/camera/Config/user.mk)
$(call inherit-product-if-exists, hardware/rockchip/camera/etc/camera_etc.mk)
```
Inherits camera profiles, user configs, and ETC files from hardware/rockchip. `if-exists` guards make them optional.

### Lines 22-49 — Camera Provider Manifest Selection
```makefile
ifeq (true,$(filter true, $(BOARD_CAMERA_SUPPORT_VIR) $(BOARD_CAMERA_SUPPORT_EXT)))
    # Lines 23-36: if either VIR or EXT is true (but not both)
    # -> add external.xml permission, select provider manifest (external.xml for EXT, virtual.xml for VIR)
else ifneq (,$(filter true, $(BOARD_CAMERA_SUPPORT_VIR) $(BOARD_CAMERA_SUPPORT_EXT)))
    # Both VIR and EXT true -> external.xml + external-virtual.xml manifest
else
    # Legacy only (neither VIR nor EXT) -> legacy.xml manifest (legacy/0 instance)
```

**Gen2**: `BOARD_CAMERA_SUPPORT_EXT := true`, `BOARD_CAMERA_SUPPORT_VIR` not set -> **first ifeq matches** -> `external.xml` permission copied, `DEVICE_MANIFEST_FILE += external.xml` (legacy/0 + external/0 instances).

### Lines 51-57 — Virtual Camera HAL
```makefile
ifeq ($(BOARD_CAMERA_SUPPORT_VIR),true)
    $(call inherit-product, hardware/rockchip/camera_vir/camera_etc.mk)
    PRODUCT_PACKAGES += android.hardware.camera.provider@2.4-virtual-service
endif
```
Gen2: `BOARD_CAMERA_SUPPORT_VIR` not true -> **SKIPPED**.

### Lines 59-72 — External (USB) Camera
```makefile
ifeq ($(BOARD_CAMERA_SUPPORT_EXT),true)
    PRODUCT_COPY_FILES += $(PRODUCT_USB_CAMERA_CONFIG):$(TARGET_COPY_OUT_VENDOR)/etc/external_camera_config.xml
    PRODUCT_PACKAGES += android.hardware.camera.provider@2.4-external-service
endif
```
Gen2: `BOARD_CAMERA_SUPPORT_EXT := true` -> **ACTIVE**. Uses default config from common/.

### Lines 74-78 — Autofocus Permission
```makefile
ifeq ($(CAMERA_SUPPORT_AUTOFOCUS),true)
    PRODUCT_COPY_FILES += frameworks/native/data/etc/android.hardware.camera.autofocus.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.camera.autofocus.xml
endif
```
Gen2: `CAMERA_SUPPORT_AUTOFOCUS` not set -> **SKIPPED**.

### Lines 80-83 — Base Camera Permissions (Always)
```makefile
PRODUCT_COPY_FILES +=     frameworks/native/data/etc/android.hardware.camera.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.camera.xml
PRODUCT_COPY_FILES +=     frameworks/native/data/etc/android.hardware.camera.front.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.hardware.camera.front.xml
```
Declares basic camera and front-camera features.

### Lines 84-93 — Camera HAL Packages (Always)
```makefile
PRODUCT_PACKAGES +=     camera.$(TARGET_BOARD_HARDWARE)     camera.device@1.0-impl     camera.device@3.2-impl     android.hardware.camera.provider@2.4-impl     android.hardware.camera.metadata@3.2     librkisp_aec     librkisp_af     librkisp_awb
```
`TARGET_BOARD_HARDWARE = rk30board` (common/BoardConfig.mk:19) -> `camera.rk30board` built.

### Lines 95-114 — Camera Service: LAZY vs Normal
```makefile
ifeq ($(ROCKCHIP_USE_LAZY_HAL),true)
    ifeq ($(BOARD_CAMERA_SUPPORT_EXT),true)
        # USB camera -> cannot use lazy, add full service
    else
        PRODUCT_PROPERTY_OVERRIDES += ro.camera.enableLazyHal=true
        # lazy service (64-bit or 32-bit based on TARGET_ARCH)
    endif
else
    # Non-lazy -> full service
    PRODUCT_PACKAGES += android.hardware.camera.provider@2.4-service
endif
```
**Gen2**: `ROCKCHIP_USE_LAZY_HAL` not set (defaults false) -> **non-lazy path** -> full `android.hardware.camera.provider@2.4-service` added.

---

## mediacodec.mk (43 lines)

### Lines 17-26 — OMX/Codec Libraries
```makefile
PRODUCT_PACKAGES +=     libomxvpu_enc     libomxvpu_dec     libRkOMX_Resourcemanager     libOMX_Core     libvpu     libstagefrighthw     libgralloc_priv_omx     libion_ext
```
OMX codec implementation using Rockchip VPU. Always included when `mediacodec.mk` is inherited.

### Lines 28-31 — Rockit Player Service
```makefile
PRODUCT_PACKAGES +=     rockchip.hardware.rockit.hw@1.0-service     librockit_hw_client@1.0
```
Rockit = Rockchip's hardware-accelerated media playback framework.

### Lines 33-36 — Codec2 (C2) HAL
```makefile
PRODUCT_PACKAGES +=     android.hardware.media.c2@1.1-service     libcodec2_rk_component
```
Codec2 = modern Android media codec framework replacing OMX.

### Lines 38-40 — Seccomp Policy
```makefile
PRODUCT_COPY_FILES +=     $(LOCAL_PATH)/mediacodec.policy:$(TARGET_COPY_OUT_VENDOR)/etc/seccomp_policy/mediacodec.policy
```
Copies seccomp policy for media component sandboxing.

### Lines 42-43 — OMX Manifest
```makefile
DEVICE_MANIFEST_FILE += android.hardware.media.omx.xml
```
Declares OMX HAL interface for VINTF.

---

## media_drm.mk (51 lines)

### Lines 17-18 — DRM Service Opt-in
```makefile
PRODUCT_VENDOR_PROPERTIES += drm.service.enabled=true
```
Enables DRM framework service.

### Lines 20-28 — CAS/DRM Service Selection
```makefile
ifeq ($(ROCKCHIP_USE_LAZY_HAL),true)
    PRODUCT_PACKAGES +=         android.hardware.cas@1.2-service-lazy         android.hardware.drm@1.4-service-lazy.clearkey
else
    PRODUCT_PACKAGES +=         android.hardware.cas@1.2-service         android.hardware.drm@1.4-service.clearkey
endif
```
**Gen2**: `ROCKCHIP_USE_LAZY_HAL` not set (defaults false) -> **non-lazy path** -> `cas@1.2-service` + `drm@1.4-service.clearkey`.

### Lines 30-51 — Widevine Support
```makefile
ifneq ($(strip $(BOARD_WIDEVINE_OEMCRYPTO_LEVEL)), )
    PRODUCT_PACKAGES += move_widevine_data.sh
    # lazy/non-lazy widevine service based on LAZY_HAL
    ifeq ($(BOARD_WIDEVINE_OEMCRYPTO_LEVEL),1)
        # L1: liboemcrypto + Trusted Application (.ta file)
        # TA filename differs for rk3326/rk356x/rk3588
    else
        # L2/L3: only clearkey
    endif
endif
```
**Gen2**: `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` (L3) -> **entire block SKIPPED**. Only clearkey DRM active.

---

## memtrack.mk (21 lines)

```makefile
ifeq ($(BOARD_MEMTRACK_SUPPORT),true)
    DEVICE_MANIFEST_FILE += android.hardware.memtrack@1.0-service.xml
    PRODUCT_PACKAGES +=         android.hardware.memtrack@1.0-service         android.hardware.memtrack@1.0-impl         memtrack.$(TARGET_BOARD_PLATFORM)
endif
```
**Gen2**: `BOARD_MEMTRACK_SUPPORT` not set (defaults false) -> **NOT inherited**. Memtrack HAL absent.

---

## thermal.mk (25 lines)

```makefile
ifeq ($(BOARD_ROCKCHIP_THERMAL),true)
    PRODUCT_PACKAGES +=         android.hardware.thermal@2.0-impl         android.hardware.thermal@2.0-service.rockchip
    BOARD_SEPOLICY_DIRS += hardware/rockchip/thermal/sepolicy
endif
```
Gen2: `BOARD_ROCKCHIP_THERMAL` not set -> **NOT built**. Relies on kernel thermal zones + userspace daemon.

---

## vibrator.mk (20 lines)

```makefile
ifeq ($(BOARD_ROCKCHIP_VIBRATOR),true)
    PRODUCT_PACKAGES += android.hardware.vibrator-service.rockchip
endif
```
Gen2: `BOARD_ROCKCHIP_VIBRATOR` not set -> **NOT built** (tablet without vibration motor).

---

## usb.mk (20 lines)

```makefile
PRODUCT_PACKAGES +=     rockchip_udc_detector     recovery_udc_detector
BOARD_SEPOLICY_DIRS += hardware/rockchip/udc_set/sepolicy
```
Inherited unconditionally at `common/device.mk:351`. Detects USB device controller state for gadget mode switching.

---

## hdmi_in.mk (42 lines)

```makefile
ifeq ($(strip $(BOARD_HDMI_IN_SUPPORT)),true)
    PRODUCT_PACKAGES +=         TvProvider         rkCamera2         PartnerSupportSampleTvInput
    PRODUCT_PACKAGES += libmedia_tv_tuner
    PRODUCT_COPY_FILES +=         frameworks/native/data/etc/android.software.live_tv.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.live_tv.xml
    PRODUCT_PACKAGES +=         rockchip.hardware.tv.input@1.0-service         rockchip.hardware.tv.input@1.0-impl         tv_input.rockchip
    PRODUCT_PROPERTY_OVERRIDES += ro.hardware.tv_input=rockchip
    DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE +=         device/rockchip/common/manifests/frameworks/rockchip.hardware.tv.input@1.0-service.xml
    DEVICE_MANIFEST_FILE +=         device/rockchip/common/manifests/android.hardware.tv.input@1.0-service.xml
endif
```

**Gen2**: `BOARD_HDMI_IN_SUPPORT := true` -> **ACTIVE**. Adds TV input HAL, live TV permission, TV apps.

---

## gki_common.mk (54 lines)

```makefile
ifeq (1,$(strip $(shell expr $(BOARD_BOOT_HEADER_VERSION) \>= 4)))
    # GKI configuration block
    DTBO_APPEND_FIX := device/rockchip/$(TARGET_BOARD_PLATFORM)/dtbo_gki_fix.dts
    $(call inherit-product, $(SRC_TARGET_DIR)/product/generic_ramdisk.mk)
    TARGET_NO_KERNEL := true
    BOARD_USES_GENERIC_KERNEL_IMAGE := true
    ...
    $(call inherit-product, $(SRC_TARGET_DIR)/product/modular_kernel.mk)
endif
```

**Gen2**: `BOARD_BOOT_HEADER_VERSION = 2` (< 4) -> **entire block SKIPPED**. GKI INACTIVE. Gen2 uses kernel-5.10 built from source, DTB in `boot.img`.

---

## 4g_modem.mk (52 lines)

```makefile
PRODUCT_PACKAGES +=     CarrierDefaultApp     CarrierConfig     rild     libreference-ril-em05.so     dhcpcd

PRODUCT_COPY_FILES +=     vendor/rockchip/common/phone/etc/apns-full-conf.xml:$(TARGET_COPY_OUT_PRODUCT)/etc/apns-conf.xml

PRODUCT_PACKAGES +=     android.hardware.radio@1.2-radio-service     android.hardware.radio.config@1.0-service

PRODUCT_PROPERTY_OVERRIDES +=     ro.boot.noril=false     ro.telephony.default_network=9     rild.libpath=/vendor/lib64/libreference-ril-em05.so     rild.libargs=-d /dev/ttyUSB2

DEVICE_MANIFEST_FILE += device/rockchip/common/4g_modem/manifest.xml

ifeq ($(strip $(TARGET_ARCH)), arm64)
    PRODUCT_PROPERTY_OVERRIDES +=         vendor.rild.libpath=/vendor/lib64/libreference-ril-em05.so
    PRODUCT_COPY_FILES +=         $(LOCAL_PATH)/bin64/dhcpcd:$(TARGET_COPY_OUT_VENDOR)/bin/dhcpcd         $(LOCAL_PATH)/lib64/librk-ril.so:$(TARGET_COPY_OUT_VENDOR)/lib64/librk-ril.so
else
    # 32-bit paths
endif
```

**Gen2**: `BOARD_HAS_RK_4G_MODEM := true` -> **ACTIVE**. Adds RIL, radio HAL, EM05 modem support. Arch = arm64 -> uses 64-bit libs/binaries.

---

## openxr.mk (23 lines)

```makefile
BOARD_OPENXR_RUNTIME ?= false
ifeq ($(strip $(BOARD_OPENXR_RUNTIME)), true)
    PRODUCT_PACKAGES += RKOpenXRRuntime, public.libraries-openxr, libc++_shared
endif
```
Not inherited anywhere in `common/device.mk`. **Gen2: INACTIVE**.

---

## empty.mk (16 lines)

Placeholder module — Apache license header only.

---

## common/manifests/ directory (25 files, 445 lines)

The manifests/ directory contains VINTF fragments assembled into:
- `DEVICE_MANIFEST_FILE` (device manifest)
- `DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE` / `DEVICE_MATRIX_FILE`

### Base Manifest Selection (common/BoardConfig.mk:152-159)
```makefile
DEVICE_MANIFEST_FILE ?= device/rockchip/common/manifests/manifest_level_$(ROCKCHIP_LUNCHING_API_LEVEL).xml
ifeq (1,$(strip $(shell expr $(ROCKCHIP_LUNCHING_API_LEVEL) \>= 31)))
    DEVICE_MATRIX_FILE ?= device/rockchip/common/manifests/compatibility_matrix_level_31.xml
else
    DEVICE_MATRIX_FILE ?= device/rockchip/common/manifests/compatibility_matrix.xml
endif
```

**Gen2**: `PRODUCT_SHIPPING_API_LEVEL := 31` -> `ROCKCHIP_LUNCHING_API_LEVEL = 31` -> base manifest = `manifest_level_31.xml`, base matrix = `compatibility_matrix_level_31.xml`.

### Fragments Appended via `DEVICE_MANIFEST_FILE +=`

| Source | Fragment | Gen2 Status |
|--------|----------|-------------|
| camera.mk:30,35,44,48 | camera provider manifests | **ACTIVE** (external.xml) |
| mediacodec.mk:42 | android.hardware.media.omx.xml | ACTIVE |
| memtrack.mk:17 | memtrack service manifest | SKIPPED (module not inherited) |
| hdmi_in.mk:41-42 | tv.input@1.0-service.xml + framework matrix | **ACTIVE** |
| 4g_modem.mk:36 | 4g_modem/manifest.xml | **ACTIVE** |
| device.mk:394-396,406-408 | gralloc allocator/mapper@4.0.xml | ACTIVE (Gralloc 4.0) |
| device.mk:754 | tv.cec@1.0-service.xml | ACTIVE |
| device.mk:1092 | frameworks/vintf.mk | ACTIVE (Rockchip HALs) |

### Framework Fragments (common/manifests/frameworks/vintf.mk)
```makefile
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE +=     rockchip.hardware.rockit.hw@1.0-service.xml
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE +=     rockchip.hardware.neuralnetworks@1.0-service.xml
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE +=     rockchip.hardware.outputmanager@1.0-service.xml
DEVICE_FRAMEWORK_COMPATIBILITY_MATRIX_FILE +=     rockchip.hardware.hdmi@1.0-service.xml
```
Declare Rockchip proprietary HALs expected by framework.

### Why No Product manifest.xml for Gen2?
Other products (rk3588_box, RadxaRock5B_box, rk3588m_car) ship product-level manifest.xml for product-specific HAL overrides. Gen2 relies entirely on `common/manifests/` fragments composed via `DEVICE_MANIFEST_FILE +=`. All Gen2 HALs are declared in common fragments.

---

## GEN2 FACTS ESTABLISHED

- `BOARD_HDMI_IN_SUPPORT := true` → `hdmi_in.mk` ACTIVE
- `BOARD_HAS_RK_4G_MODEM := true` → `4g_modem.mk` ACTIVE
- `BOARD_CAMERA_SUPPORT_EXT := true` → `camera.mk` selects external provider (legacy/0 + external/0)
- `BOARD_ROCKCHIP_THERMAL` not set -> thermal.mk HAL NOT built
- `BOARD_ROCKCHIP_VIBRATOR` not set -> vibrator.mk HAL NOT built
- `BOARD_MEMTRACK_SUPPORT` not set -> memtrack.mk HAL NOT built
- `BOARD_OPENXR_RUNTIME` not set -> openxr.mk NOT included
- GKI INACTIVE: `BOARD_BOOT_HEADER_VERSION = 2` (< 4)
- No product manifest.xml; device manifest composed from `common/manifests/` fragments
- `ROCKCHIP_USE_LAZY_HAL` defaults false -> non-lazy HAL services
- `BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3` (L3) -> clearkey DRM only

---

## OPEN QUESTIONS

1. **ROCKCHIP_USE_LAZY_HAL consumer** — not defined in assigned files. Need vendor/rockchip/common/BoardConfigVendor.mk.
2. **camera.mk:39 logic** — "both VIR and EXT true" branch may be unreachable due to first ifeq matching. Need verification.
3. **external_camera_config.xml** — at device/rockchip/common/external_camera_config.xml, not in assigned files.
4. **4g_modem manifest** — declares IRadio@1.1 and @1.0. Does radio HAL implement both?
5. **PRODUCT_KERNEL_CONFIG duplication** — android-11.config appears twice. Build system handling?
6. **usb.mk UDC detectors** — what triggers rockchip_udc_detector/recovery_udc_detector?
7. **hdmi_in.mk TV apps** — TvProvider/rkCamera2 for HDMI-in capture? HDMI RX vs broadcast tuner.

---

Next: Session 7 covers rk3588 layer (rk3588/device.mk, rk3588/BoardConfig.mk, rk3588/Android.mk, rk3588/AndroidProducts.mk, and rk3588/soc.mk).
