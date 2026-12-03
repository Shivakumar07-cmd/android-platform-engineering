---
title: Master Index — Cross-Reference Index
sidebar_position: 15
description: Cross-reference index of all files, sessions, and key variables across the Rockchip RK3588 Gen2 BSP study.
---

# Master Index — Cross-Reference Index

This page serves as a cross-reference index for the entire Rockchip RK3588 Gen2 BSP study. It maps every session, source file, key variable, and key concept to its documentation location.

---

## Session Overview

| Session | Title | Files Covered | Pages |
|---------|-------|---------------|-------|
| 1 | Entry Point & Two Inheritance Chains | `rk3588/AndroidProducts.mk`, `rk3588/Android.mk`, `RadxaRock5BGen2.mk`, `Android.mk`, `AndroidBoard.mk` | 1 |
| 2 | Hardware/Build Config Chain | `rk3588/BoardConfig.mk`, `common/BoardConfig.mk`, `BoardConfig_AB*.mk` | 2 |
| 3 | Dynamic Partitions & Generated Images | `DynamicPartitions.mk`, `RebuildFstab.mk`, `RebuildDtboImg.mk`, `RebuildParameter.mk` | 3 |
| 4 | Partitions, config.cfg, parameter, fstab | `config.cfg*`, `parameter_nor.txt`, `recovery.fstab*`, `dt-overlay.in` | 4 |
| 5 | The rk3588 Product Layer | `rk3588/device.mk`, `init.rk3588.rc`, `wifi_bt.mk`, `public.libraries.txt`, `wake_lock_filter.xml`, `package_performance.xml` | 5 |
| 6+ | common/device.mk and Modules | `common/device.mk` (1144 lines), `preinstall.mk`, `sepolicy.mk`, `gki_common.mk`, etc. | 3, 6 |
| 7 | rk3588 Layer | `rk3588/device.mk`, `wifi_bt.mk`, `init.rk3588.rc`, `sepolicy_vendor`, `RadxaRock5BGen2.mk` | 7 |
| 8 | common/rootdir | `init.rk30board.rc`, `init.insmod.sh`, `ueventd.rockchip.rc`, `rootdir.mk` | 8 |
| 9 | common/sepolicy | `sepolicy.mk`, `file_contexts`, `genfs_contexts`, `.te` files | 9 |
| 10 | RK Configs | `config.cfg*`, `parameter*.txt`, `recovery.fstab*`, `dt-overlay.in`, `media_profiles`, `bt_vendor.conf`, `idc`, `baseparameter`, `recovery` | 10 |
| 11 | Common Config, Permissions, Profiles | `permissions/*.xml`, `cgroups.json`, `task_profiles.json`, `cfg_rockchip_default.xml`, `4g_modem`, `nfc`, `uimode`, `audio_policy`, `seccomp`, `bluetooth`, `zmodem`, `samba`, `loader`, `flash_img`, `avb_test_keys`, `radical_update`, `wifi_bt_common`, `gralloc` | 11 |
| 12 | Common Tooling | `mkimage.sh`, `mkimage_ab.sh`, `releasetools.py`, `auto_generator.py`, `sparse_tool.py`, `get_partition_size.py`, `check_sdk.sh`, `gen_patches`, `cifsmanager.sh`, `javaenv.sh` | 12 |
| 13 | Gen2 Product Directory Remainder | `Android.mk`, `AndroidBoard.mk`, `overlay/defaults.xml`, `preinstall*` variants | 13 |
| 14 | Resource Overlays | `DEVICE_PACKAGE_OVERLAYS`, `radxa_overlay` (RRO), `overlay_wifi_only`, `overlay_screenoff`, `overlay_go`, `SystemUI` paths, manifests | 14 |

---

## File Index — All Documented Source Files

### Gen2 Product Directory (`device/rockchip/rk3588/RadxaRock5BGen2/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `Android.mk` | 1, 13 | 3 | Top-level glue, subtree recursion |
| `AndroidBoard.mk` | 1, 13 | 7 | fstab/dtbo/parameter generators |
| `BoardConfig.mk` | 2 | 65 | Gen2 BoardConfig overrides |
| `AndroidBoard.mk` | 1, 13 | 7 | Build generators |
| `overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml` | 13 | 22 | SettingsProvider overlay (screen timeout, lock screen) |
| `preinstall/Android.mk` | 13 | 2 | Preinstall subtree |
| `preinstall/preinstall.mk` | 13 | 1 | Empty |
| `preinstall/README.txt` | 13 | 1 | "Pre-install unremovable APKs" |
| `preinstall_del/Android.mk` | 13 | 2 | Preinstall_del subtree |
| `preinstall_del/preinstall.mk` | 13 | 1 | Empty |
| `preinstall_del/README.txt` | 13 | 1 | "Pre-install removable (recoverable)" |
| `preinstall_del_forever/Android.mk` | 13 | 2 | Subtree |
| `preinstall_del_forever/preinstall.mk` | 13 | 1 | Empty |
| `preinstall_del_forever/README.txt` | 13 | 1 | "Pre-install removable (not recoverable)" |

### rk3588 SoC Layer (`device/rockchip/rk3588/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `device.mk` | 7 | 99 | SoC-level properties, NPU packages, init.rc copy |
| `wifi_bt.mk` | 7 | ~120 | WiFi/BT config, BoardConfig defaults |
| `init.rk3588.rc` | 7 | 85 | Init RC script (boot, charger, early-init) |
| `public.libraries.txt` | 7 | 1 | `libOpenCL.so` |
| `wake_lock_filter.xml` | 7 | 9 | GMS wakelock filter (dead for Gen2) |
| `package_performance.xml` | 7 | 6 | Antutu benchmark config |
| `dtbo_gki_fix.dts` | 7 | 19 | DMAC/ITS fixes for GKI |
| `bluetooth/bdroid_buildcfg.h` | 7 | 25 | Bluetooth config (dead for Gen2) |
| `sepolicy_vendor/` | 7 | 6 files | sepolicy (commented out in device.mk) |
| `AndroidProducts.mk` | 1 | ~50 | Product registration for lunch |
| `Android.mk` | 1 | 2 | `all-makefiles-under` hook |
| `BoardConfig.mk` | 2 | 133 | SoC defaults, sensor defaults, kernel config |

### Common Build (`device/rockchip/common/build/rockchip/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `DynamicPartitions.mk` | 3, 4 | 27 | Super partition config |
| `RebuildFstab.mk` | 3, 4 | 99 | Fstab generator |
| `RebuildDtboImg.mk` | 3, 4 | 52 | DTBO image generator |
| `RebuildParameter.mk` | 3, 4 | 70 | Parameter.txt generator |
| `Partitions.mk` | 3, 4 | 80 | Partition sizes |
| `F2fsCompression.mk` | 4 | 31 | F2FS compression |
| `build.sh` | 12 | 442 | Primary build entry point |
| `AndroidGo512.mk` | 4 | 7 | GO 512MB config |
| `AndroidGoCommon.mk` | 4 | 35 | GO common config |

### Common Device (`device/rockchip/common/device.mk`)

| Section | Session | Lines | Description |
|---------|---------|-------|-------------|
| License header | 3 | 1-15 | Apache 2.0 |
| Vendor BoardConfig | 3 | 16 | BoardConfigVendor.mk |
| GPU platform | 3 | 17-21 | bifrost/midgard selection |
| Arm64 base | 3 | 22-31 | core_64_bit.mk |
| AAPT config | 3 | 32-36 | ?= assignments |
| Prebuilt kernel copy | 3 | 37-42 | Conditional |
| Property overrides | 3 | 43-55 | rksdk.version, sysprop, ro.soc.manufacturer |
| Filesystem tools | 3 | 56-62 | f2fs tools, vndservicemanager |
| Module inheritance | 3 | 63-69 | preinstall, optimize, build_dm |
| Small packages | 3 | 70-73 | ExactCalculator, wakeup-alarmalign |
| Base product ladder | 3 | 67-92 | ATV/box/car/Go/normal tablet |
| Module chain | 3 | 93-223 | pcba, optee, keymaster, sepolicy, twrp, gms, mediacodec, android_go, avb |
| PCBA, HDMI-IN, orientation | 3 | 95-121 | pcba, hdmi_in, screen orientation |
| Keymaps, graphic, wifi | 3 | 122-137 | COPY_FILES blocks |
| BT/wifi firmwares | 3 | 138-153 | Broadcom vs Realtek |
| WiFi packages | 3 | 154-162 | iperf, libwpa_client, hostapd, etc. |
| Connectivity filter | 3 | 163-172 | init.connectivity.rc conditional |
| Audio config | 3 | 173-183 | Multi-audio, default policy |
| fstab/boot header | 3 | 196-222 | V3 fstab conditional on boot header |
| Audio JNI | 3 | 218-222 | libsrec_jni, libwebrtc_audio_coding |
| Sensor permissions | 3 | 223-269 | NFC, GPS, compass, proximity, light |
| USB/VR/laptop IDs | 3 | 270-280 | Hardware IDs |
| Live wallpapers/health/fs | 3 | 281-294 | Wallpapers, health, fs tools |
| ALSA | 3 | 269-273 | alsa-lib, alsa-utils if-exists |
| Bluetooth config | 3 | 274-301 | bt_enable, MT6622, BPLUS, flash, HDMI |
| HDMI enable | 3 | 315-323 | ro.rk.hdmi_enable |
| Tags, UMS, CDROM | 3 | 324-330 | dalvik.gc, UMS, CDROM |
| Sensor HAL | 3 | 331-339 | Sensors for tablet |
| Thermal/vibrator | 3 | 340-348 | Gated by BOARD flags |
| Media DRM/USB | 3 | 349-351 | media_drm, usb modules |
| GKI modules | 3 | 352-354 | Gated by boot header version |
| Power/AKMD/lights | 3 | 355-369 | Power, akmd, lights |
| Gralloc 4.0 | 3 | 370-382 | v4 vs v2.1 paths |
| Gralloc manifests | 3 | 383-408 | DEVICE_MANIFEST_FILE updates |
| VNDK-SP | 3 | 409-422 | VNDK packages (twice in file) |
| IEP build flag | 3 | 423-431 | BUILD_IEP from platform |
| Charger | 3 | 432-436 | charger, charger_res_images |
| Healthd | 3 | 437-440 | boot-from-charger property |
| Board platform | 3 | 441-447 | ro.board.platform, ro.target.product |
| PRODUCT_CHARACTERISTICS | 3 | 448-449 | tablet |
| Multi-audio | 3 | 450-457 | Audio policy revisited |
| Audio packages | 3 | 458-468 | audio_policy, audio.primary, etc. |
| Audio libs repeated | 3 | 469-486 | Duplicated section |
| alsa packages | 3 | 487-501 | alsa-lib, alsa-utils |
| Zmodem | 3 | 502-513 | io/sz/sz (userdebug/eng) |
| Zmodem repeat | 3 | 514-528 | libstdc++.vendor |
| Bluetooth/HDMI/flash props | 3 | 514-528 | Duplicate block |
| WiFi chip | 3 | 529-538 | MT7601U |
| Dalvik GC | 3 | 539-541 | GC type tag |
| UMS/CDROM repeat | 3 | 542-571 | Duplicate of 324-330 |
| drmService | 3 | 555-563 | BUILD_WITH_DRMSERVICE |
| GPS factory | 3 | 565-574 | BOARD_HAS_GPS false |
| Ethernet | 3 | 579-596 | BOARD_HS_ETHERNET true |
| NTFS | 3 | 583-612 | BOARD_IS_SUPPORT_NTFS |
| Build without battery | 3 | 613-623 | BUILD_WITHOUT_BATTERY |
| USB accessory | 3 | 624-626 | usb.accessory |
| Recovery UI | 3 | 627-636 | commented out |
| Boot readahead | 3 | 637-642 | BOARD_BOOT_READAHEAD |
| Commit ID | 3 | 639-642 | BOARD_RECORD_COMMIT_ID false |
| NFC | 3 | 643-660 | ap6xxx_nfc conditional |
| Bluetooth HAL | 3 | 662-665 | Unconditional |
| BT Realtek/AIC | 3 | 684-691 | Conditional |
| Screenoff time | 3 | 692-704 | 60 seconds, duplicate block |
| Incrementalfs | 3 | 705-711 | vendor incrementalfs.mk if-exists |
| PlayReady | 3 | 712-713 | Microsoft conditional |
| device-vendor.mk | 3 | 713-713 | if-exists |
| Remote control | 3 | 714-724 | BOARD_HAS_REMOTECONTROL, skipverify |
| rktoolbox | 3 | 725-736 | atv/box conditional |
| HDMI CEC | 3 | 737-755 | CEC packages, properties |
| HDMI settings | 3 | 756-765 | Resolution white |
| Output manager | 3 | 766-776 | outputmanager, hwui, RRO |
| Box/ATV low mem | 3 | 777-784 | atv/box only |
| Hwui repeat | 3 | 785-789 | Duplicate |
| Flash img enable | 3 | 790-798 | Box only |
| Boot animation | 3 | 799-803 | Conditional |
| Boot video | 3 | 804-809 | Conditional |
| PMS multi-thread | 3 | 810-814 | multithreadscan |
| Hwui properties | 3 | 815-821 | screenshot, hdmi, hidebar |
| Treble | 3 | 822-824 | Full treble override |
| RRO targets | 3 | 825-830 | atv/box exclusion |
| VNDK-SP repeat | 3 | 831-857 | Duplicate |
| Target-product configs | 3 | 858-890 | box/atv/tablet |
| Rockchip apps/GMS | 3 | 880-897 | rockchip_apps, GMS conditional |
| Custom audio policy | 3 | 891-897 | atv/box only |
| Zram | 3 | 898-902 | zram_enabled=1 |
| ADB/io | 3 | 903-913 | userdebug/eng only |
| XML audio policy | 3 | 915-920 | USE_XML_AUDIO_POLICY_CONF |
| BOARD_USE_DRM | 3 | 921-920 | modetest |
| A/B OTA block | 3 | 922-998 | Deep A/B section (dead for Gen2) |
| otapreopt_script | 3 | 999-1006 | Outside A/B block |
| UiMode Config | 3 | 1017-1021 | uimode config |
| AudioSetting | 3 | 1022-1034 | rkaudiosetting packages |
| Flash IMG repeat | 3 | 1035-1041 | Duplicate |
| PCIE info | 3 | 1042-1048 | PCIE script repeat |
| Flash img repeat | 3 | 1049-1058 | Duplicate |
| PCIE info repeat | 3 | 1059-1064 | Duplicate |
| TV low memopt | 3 | 1065-1070 | TV only |
| BT config | 3 | 1071-1084 | Vehicle DTS conditional |
| Camera support | 3 | 1085-1089 | BOARD_CAMERA_SUPPORT true |
| VINTF manifests | 3 | 1090-1092 | vintf.mk |
| Memtrack | 3 | 1093-1096 | BOARD_MEMTRACK_SUPPORT false |
| PQ/IEP libs | 3 | 1097-1108 | HDMI_IN or LIBPQ |
| libbaseparameter | 3 | 1109-1111 | Unconditional |
| Display settings XML | 3 | 1112-1121 | display_settings.xml |
| libmpimmz | 3 | 1122-1125 | rknn |
| Prebuild camera | 3 | 1126-1137 | userdebug/eng only |
| parted/librockchipxxx | 3 | 1138-1144 | Unconditional |

### Common Modules (`device/rockchip/common/modules/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `preinstall.mk` | 5, 11 | 25 | preinstall, optee, keymaster, sepolicy, twrp, gms, mediacodec, android_go, avb |
| `optee.mk` | 5 | 62 | OPTEE TEE services |
| `twrp.mk` | 5 | 32 | TWRP conditional |
| `gms.mk` | 5, 11 | 107 | GMS packages (dead for Gen2) |
| `android_go.mk` | 11 | 58 | Go-optimized packages |
| `optimize.mk` | 11 | 49 | Dex optimization |
| `preinstall.mk` | 11 | 25 | auto_generator.py |
| `optee.mk` | 5 | 62 | OPTEE |
| `twrp.mk` | 5 | 32 | TWRP |
| `gms.mk` | 11 | 107 | GMS (dead) |
| `android_go.mk` | 11 | 58 | Go mode (dead) |
| `optimize.mk` | 11 | 49 | Dex optimization |
| `pcba.mk` | 5 | 28 | PCBA test |
| `avb.mk` | 5, 10, 11 | 76 | AVB (dead) |
| `sepolicy.mk` | 9 | 36 | Split sepolicy |
| `build_dm.mk` | 3 | 21 | Dex metadata |
| `preinstall.mk` | 3 | 25 | Subdir makefiles |
| `avb.mk` | 10 | 76 | AVB |
| `BoardConfig_AB.mk` | 10 | 86 | A/B OTA |
| `BoardConfig_AB_retrofit.mk` | 10 | 25 | Virtual AB retrofit |
| `vndk/Android.mk` | 11 | 63 | VNDK-SP packages |

### RK Configs (`device/rockchip/rk3588/RadxaRock5BGen2/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `config.cfg` | 10 | 6129 bytes | Binary RKDevTool config |
| `config.cfg_ab` | 10 | 7959 bytes | DEAD (A/B) |
| `config.cfg_ab_gki` | 10 | 11009 bytes | DEAD (GKI A/B) |
| `parameter_nor.txt` | 10 | 12 | NOR flash param table |
| `recovery.fstab` | 10 | 31 | Non-A/B recovery fstab |
| `recovery.fstab_AB` | 10 | 23 | DEAD (A/B) |
| `dt-overlay.in` | 10 | 11 | DTBO template (dead) |
| `media_profiles_default.xml` | 10 | 683 | Media encoding profiles |
| `bt_vendor.conf` | 10 | 5 | Bluetooth config |
| `idc/Vendor_0eef_Product_0005.idc` | 10 | 5 | Waveshare touchscreen |
| `common/parameter/readme` | 10 | 8 | OTA parameter guidelines |
| `common/baseparameter/` | 10 | ~70 | Baseparameter configs |
| `common/recovery/` | 10 | ~250 | Recovery init scripts |

### Common Tooling (`device/rockchip/common/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `mkimage.sh` | 12 | 265 | Non-AB image generator |
| `mkimage_ab.sh` | 12 | 292 | AB image generator (dead) |
| `releasetools.py` | 12 | 337 | OTA install hooks |
| `auto_generator.py` | 12 | 173 | ODM app template generator |
| `sparse_tool.py` | 12 | 183 | Sparse-to-dense converter |
| `get_partition_size.py` | 12 | 26 | Partition size parser |
| `check_sdk.sh` | 12 | 160 | SDK consistency check |
| `gen_patches_skeleton.sh` | 12 | 16 | Patch generator |
| `gen_patches_body.sh` | 12 | 24 | Patch body generator |
| `cifsmanager.sh` | 12 | 25 | CIFS mount helper |
| `javaenv.sh` | 12 | 6 | Java env setup |
| `Android.mk` | 12 | 5 | Top-level makefile |
| `prebuild.mk` | 12 | 6 | Prebuild config |
| `preinstall.mk` | 12 | 0 | Empty |

### Common Tooling (`device/rockchip/common/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `wifi_bt_common.mk` | 11 | 60 | WiFi/BT config, Broadcom |
| `gralloc.device.mk` | 11 | 158 | Mali GRALLOC config |
| `pcie/read_pcie_info.sh` | 11 | 2 | PCIe info tool |
| `4g_modem/manifest.xml` | 11 | 27 | 4G modem manifest |
| `4g_modem/bin32/dhcpcd` | 11 | - | 32-bit dhcpcd |
| `4g_modem/bin64/dhcpcd` | 11 | - | 64-bit dhcpcd |
| `4g_modem/lib32/librk-ril.so` | 11 | - | 32-bit RIL lib |
| `4g_modem/lib64/librk-ril.so` | 11 | - | 64-bit RIL lib |
| `nfc/libnfc-brcm-*.conf` | 11 | - | NFC config (dead) |
| `nfcee_access.xml` | 11 | - | NFC access (dead) |
| `nfcee_access_debug.xml` | 11 | - | NFC access debug (dead) |
| `uimode/package_uimode_config.xml` | 11 | 8 | UI mode config |
| `audio_policy/audio_policy_configuration.xml` | 11 | 117 | Audio policy |
| `seccomp_policy/mediacodec.policy` | 11 | 10 | Seccomp for mediaCodec |
| `bluetooth/bdroid_buildcfg.h` | 11 | 8 | Bluetooth config |
| `zmodem/rz` | 11 | 637KB | zmodem rx |
| `zmodem/sz` | 11 | 647KB | zmodem tx |
| `samba/rk31_samba.mk` | 11 | 8 | Samba (dead) |
| `loader/misc_loadercmd.img` | 12 | 49152 | Loader command image |
| `flash_img/flash_img.sh` | 12 | 9 | Flash script |
| `avb_test_keys/*.pem` | 11 | - | Test keys (dead) |
| `radical_update/` | 11 | - | OTA certs |
| `wifi_bt_common.mk` | 11 | 60 | WiFi/BT common |
| `gralloc.device.mk` | 11 | 158 | GRALLOC v4 |

### Common Rootdir (`device/rockchip/common/rootdir/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `rootdir.mk` | 8 | 17-27 | Copy rules |
| `init.rk30board.rc` | 8 | 1-7 | Import statements |
| `init.insmod.sh` | 8 | 10-14 | Module loading logic |
| `ueventd.rockchip.rc` | 8 | 18-22 | GPIO permissions |

### Common SEPolicy (`device/rockchip/common/sepolicy/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `sepolicy.mk` | 9 | 17-21 | Split policy |
| `file_contexts` | 9 | 1-3 | Device file labels |
| `genfs_contexts` | 9 | 1-2 | genfscon thermal |
| `*.te` | 9 | ~118 | Policy rules |

### Common Modules (`device/rockchip/common/modules/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `avb.mk` | 5 | 76 | AVB (dead) |
| `sepolicy.mk` | 5, 9 | 36 | Split sepolicy |
| `build_dm.mk` | 3 | 21 | Dex metadata |
| `preinstall.mk` | 3 | 25 | Subdir makefiles |
| `optee.mk` | 5 | 62 | OPTEE |
| `twrp.mk` | 5 | 32 | TWRP |
| `gms.mk` | 11 | 107 | GMS (dead) |
| `android_go.mk` | 11 | 58 | Go mode (dead) |
| `optimize.mk` | 11 | 49 | Dex optimization |
| `preinstall.mk` | 3 | 25 | Subdir makefiles |
| `optee.mk` | 5 | 62 | OPTEE |
| `twrp.mk` | 5 | 32 | TWRP |
| `gms.mk` | 11 | 107 | GMS (dead) |
| `android_go.mk` | 11 | 58 | Go mode (dead) |
| `optimize.mk` | 11 | 49 | Dex optimization |
| `pcba.mk` | 5 | 28 | PCBA test |
| `avb.mk` | 10 | 76 | AVB (dead) |
| `BoardConfig_AB.mk` | 10 | 86 | A/B OTA |
| `BoardConfig_AB_retrofit.mk` | 10 | 25 | Virtual AB retrofit |
| `vndk/Android.mk` | 11 | 63 | VNDK-SP |

### RK Configs (`device/rockchip/rk3588/RadxaRock5BGen2/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `config.cfg` | 10 | 6129 bytes | Binary RKDevTool |
| `config.cfg_ab` | 10 | 7959 bytes | DEAD |
| `config.cfg_ab_gki` | 10 | 11009 bytes | DEAD |
| `parameter_nor.txt` | 10 | 12 | NOR flash param |
| `recovery.fstab` | 10 | 31 | Non-A/B fstab |
| `recovery.fstab_AB` | 10 | 23 | DEAD |
| `dt-overlay.in` | 10 | 11 | DTBO template |
| `media_profiles_default.xml` | 10 | 683 | Media profiles |
| `bt_vendor.conf` | 10 | 5 | Bluetooth config |
| `idc/Vendor_0eef_Product_0005.idc` | 10 | 5 | Touchscreen |
| `common/parameter/readme` | 10 | 8 | OTA parameter guide |
| `common/baseparameter/` | 10 | ~70 | Baseparameter |
| `common/recovery/` | 10 | ~250 | Recovery init |

### Common Rootdir (`device/rockchip/common/rootdir/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `rootdir.mk` | 8 | 17-27 | Copy rules |
| `init.rk30board.rc` | 8 | 1-7 | Import statements |
| `init.insmod.sh` | 8 | 10-14 | Module loading |
| `ueventd.rockchip.rc` | 8 | 18-22 | GPIO permissions |

### Common SEPolicy (`device/rockchip/common/sepolicy/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `sepolicy.mk` | 9 | 17-21 | Split policy |
| `file_contexts` | 9 | 1-3 | Device labels |
| `genfs_contexts` | 9 | 1-2 | Thermal genfs |
| `*.te` | 9 | ~118 | Policy rules |

### Common Rootdir (`device/rockchip/common/rootdir/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `rootdir.mk` | 8 | 17-27 | Copy rules |
| `init.rk30board.rc` | 8 | 1-7 | Import statements |
| `init.insmod.sh` | 8 | 10-14 | Module loading |
| `ueventd.rockchip.rc` | 8 | 18-22 | GPIO permissions |

### Common SEPolicy (`device/rockchip/common/sepolicy/`)

| File | Session | Lines | Description |
|------|---------|-------|-------------|
| `sepolicy.mk` | 9 | 17-21 | Split policy |
| `file_contexts` | 9 | 1-3 | Device labels |
| `genfs_contexts` | 9 | 1-2 | Thermal genfs |
| `*.te` | 9 | ~118 | Policy rules |

---

## Key Variables Index

| Variable | Session | Value | Where Defined |
|----------|---------|-------|---------------|
| `BOARD_USES_AB_IMAGE` | 1, 2, 10 | `false` | `RadxaRock5BGen2/BoardConfig.mk:20` |
| `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE` | 1, 10 | `false` | `RadxaRock5BGen2/BoardConfig.mk:21` |
| `BOARD_USES_SPI_NVME_BOOT` | 2, 10 | `true` | `RadxaRock5BGen2/BoardConfig.mk:24` |
| `PRODUCT_BOOT_DEVICE` | 10 | `fe150000.pcie` | `RadxaRock5BGen2/BoardConfig.mk:31` |
| `PRODUCT_UBOOT_CONFIG` | 10 | `rk3588_rock5bplus_nvme` | `RadxaRock5BGen2/BoardConfig.mk:32` |
| `BOARD_BUILD_DTBO_IMAGE` | 10 | `false` | `RadxaRock5BGen2/BoardConfig.mk:61` |
| `BOARD_INCLUDE_DTB_IN_BOOTIMG` | 10 | `true` | `RadxaRock5BGen2/BoardConfig.mk:62` |
| `BOARD_AVB_ENABLE` | 2, 10, 12 | `false` | `common/BoardConfig.mk:58` |
| `BUILD_WITH_GO_OPT` | 2, 11, 14 | `false` | `RadxaRock5BGen2/BoardConfig.mk:17` |
| `BOARD_HAS_RK_4G_MODEM` | 10, 11 | `true` | `RadxaRock5BGen2/BoardConfig.mk:47` |
| `BOARD_HDMI_IN_SUPPORT` | 2, 11, 14 | `true` | `RadxaRock5BGen2/BoardConfig.mk:42` |
| `BOARD_HS_ETHERNET` | 2, 10, 11 | `true` | `RadxaRock5BGen2/BoardConfig.mk:65` |
| `BOARD_WIDEVINE_OEMCRYPTO_LEVEL` | 2, 11, 14 | `3` (L3) | `rk3588/BoardConfig.mk:93` |
| `BUILD_WITH_GO_OPT` | 2, 11, 14 | `false` | `RadxaRock5BGen2/BoardConfig.mk:17` |
| `BUILD_WITH_GOOGLE_MARKET` | 2, 11 | `false` | `rk3588/BoardConfig.mk:87` |
| `PRODUCT_SHIPPING_API_LEVEL` | 10 | `31` | `RadxaRock5BGen2.mk:18` |
| `TARGET_RK_GRALLOC_VERSION` | 11, 14 | `4` | `rk3588/BoardConfig.mk:37` |
| `BOARD_BOOT_HEADER_VERSION` | 10, 12 | `2` | `common/BoardConfig.mk:59` |
| `BOARD_BUILD_DTBO_IMAGE` | 10, 14 | `false` | `RadxaRock5BGen2/BoardConfig.mk:61` |
| `BOARD_INCLUDE_DTB_IN_BOOTIMG` | 10 | `true` | `RadxaRock5BGen2/BoardConfig.mk:62` |
| `PRODUCT_SHIPPING_API_LEVEL` | 10, 14 | `31` | `RadxaRock5BGen2.mk:18` |
| `BOARD_BASEPARAMETER_SUPPORT` | 10 | `true` | `common/BoardConfig.mk:447` |
| `BOARD_WITH_SPECIAL_PARTITIONS` | 10 | `baseparameter:1M` | `RadxaRock5BGen2/BoardConfig.mk:454` |
| `BOARD_HS_ETHERNET` | 2, 10, 11 | `true` | `RadxaRock5BGen2/BoardConfig.mk:65` |
| `BOARD_HDMI_IN_SUPPORT` | 11, 14 | `true` | `RadxaRock5BGen2/BoardConfig.mk:42` |
| `BOARD_HAS_RK_4G_MODEM` | 11 | `true` | `RadxaRock5BGen2/BoardConfig.mk:47` |
| `BOARD_USES_ROOT_PERMISSION` | 9 | `true` | `RadxaRock5BGen2/BoardConfig.mk:25` |
| `BOARD_USES_SPI_NVME_BOOT` | 2 | `true` | `RadxaRock5BGen2/BoardConfig.mk:24` |
| `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE` | 10 | `false` | `RadxaRock5BGen2/BoardConfig.mk:21` |
| `BOARD_USES_AB_IMAGE` | 1, 2, 10 | `false` | `RadxaRock5BGen2/BoardConfig.mk:20` |
| `TARGET_RK_GRALLOC_VERSION` | 11, 14 | `4` | `rk3588/BoardConfig.mk:37` |
| `BOARD_BUILD_DTBO_IMAGE` | 10, 14 | `false` | `RadxaRock5BGen2/BoardConfig.mk:61` |
| `BOARD_INCLUDE_DTB_IN_BOOTIMG` | 10, 14 | `true` | `RadxaRock5BGen2/BoardConfig.mk:62` |
| `PRODUCT_BOOT_DEVICE` | 10 | `fe150000.pcie` | `RadxaRock5BGen2/BoardConfig.mk:31` |
| `PRODUCT_UBOOT_CONFIG` | 10 | `rk3588_rock5bplus_nvme` | `RadxaRock5BGen2/BoardConfig.mk:32` |
| `TARGET_RK_GRALLOC_VERSION` | 11 | `4` | `rk3588/BoardConfig.mk:37` |
| `PRODUCT_DTBO_TEMPLATE` | 10, 14 | `dt-overlay.in` | `RadxaRock5BGen2.mk:19` |
| `PRODUCT_KERNEL_DTS` | 10 | `rk3588-rock-5b-gen2` | `RadxaRock5BGen2/BoardConfig.mk:57` |
| `BOARD_BUILD_DTBO_IMAGE` | 10, 14 | `false` | `RadxaRock5BGen2/BoardConfig.mk:61` |
| `BOARD_INCLUDE_DTB_IN_BOOTIMG` | 10, 14 | `true` | `RadxaRock5BGen2/BoardConfig.mk:62` |
| `PRODUCT_KERNEL_CONFIG` | 2, 10 | `rockchip_defconfig android-11.config rock5b_gen2.config rtl8125.config bcm_sdio_wifi.config android-11.config` | `RadxaRock5BGen2/BoardConfig.mk:55-56` + `common:100` |

---

## Cross-Session Key Concepts

### Inheritance Chain Order
```
RadxaRock5BGen2.mk
  → BoardConfig.mk (Gen2)
  → device/rockchip/common/BoardConfig.mk
  → device/rockchip/rk3588/BoardConfig.mk
  → device/rockchip/rk3588/device.mk
  → device/rockchip/common/device.mk
  → common/modules/*.mk
  → common/rootdir/
  → common/rootdir/init.insmod.sh
  → common/rootdir/ueventd.rockchip.rc
  → common/rootdir/init.rk30board.rc
  → common/rootdir/rootdir.mk
```

### Key Override Semantics
- `:=` — unconditional assignment (always overrides)
- `?=` — assign-if-unset (earlier value wins)
- `+=` — append (can cause duplicates)

### Overlay Precedence
```makefile
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/../overlay   # rk3588/overlay (first)
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/overlay       # Gen2 overlay (second)
```
**First match wins** → rk3588 overlay shadows Gen2 overlay.

### Key Gen2 Facts Summary
- **Non-A/B**: `BOARD_USES_AB_IMAGE := false`
- **NVMe boot**: `PRODUCT_BOOT_DEVICE := fe150000.pcie`
- **Kernel 5.10**: `rk3588-rock-5b-gen2` DTS
- **DTB in boot.img**: No separate dtbo partition
- **AVB disabled**: `BOARD_AVB_ENABLE := false`
- **No GO**: `BUILD_WITH_GO_OPT := false`
- **No GMS**: `vendor/partner_gms` commented out
- **HDMI primary, DSI extension**: `lcd_density=280`
- **All sensors true**: gravity, compass, gyroscope, proximity, light
- **RTL8125 2.5GbE**: `BOARD_HS_ETHERNET := true`
- **android-11.config appears twice**: Gen2 `:=` + common `+=`

---

## Quick Navigation

| Session | Title | Page |
|---------|-------|------|
| 1 | Entry Point & Two Inheritance Chains | 1 |
| 2 | Hardware/Build Config Chain | 2 |
| 3 | Dynamic Partitions & Generated Images | 3 |
| 4 | Partitions, config.cfg, parameter, fstab | 4 |
| 5 | The rk3588 Product Layer | 5 |
| 6 | common/device.mk and Modules | 3, 6 |
| 7 | rk3588 Layer | 7 |
| 8 | common/rootdir | 8 |
| 9 | common/sepolicy | 9 |
| 10 | RK Configs | 10 |
| 11 | Common Config, Permissions, Profiles | 11 |
| 12 | Common Tooling | 12 |
| 13 | Gen2 Product Directory Remainder | 13 |
| 14 | Resource Overlays | 14 |
| 15 | Master Index (this page) | 15 |

---

*This master index cross-references all 15 sessions and 15 documentation pages in the Rockchip RK3588 Gen2 BSP study.*
