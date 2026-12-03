---
title: Common Config, Permissions, and Profile Files
sidebar_position: 11
description: Line-by-line study of common/ config, permissions, and profile files — permissions XMLs, profile/config files, PCIE info tools, 4G modem HAL, NFC config, UI mode config, audio policy, seccomp policy, bluetooth build config, zmodem tools, samba, loader/flash_img tools, avb_test_keys, radical_update, and wifi_bt_common.mk.
---

# Common Config, Permissions, and Profile Files

This page covers the "installed data files" layer of `common/` under `device/rockchip/`. It covers:
- 3 permissions XML files (`android.hardware.ram.low`, `rockchip.software.audio`, `rockchip.software.display`)
- 3 profile/config files (`cgroups.json`, `task_profiles.json`, `cfg_rockchip_default.xml`)
- PCIE info tools
- 4G modem HAL and dhcpcd binaries
- NFC configuration (gated off)
- UI mode config
- Audio policy configuration
- Seccomp policy for mediaCodec
- Bluetooth build config
- zmodem file-transfer tools
- Samba file-sharing (box-only)
- Loader and flash_img tools
- avb_test_keys and radical_update OTA artifacts
- `wifi_bt_common.mk` tying WiFi/BT to BCM43455-class SDIO device

Total assigned source files: ~33 files across the groups above, spanning approximately 1,200 lines of Make, XML, JSON, and C header content.

---

## Why It Matters for Gen2

- The 3 permissions XMLs are installed via `PRODUCT_COPY_FILES` from `device/rockchip/common/device.mk` into `$(TARGET_COPY_OUT_VENDOR)/etc/permissions`; each maps to an Android system feature that `PackageManager.hasSystemFeature()` checks, controlling which apps can be installed from Google Play.
- `BOARD_NFC_SUPPORT := false` in `rk3588/BoardConfig.mk:72` gates off all NFC install files; the entire `android.hardware.nfc.xml` / `android.hardware.nfc.hce.xml` copy and the `libncf` firmware/conf install are dead code for Gen2.
- `cgroups.json` + `task_profiles.json` configure scheduler tune (`schedtune`) cgroup actions (`STuneBoost`, `STunePreferIdle`, etc.) used for power management and CPU policy on the RK3588 platform.
- `cfg_rockchip_default.xml` enables lmkd kill filtering, `proc_compact` memory reclaim, and auto-run-controller with package denylists; `rockchip_forbid_packages.xml` blocks `com.snaptube.premium`, `com.tencent.mobileqq`, and `com.autonavi.minimap`.
- `TARGET_RK_GRALLOC_VERSION := 4` in `rk3588/BoardConfig.mk:37` selects the gralloc v4 path, installing `android.hardware.graphics.allocator@4.0` and `android.hardware.graphics.mapper@4.0` instead of the v2.0/2.1 alternatives.
- `wifi_bt_common.mk` sets `BOARD_CONNECTIVITY_VENDOR := Rockchip`, wlan device to `bcmdhd`, and defines firmware paths for STA/P2P/AP; ties to `ro.wifi.sleep.power.down` and `persist.bt.power.down` properties that the RadxaRock5BGen2 explicitly sets (`ro.wifi.sleep.power.down=true`, `persist.bt.power.down=true`).
- `avb_test_keys` contain test RSA4096 keys; `BOARD_AVB_ENABLE ?= false` in `common/BoardConfig.mk:58` disables AVB, making the `avb_test_keys` and `BOARD_AVB_METADATA_BIN_PATH` references dead code.
- `radical_update` partition (ext4, mounted at `/radical_update`) exists in the `recovery.fstab` and is used for OTA loader updates; the directory `device/rockchip/common/radical_update/` holds x509 certificates for signing.
- `zmodem` tools (`rz`, `sz`) are copied to `$(TARGET_COPY_OUT_VENDOR)/bin` for ADB sideload scenarios; `samba` (`rk31_samba.mk`) is only included for box product variants.

---

## Permissions XMLs

### android.hardware.ram.low.xml (1-22)

```xml
<permissions>
    <feature name="android.hardware.ram.low" />
</permissions>
```

Declares the feature flag `android.hardware.ram.low` inside a `<permissions>` element. If the device has ≤1GB RAM available to kernel+userspace, the Platform MUST declare this feature. `PackageManager.hasSystemFeature(android.hardware.ram.low)` then returns true, allowing RAM-optimized apps (e.g., lightweight launchers, Go system UI) to install. On Gen2 (RadxaRock5BGen2), the RK3588 platform typically has >1GB RAM, so this feature is generally **NOT** declared system-wide; it may be set per-product if a low-RAM variant is built.

---

### rockchip.software.audio.xml (1-20)

```xml
<permissions>
    <feature name="rockchip.software.audio" />
</permissions>
```

Declares the feature `rockchip.software.audio` inside `<permissions>`. This is consumed by the AudioSettings HAL (`rockchip.hardware.rkaudiosetting@1.0-service`) to expose Rockchip-specific audio controls in the System UI. The XML is copied from `device/rockchip/common/permissions/rockchip.software.audio.xml:17` to `system/etc/permissions/rockchip.software.display.xml` via the `PRODUCT_COPY_FILES` entry at `device/rockchip/common/device.mk:775`. If removed, audio settings UI would lose the Rockchip-specific tabs/pages.

---

### rockchip.software.display.xml

```xml
<permissions>
    <feature name="rockchip.software.display" />
</permissions>
```

Declares the feature `rockchip.software.display` inside `<permissions>`. This is consumed by the `DrmDisplay` HAL to expose DRM-related display controls. The XML is copied from `device/rockchip/common/permissions/rockchip.software.display.xml:17` to `system/etc/permissions/rockchip.software.display.xml` via the `PRODUCT_COPY_FILES` entry at `device/rockchip/common/device.mk:775` (guarded by `ifeq ($(strip $(BOARD_HDMI_IN_SUPPORT)), true)` — since Gen2 has HDMI in support, this file is installed). Without it, the system would not know about the Rockchip DRM display features.

---

## Profile/Config Files

### common/profiles/Android.bp (15-30)

```bp
prebuilt_etc {
    name: "vendor_cgroups.json",
    src: "cgroups.json",
    sub_dir: "",
}
prebuilt_etc {
    name: "vendor_task_profiles.json",
    src: "task_profiles.json",
    sub_dir: "",
}
```

`prebuilt_etc` modules that install `vendor_cgroups.json` and `vendor_task_profiles.json` into `$(TARGET_COPY_OUT_VENDOR)/etc/`. These are read by the init framework at boot to configure cgroup-based scheduler tuning.

### cgroups.json (1-12)

```json
{
  "cgroups": [
    {
      "path": "/dev/stune",
      "controllers": ["schedtune"],
      "mode": 493,
      "uid": 1000,
      "gid": 1000,
      "optional": true
    }
  ]
}
```

Defines a single cgroup under `/dev/stune` with `schedtune` controller, mode 0755, UID/GID system. This is the root cgroup entry used by the `task_profiles` system.

### task_profiles.json (1-135)

Defines 11 performance profiles and 2 actions (`STuneBoost`, `STunePreferIdle`). Each profile performs a `JoinCgroup` or `SetAttribute` on the `schedtune` controller. Applied by the Android scheduler based on app activity (foreground/background/RT).

Profiles: `HighEnergySaving`, `NormalPerformance`, `HighPerformance`, `MaxPerformance`, `RealtimePerformance`, `CameraServicePerformance`, `NNAPIHALPerformance`, `CpuPolicySpread`, `CpuPolicyPack`.

Actions: `STuneBoost`, `STunePreferIdle`.

---

### cfg_rockchip_default.xml (1-45)

Configures 3 OEM services at build time:

- **lmkd**: `enable=true`, denylist includes `android.ext.services`, `antutu`, `packageinstaller`
- **proc_compact_job**: `enable=true`, `app_reclaim_enable=true`, `force_reclaim=true`, `first_pc_delay=1min`, `periodic_pc_delay=3min`
- **auto_run_controller**: `enable=true`, denylist includes `com.snaptube.premium`

### rockchip_forbid_packages.xml (1-14)

Lists 3 forbidden packages with their components:
- `com.tencent.mobileqq`
- `com.autonavi.minimap`
- `com.snaptube.premium`

Applied by the `auto_run_controller` and `lmkd` as denylist entries.

---

## PCIE Info Tools

### common/pcie/read_pcie_info.sh (1-2)

```sh
#!/bin/sh
/vendor/bin/lspcie -vv > /tmp/pcie_info.log
```

Shell script that runs `/vendor/bin/lspcie -vv` and outputs to a file. Used for device bring-up debugging; not an install-time artifact.

---

## 4G Modem HAL and Binaries

### common/4g_modem/manifest.xml (1-27)

HIDL manifest declaring `android.hardware.radio@1.1` and `@1.2` interfaces plus the deprecated `IOemHook@1.0`. Consumed by the radio HAL at runtime. The 4g_modem modules (`rild`, `dhcpcd`, `librk-ril.so`) are included via `inherit-product` if `BOARD_HAS_RK_4G_MODEM := true` (true in RadxaRock5BGen2 BoardConfig.mk:47).

### common/4g_modem/bin32/dhcpcd / bin64/dhcpcd

Prebuilt dhcpcd binaries for 32/64-bit architectures, copied to `$(TARGET_COPY_OUT_VENDOR)/bin/dhcpcd` (or `/lib` depending on `TARGET_ARCH`). Provides IPv4 DHCP client service over the cellular interface.

### common/4g_modem/lib32/librk-ril.so / lib64/librk-ril.so

Prebuilt RI libraries for 32/64-bit, copied to `$(TARGET_COPY_OUT_VENDOR)/lib/librk-ril.so` / `lib64/librk-ril.so`. Implements the RIL (Radio Interface Layer) for the 4G modem. The `rild.libpath` property is set to point to these shared objects.

---

## NFC Configuration (Gated Off)

### common/nfc/libnfc-brcm-*.conf

libnfc config files for Broadcom chips (20791b03/04/05/43341). Copied to `system/etc/libnfc-brcm*.conf`. However, `BOARD_NFC_SUPPORT := false` means the entire NFC install block (`device/rockchip/common/device.mk:237-241`) is skipped for Gen2, so these conf files are **NOT installed** on RadxaRock5BGen2.

### common/nfcee_access.xml / nfcee_access_debug.xml

NFC External Equipment Access control XML. Copied to `system/etc/nfcee_access.xml` only when `TARGET_BUILD_VARIANT=user` (debug variant uses the debug version). Gated by `BOARD_NFC_SUPPORT := true`, so these are also dead on Gen2.

---

## UI Mode Config

### common/uimode/package_uimode_config.xml (1-8)

```xml
<config>
    <package name="com.amazon.avod.thirdpartyclient" uiMode="1"/>
    <package name="com.ktcp.video" uiMode="4"/>
    <package name="com.netflix.mediaclient" uiMode="1"/>
    <package name="com.google.android.videos" uiMode="1"/>
    <package name="com.android.vending" uiMode="1"/>
</config>
```

Lists apps with `uiMode` annotations. The Android system uses this at startup to assign apps to UI modes (normal, car, desk, transport, any). On Gen2 (tablet), this file is installed via `device/rockchip/common/device.mk:1020-1021`.

---

## Audio Policy Configuration

### common/audio_policy/audio_policy_configuration.xml (1-117)

Audio policy configuration with primary module (Speaker, Built-In Mic, HDMIIn), A2DP, USB, and sub-mix routes. The primary module routes audio to Speaker/Wired Headset/Wired Headphones/BT SCO/HDMI Out/SPDIF Out. The XML is copied to `$(TARGET_COPY_OUT_VENDOR)/etc/audio_policy_configuration.xml`. The `USE_CUSTOM_AUDIO_POLICY := 1` flag in BoardConfig.mk determines whether the Rockchip custom audio policy library (`libaudiopolicymanagercustom`) is built.

---

## Seccomp Policy for mediaCodec

### common/seccomp_policy/mediacodec.policy (1-10)

```policy
# allow syscalls for mediaCodec
pselect6: 1
eventfd2: 1
sendto: 1
recvfrom: 1
_llseek: 1
sysinfo: 1
getcwd: 1
getdents64: 1
```

Seccomp policy for mediaCodec, allowing `pselect6`, `eventfd2`, `sendto`, `recvfrom`, `_llseek`, `sysinfo`, `getcwd`, `getdents64`. Installed via the mediaCodec HAL module.

---

## Bluetooth Build Config

### common/bluetooth/bdroid_buildcfg.h (17-24)

```c
#define BTM_DEF_LOCAL_NAME "rksdk"
#define BTA_DM_COD {0x1A,0x01,0x10}
#define BLE_PRIVACY_SPT FALSE
```

Bluetooth build configuration: `BTM_DEF_LOCAL_NAME "rksdk"`, `BTA_DM_COD {0x1A,0x01,0x10}`. Included by the BT vendor binary at compile time.

---

## zmodem File-Transfer Tools

### common/zmodem/rz / sz

Prebuilt zmodem binaries (637KB and 647KB respectively), copied to `$(TARGET_COPY_OUT_VENDOR)/bin/rz` and `$(TARGET_COPY_OUT_VENDOR)/bin/sz`. Used for file transfer via ADB sideload in userdebug/eng builds.

---

## Samba File-Sharing (Box-Only)

### common/samba/rk31_samba.mk (1-8)

```makefile
ifeq ($(strip $(TARGET_BOARD_PLATFORM_PRODUCT)),box)
    PRODUCT_PACKAGES +=         rksmbd         rksmbpasswd         stopsamba.sh         smb.conf         smbusers         smbpasswd
endif
```

Copies `rksmbd`, `rksmbpasswd`, `stopsamba.sh`, `smb.conf`, `smbusers`, `smbpasswd` to `system/bin` and `system/etc`. Only included when `TARGET_BOARD_PLATFORM_PRODUCT` is "box" (see `device/rockchip/common/device.mk:693-704`). **Dead on Gen2 tablet**.

---

## Loader and Flash Image Tools

### common/loader/misc_loadercmd.img (49152 bytes)

Loader command image. Not directly installed in the Android build; used by Rockchip tools for flashing loader bins.

### common/flash_img/flash_img.sh (1-9)

```sh
#!/bin/sh
flash_if_path=$(getprop vendor.flash_if_path)
flash_of_path=$(getprop vendor.flash_of_path)
dd if=$flash_if_path of=$flash_of_path
setprop flash.success 1
```

Shell script that reads `vendor.flash_if_path` and `vendor.flash_of_path` props and runs `dd` to copy between them. Sets `setprop flash.success 1`. Used for firmware flashing workflows.

---

## avb_test_keys and radical_update

### common/avb_test_keys/*.pem / .bin

Test RSA/ECDSA keys and ATX metadata/permanent attributes certificates. Referenced by `avb.mk:25` (`BOARD_AVB_KEY_PATH ?= ...`). Since `BOARD_AVB_ENABLE ?= false` (`common/BoardConfig.mk:58`), these keys are **NOT** used to sign any images for Gen2. The references are dead code.

### radical_update

Radical update partition (ext4, `/dev/block/by-name/radical_update` mounted at `/radical_update`) exists in the `recovery.fstab` and is used for OTA loader updates. The directory `device/rockchip/common/radical_update/` holds x509 certificates for signing.

---

## wifi_bt_common.mk (1-60)

```makefile
BOARD_CONNECTIVITY_VENDOR := Rockchip
BOARD_CONNECTIVITY_MODULE := ap6xxx
# For Broadcom wlan:
WPA_SUPPLICANT_DRIVER := NL80211
WPA_SUPPLICANT_VERSION := VER_0_8_X
BOARD_WLAN_DEVICE := bcmdhd
# firmware paths for STA/P2P/AP...
BOARD_HAVE_BLUETOOTH := true
BOARD_HAVE_BLUETOOTH_BCM := true
BOARD_HAVE_BLUETOOTH_RTK := true
# Bluetooth bdroid config dir points to device/rockchip/$(TARGET_BOARD_PLATFORM)/bluetooth
```

Sets `BOARD_CONNECTIVITY_VENDOR := Rockchip`, `BOARD_CONNECTIVITY_MODULE := ap6xxx`. For Broadcom wlan: `WPA_SUPPLICANT_DRIVER := NL80211`, `WPA_SUPPLICANT_VERSION := VER_0_8_X`, `BOARD_WLAN_DEVICE := bcmdhd`, firmware paths for STA/P2P/AP. `BOARD_HAVE_BLUETOOTH := true`, `BOARD_HAVE_BLUETOOTH_BCM := true`, `BOARD_HAVE_BLUETOOTH_RTK := true`. Bluetooth bdroid config dir points to `device/rockchip/$(TARGET_BOARD_PLATFORM)/bluetooth`.

The BCM43455-class SDIO WiFi/BT device used by RadxaRock5BGen2 sets the properties `ro.wifi.sleep.power.down` and `persist.bt.power.down`. Gen2 explicitly sets these:

- `ro.wifi.sleep.power.down=true` (RadxaRock5BGen2.mk:48)
- `persist.bt.power.down=true` (RadxaRock5BGen2.mk:50)

---

## gralloc.device.mk (1-158)

Configures Mali GRALLOC options (AFBC support, DMA heap, compound page heap, initialisation flags). The SoONG arm_gralloc namespace maps these to SoONG_CONFIG_arm_gralloc variables. `TARGET_RK_GRALLOC_VERSION := 4` (from `rk3588/BoardConfig.mk:37`) selects the v4 path: installs `android.hardware.graphics.allocator@4.0-impl-$(BOARD_VENDOR_GPU_PLATFORM)`, `android.hardware.graphics.mapper@4.0-impl-$(BOARD_VENDOR_GPU_PLATFORM)`, and `android.hardware.graphics.allocator@4.0-service`. The v2.0 path installs `gralloc.$(TARGET_BOARD_HARDWARE)` and `mapper@2.0-impl-2.1` instead.

### RadxaRock5BGen2.mk:47-52

```makefile
PRODUCT_PROPERTY_OVERRIDES +=     ro.sf.lcd_density=280     vendor.radxa.display.init=8-0001-1011-2021-3000-4000-5000-6000-7031     ro.wifi.sleep.power.down=true     persist.wifi.sleep.delay.ms=0     persist.bt.power.down=true     vendor.hwc.device.primary=HDMI-A,DP     vendor.hwc.device.extend=DSI
```

Sets `ro.sf.lcd_density=280` (HDMI primary, DSI extension), `vendor.radxa.display.init=8-0001-1011-2021-3000-4000-5000-6000-7031` (8 connectors, HDMI/DP primary, DSI extend), `ro.wifi.sleep.power.down=true`, `persist.wifi.sleep.delay.ms=0`, `persist.bt.power.down=true`, `vendor.hwc.device.primary=HDMI-A,DP`, `vendor.hwc.device.extend=DSI`.

---

## GEN2 FACTS ESTABLISHED

- The 3 permissions XMLs (`android.hardware.ram.low`, `rockchip.software.audio`, `rockchip.software.display`) are installed into `$(TARGET_COPY_OUT_VENDOR)/etc/permissions` and control `PackageManager.hasSystemFeature()` results; `android.hardware.ram.low` is generally not set on RK3588-class devices with >1GB RAM.
- `BOARD_NFC_SUPPORT := false` in `rk3588/BoardConfig.mk:72` gates off the entire NFC install block (`android.hardware.nfc.xml`, `android.hardware.nfc.hce.xml`, and all `libnfc` config/firmware files) as dead code for Gen2.
- `TARGET_RK_GRALLOC_VERSION := 4` in `rk3588/BoardConfig.mk:37` selects the GRALLOC v4 path, installing the `@4.0` allocator and mapper instead of the v2.0/2.1 alternatives; the Mali-G610 GPU on RK3588 requires the v4 HALs.
- `wifi_bt_common.mk` together with `RadxaRock5BGen2.mk` sets the BCM43455-class SDIO WiFi/BT firmware paths and enables the properties `ro.wifi.sleep.power.down=true` and `persist.bt.power.down=true`; these properties cause the WiFi and BT radio to power down completely when not in use, reducing idle power consumption on the Gen2 tablet.
- `avb_test_keys` and the associated `avb.mk` references are dead code because `BOARD_AVB_ENABLE ?= false` (`common/BoardConfig.mk:58`, also commented out in `rk3588/BoardConfig.mk:26`). No AVB signing occurs for Gen2 images.
- The `radical_update` partition (ext4, `/dev/block/by-name/radical_update` mounted at `/radical_update`) exists in `recovery.fstab` for RadxaRock5BGen2 and is used for OTA loader updates; the directory holds x509 certificates for signing.
- `samba` (`rk31_samba.mk`) is gated behind `TARGET_BOARD_PLATFORM_PRODUCT := box` and is dead on the Gen2 tablet platform.
- `cgroups.json` + `task_profiles.json` configure scheduler tune profiles (`STuneBoost`, `STunePreferIdle`, performance vs power profiles) that the Android scheduler applies based on app state; these are active on Gen2.

---

## OPEN QUESTIONS

1. **The `android.hardware.ram.low` feature**: On RadxaRock5BGen2, is the RAM amount ≤1GB or >1GB? The feature flag is not set in the current BoardConfig, but if a low-RAM variant is built, the `PRODUCT_COPY_FILES` entry and the `PackageManager.hasSystemFeature()` behavior would need verification. Would need to check the actual RAM configuration of the target device.

2. **The exact mechanism** by which `ro.wifi.sleep.power.down` and `persist.bt.power.down` properties interact with the kernel's WiFi/Bluetooth SDIO power saving: the properties are set in `RadxaRock5BGen2.mk` but the kernel-level fw driver behavior for the BCM43455 is not described in the `common/` files. Would need to inspect the kernel DTS and firmware files.

3. **Whether the zmodem binaries** (`rz`, `sz`) are actually used in the Gen2 build flow or are leftover from a generic Rockchip config; they are copied for userdebug/eng builds but there is no explicit flag controlling their inclusion.

4. **The `rockchip.software.audio` and `rockchip.software.display` permission XMLs**: are there any additional Hal components (beyond AudioSettings and DrmDisplay) that consume these features? The XMLs are minimal (single feature declaration each); any other consumers would be in `vendor/rockchip/` or `hardware/rockchip/` which are out of scope for this session.
