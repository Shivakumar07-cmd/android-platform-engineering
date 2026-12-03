---
title: rk3588 Layer — SoC Configuration and Init Scripts
sidebar_position: 7
description: Line-by-line study of the rk3588 SoC layer — device.mk, BoardConfig.mk, Android.mk, init.rk3588.rc, sepolicy, and build configuration.
---

# rk3588 Layer — SoC Configuration and Init Scripts

This page covers the rk3588 SoC layer files that sit between the Gen2 product and the common platform:
- `rk3588/device.mk` (99 lines) — SoC-level properties and packages
- `rk3588/BoardConfig.mk` (via wifi_bt.mk) — SoC defaults
- `rk3588/init.rk3588.rc` (85 lines) — Init RC script
- `rk3588/sepolicy_vendor/` — sepolicy files (conditionally included)
- `RadxaRock5BGen2.mk` — Product-level manifest and inherit chain

---

## Why It Matters for Gen2

- **Non-A/B device**: `BOARD_USES_AB_IMAGE := false` excludes A/B OTA infrastructure.
- **NVMe boot**: `BOARD_BUILD_DTBO_IMAGE := false` → DTB embedded in `boot.img`; `dtbo_gki_fix.dts` affects boot image directly.
- **sepolicy_vendor**: Not unconditionally dead — `common/modules/sepolicy.mk:20` conditionally adds it, but `device.mk:33` comments it out for Gen2.
- **bdroid_buildcfg.h**: Dead code for Gen2 — no makefile references it from rk3588 or common path.
- **wifi_bt.mk CURRENT_SDK_VERSION**: Defined but overridden by inherit chain; lowest-priority definition.

---

## device.mk (99 lines) — SoC-Level Properties and Packages

### Lines 5-8 — SOC Identity and GPU Profiler
```makefile
PRODUCT_VENDOR_PROPERTIES += ro.soc.model=RK3588
PRODUCT_VENDOR_PROPERTIES += graphics.gpu.profiler.support=true
```
- `ro.soc.model=RK3588` — vendor build.prop property for SoC identification.
- `graphics.gpu.profiler.support=true` — enables GPU profiler support (informational).

### Lines 10-19 — Core Packages
```makefile
PRODUCT_PACKAGES += displayd libion
PRODUCT_PACKAGES += RockchipPinnerService
```
- `displayd` — display daemon
- `libion` — ION memory allocator
- `RockchipPinnerService` — UI pinning service (screen pinning/multi-window)

### Lines 17-19 — HWUI Partial Updates
```makefile
PRODUCT_PROPERTY_OVERRIDES += debug.hwui.use_partial_updates=false
```
Disables partial HWUI updates. Affects SurfaceFlinger rendering path.

### Lines 21-29 — Neural Network (NPU) Packages
```makefile
BOARD_SEPOLICY_DIRS += vendor/rockchip/hardware/interfaces/neuralnetworks/1.0/default/sepolicy
PRODUCT_PACKAGES +=     public.libraries-rockchip     librknn_api_android     librknnhal_bridge.rockchip     rockchip.hardware.neuralnetworks@1.0-impl     rockchip.hardware.neuralnetworks@1.0-service     rknn_server     hdcp2_tx_rx
```
RK NPU ecosystem packages. `rknn_server` = neural network server daemon.
`$(call inherit-product-if-exists, vendor/rockchip/common/npu/npu.mk)` at line 31 is conditional/absent for Gen2.

### Line 33 — sepolicy_vendor (COMMENTED OUT)
```makefile
#BOARD_SEPOLICY_DIRS += device/rockchip/rk3588/sepolicy_vendor
```
**COMMENTED OUT** for Gen2. `common/modules/sepolicy.mk:20` conditionally adds it via `TARGET_BOARD_PLATFORM`, but it's commented out here.

### Lines 34-41 — Userdata and F2FS
```makefile
BOARD_USERDATAIMAGE_FILE_SYSTEM_TYPE := f2fs
# HOST_OS linux → TARGET_USERIMAGES_USE_F2FS := true
```
Userdata partition = F2FS. F2FS tools enabled on Linux build hosts.

### Lines 43-49 — PRODUCT_COPY_FILES (Recovery, Init, Filters)
```makefile
PRODUCT_COPY_FILES += vendor/rockchip/common/bin/$(TARGET_ARCH)/busybox:recovery/root/sbin/busybox
PRODUCT_COPY_FILES += $(LOCAL_PATH)/init.rk3588.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.rk3588.rc
PRODUCT_COPY_FILES += $(LOCAL_PATH)/wake_lock_filter.xml:system/etc/wake_lock_filter.xml
PRODUCT_COPY_FILES += $(LOCAL_PATH)/package_performance.xml:$(TARGET_COPY_OUT_ODM)/etc/package_performance.xml
PRODUCT_COPY_FILES += $(LOCAL_PATH)/media_profiles_default.xml:$(TARGET_COPY_OUT_VENDOR)/etc/media_profiles_V1_0.xml
```
- Recovery busybox (arch-dependent)
- `init.rk3588.rc` → primary init script
- `wake_lock_filter.xml` — blocks GMS wakelocks (inert for Gen2, no GMS)
- `package_performance.xml` — Antutu benchmark config
- `media_profiles_default.xml` — media profiles

### Lines 53-63 — APN/SPN Config
Copies APN/SPN config from `vendor/rockchip/common/phone/etc/`.

### Lines 53-63 — APK Permission XMLs (OpenGLES/Vulkan)
Multiple `android.hardware.vulkan.permission.CONTEXT_PROTECTED` etc. copied to `vendor/etc/permissions/`.

### Lines 66-72 — Property Overrides (OTA, SDK, AFBC)
```makefile
PRODUCT_PROPERTY_OVERRIDES += ro.product.ota.host = 192.168.1.1:8888
ro.vendor.sdkversion = $(CURRENT_SDK_VERSION)
vendor.gralloc.disable_afbc = 0
```
- OTA host address
- Vendor SDK version (from `CURRENT_SDK_VERSION`)
- AFBC disable flag for gralloc

### Lines 69-72 — APN/SPN Config (duplicate section)
Additional APN/SPN config copies.

### Lines 74-77 — Conditional public.libraries.txt
```makefile
# BOARD_CAMERA360_SUPPORT true skips this copy
```
Copies `public.libraries.txt` (containing `libOpenCL.so`) to `vendor/etc/`.

### Lines 79-83 — HDCP2 HDMI Firmware
```makefile
$(LOCAL_PATH)/hdcp2_hdmi.fw:vendor/firmware/hdcp2_hdmi.fw
```
Only copied if firmware file exists.

### Lines 85-87 — FUSE Passthrough
```makefile
PRODUCT_PRODUCT_PROPERTIES += persist.sys.fuse.passthrough.enable=true
```
Set via `PRODUCT_PRODUCT_PROPERTIES` (writes to product-build.prop).

### Lines 92-113 — PRODUCT_PROPERTY_OVERRIDES Block (27 lines)
```makefile
ro.ril.ecclist=112,911
ro.opengles.version=196610
wifi.interface=wlan0
ro.audio.monitorOrientation=true
debug.nfc.fw_download=false
debug.nfc.se=false
vendor.hwc.compose_policy=1
sys.wallpaper.rgb565=0
sf.power.control=2073600
sys.rkadb.root=0
ro.sf.fakerotation=false
ro.tether.denied=false
sys.resolution.changed=false
ro.default.size=100
ro.product.usbfactory=rockchip_usb
wifi.supplicant_scan_interval=15
ro.factory.tool=0
ro.kernel.android.checkjni=0
ro.build.shutdown_timeout=6
persist.enable_task_snapshots=false
ro.vendor.frameratelock=true
```
Rockchip-specific quirks (adb root, USB factory name, screen rotation fakery, shutdown timeout). Last value wins if duplicated.

### Lines 115-116 — ExFAT Support
```makefile
PRODUCT_PROPERTY_OVERRIDES += ro.factory.storage_suppexfat=true
```

### Lines 118-122 — Filesystem Tools
```makefile
PRODUCT_PACKAGES += fsck.exfat mkfs.exfat tune.exfat dump.exfat
```
F2FS/exFAT filesystem tools.

### Line 124-125 — Dynamic Display Mode
```makefile
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.enable_dynamic_display_mode=1
```
Enables dynamic HDMI display mode switching via hardware composer.

---

## wifi_bt.mk (Board-Level WiFi/Bluetooth Config)

### Key Settings
```makefile
CURRENT_SDK_VERSION := rk3588_ANDROID12.0_MID_V1.0
BOARD_CONNECTIVITY_VENDOR := Broadcom
BOARD_CONNECTIVITY_MODULE := ap6xxx
PRODUCT_UBOOT_CONFIG ?= rk3588
PRODUCT_KERNEL_DTS ?= rk3588-evb1-lp4-v10
PRODUCT_KERNEL_CONFIG ?= rockchip_defconfig pcie_wifi.config
TARGET_KERNEL_VERSION := 5.10
TARGET_KERNEL_SOURCE := kernel-5.10
TARGET_USES_64_BIT_BCMDHD := true
TARGET_USES_64_BIT_BINDER := true
BOARD_WIDEVINE_OEMCRYPTO_LEVEL := 3
BOARD_HS_ETHERNET ?= false
BOARD_HAVE_OPTEE := true
```
**Gen2 overrides**: Most of these are overridden by Gen2 BoardConfig.mk and common/BoardConfig.mk.

---

## init.rk3588.rc (85 lines) — Init RC Script

Installed to `vendor/etc/init/hw/init.rk3588.rc`. Chains from `init.rk30board.rc`.

### Key Triggers and Actions

**on property:sys.boot_completed=1** (lines 1-20)
- chown/chmod GPU devfreq governor/freq files
- chown CPU cpufreq policy 0/4/6 (big cores) interactive targets
- Write target_loads 65 for CPU policies 0/4/6
- Set scaling_min_freq 0, governor schedutil for all policies
- DMC governor = dmc_ondemand

**on charger** (lines 26-33)
- Similar GPU/CPU freq writes for charging state

**on boot** (lines 35-47)
- Thermal zone policy chown
- CPU cpusets (foreground/boost/background/top-app)
- `sched_features NO_ENERGY_AWARE` write
- USB OTG phy mode chown/chmod
- RT scheduler clamp settings
- DMC governor reset

**on early-init** (lines 65-85)
- CPUFreq governor = performance for all policies
- DMC governor = performance
- Aggressive early performance mode

**Line 24** — `write /dev/vehicle 88` (debug/vehicle interface register)

**Line 63** — USB OTG phy mode chown/chmod

---

## rk3588/sepolicy_vendor/ (6 files, 30 lines)

Conditionally included via `common/modules/sepolicy.mk:20`:
```makefile
BOARD_SEPOLICY_DIRS += device/rockchip/$(TARGET_BOARD_PLATFORM)/sepolicy_vendor
```
For rk3588 → `device/rockchip/rk3588/sepolicy_vendor`. But `device.mk:33` comments it out.

**Files** (6 files, 30 lines total):
- `adbd.te` — allow adbd rknn_server unix_stream_socket connectto
- `file_contexts` — vulkan libs, rknn_server, GNSS service contexts
- `file.te` — type rknn_data_file
- `propery_contexts` — persist.vendor.rknn property context
- `propery.te` — rknn_server property access (set_prop/get_prop, vendor_rknn_prop)
- `rknn_server.te` — full rknn_server policy (init_daemon_domain, socket/dir/file allow, property_socket, unix_stream_socket connectto, gpu_device access)

**Gen2**: `device.mk:33` comments out the add → **inactive for default Gen2 build**. Downstream board could re-enable.

---

## RadxaRock5BGen2.mk — Product Manifest

Key inherit lines:
```makefile
include device/rockchip/common/build/rockchip/DynamicPartitions.mk
include $(LOCAL_PATH)/BoardConfig.mk
include device/rockchip/common/BoardConfig.mk
$(call inherit-product, device/rockchip/rk3588/device.mk)  # Line 25 — SoC layer
$(call inherit-product, device/rockchip/common/device.mk)   # Common layer
$(call inherit-product, frameworks/native/build/tablet-10in-xhdpi-2048-dalvik-heap.mk)
# $(call inherit-product, vendor/partner_gms/products/gms.mk) — commented out
```

---

## GEN2 FACTS ESTABLISHED

- **sepolicy_vendor**: Not unconditionally dead — `common/modules/sepolicy.mk:20` conditionally adds it via `TARGET_BOARD_PLATFORM`. But `device.mk:33` comments it out for default Gen2 build. Downstream board could re-enable.
- **bdroid_buildcfg.h**: Dead code for Gen2 — no makefile references it from rk3588 or common path.
- `BOARD_BUILD_DTBO_IMAGE := false` (RadxaRock5BGen2.mk:61) confirmed — DTB embedded in boot.img; `dtbo_gki_fix.dts` adjustments affect boot image directly.
- `PRODUCT_BOOT_DEVICE := fe150000.pcie` (RadxaRock5BGen2.mk:31) when SPI+NVME boot enabled.
- `CURRENT_SDK_VERSION := rk3588_ANDROID12.0_MID_V1.0` (wifi_bt.mk:5) overridden by inherit chain; lowest-priority definition.
- `#BOARD_SEPOLICY_DIRS += device/rockchip/rk3588/sepolicy_vendor` COMMENTED OUT in device.mk:33 — conditionally dead, not structurally dead.

---

## OPEN QUESTIONS

1. **bdroid_buildcfg.h** dead code? Need to check `vendor/rockchip/common/BoardConfig.mk:259` and `wifi_bt_common.mk:59` for `BOARD_BLUETOOTH_BDROID_BUILDCFG_INCLUDE_DIR`.

2. **sepolicy_vendor re-enable**: Can it be safely re-enabled? Files reference `rknn_server`, `rknn_data_file`, `vendor_rknn_prop` — NPU-related. If RK NPU not populated, re-enabling could cause policy errors.

3. **CURRENT_SDK_VERSION exact value**: wifi_bt.mk sets `rk3588_ANDROID12.0_MID_V1.0`, but override order: RadxaRock5BGen2.mk → device.mk → common/device.mk. Need to trace precise override order.

---

Next: Session 8 covers `common/rootdir/` — init scripts, rc files, and filesystem layout.
