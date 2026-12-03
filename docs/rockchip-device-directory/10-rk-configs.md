---
title: RK Configs — Bootloader, Partition, Recovery
sidebar_position: 10
description: Line-by-line study of RK3588 Gen2 bootloader, partition, recovery, and device configuration files — config.cfg, parameter.txt, recovery.fstab, dt-overlay.in, media_profiles, bt_vendor.conf, idc, baseparameter, recovery files.
---

# RK Configs — Bootloader, Partition, Recovery Configuration

This page covers the Rockchip RK3588 Gen2 bootloader, partition, recovery, and device configuration files:
- `config.cfg`, `config.cfg_ab`, `config.cfg_ab_gki` — binary RKDevTool configs
- `parameter.txt`, `parameter_nor.txt` — partition tables
- `recovery.fstab`, `recovery.fstab_AB` — recovery fstab tables
- `dt-overlay.in` — DTBO template
- `media_profiles_default.xml` — media encoding profiles
- `bt_vendor.conf` — Bluetooth config
- `idc/Vendor_0eef_Product_0005.idc` — touchscreen calibration
- `common/parameter/readme`, `common/baseparameter/` — baseparameter configs
- `common/recovery/` — recovery init scripts and resources

---

## Why It Matters for Gen2

- **Non-A/B device**: `BOARD_USES_AB_IMAGE := false` (BoardConfig.mk:20) — all `_ab` and `_ab_gki` config files are dead code.
- **NVMe boot**: `PRODUCT_BOOT_DEVICE := fe150000.pcie` when `BOARD_USES_SPI_NVME_BOOT := true` (BoardConfig.mk:31); otherwise `fe2c0000.mmc,fe2e0000.mmc`.
- **Kernel 5.10**, DTS `rk3588-rock-5b-gen2` (BoardConfig.mk:57).
- **DTB in boot.img**: No separate dtbo partition: `BOARD_BUILD_DTBO_IMAGE := false` (BoardConfig.mk:61), `BOARD_INCLUDE_DTB_IN_BOOTIMG := true` (BoardConfig.mk:62). `PRODUCT_DTBO_TEMPLATE` set but never consumed.
- **AVB DISABLED**: `#BOARD_AVB_ENABLE := true` commented out (rk3588/BoardConfig.mk:26), common/BoardConfig.mk:58 defaults `BOARD_AVB_ENABLE ?= false`.
- **No GO**: `BUILD_WITH_GO_OPT := false` selects normal tablet branch (`full_base.mk` + `Launcher3QuickStep`).
- **No GMS**: `vendor/partner_gms` inherit commented out (RadxaRock5BGen2.mk:28).
- **HDMI primary**, DSI extension; `ro.sf.lcd_density=280` (BoardConfig.mk:47).
- `PRODUCT_SHIPPING_API_LEVEL := 31` (Android 12) (RadxaRock5BGen2.mk:18).
- Baseparameter: `BOARD_BASEPARAMETER_SUPPORT ?= true`, v2.0 image, 1 MB partition via `BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M`.
- DynamicPartitions: `BOARD_SUPER_PARTITION_GROUPS := rockchip_dynamic_partitions`, super partition size 5608710144 (non-GO).
- `recovery.fstab` NOT shipped plain; generated from partition table. Generated `fstab.rk30board` differs from `recovery.fstab` in field format and partition coverage.

---

## config.cfg / config.cfg_ab / config.cfg_ab_gki

All three are **binary blobs (UTF-16LE with embedded NUL bytes)** in RKDevTool format, carried over from RK3566 lineage.

- `config.cfg` (6129 bytes) — Opening "CFG" magic, repetitive UTF-16LE patterns. Not parsed at boot; relevant boot config produced by `RebuildParameter.mk` via `parameter.txt`.
- `config.cfg_ab` (7959 bytes) — **DEAD for Gen2** (non-A/B). `_ab` suffix = A/B slot imaging (boot_a/recovery_a). Gen2 skips entirely.
- `config.cfg_ab_gki` (11009 bytes) — **DEAD for Gen2**. No GKI A/B config (non-A/B, no GKI).

---

## parameter_nor.txt (1-12)

NOR flash parameter table for SPI-connected flash chip. Only relevant for bootstrapping; Gen2 primary boot is from NVMe.

```
FIRMWARE_VER: 1.0
MACHINE_MODEL: RK3588
MACHINE_ID: 007
MANUFACTURER: RK3588
MAGIC: 0x5041524B   (0x50='P',0x41='A',0x52='R',0x4B='K' => "RKPK")
ATAG: 0x00200800
MACHINE: 0xffffffff
CHECK_MASK: 0x80
PWR_HLD: 0,0,A,0,1
TYPE: GPT
CMDLINE: mtdparts=rk29xxnand:0x00002800@0x00004000(uboot)
```

Defines one NOR flash partition (uboot at offset 0x4000, size 0x2800 sectors = 5 KB). Distinct from NVMe-derived `parameter.txt` from `RebuildParameter.mk`.

---

## recovery.fstab (1-31) vs recovery.fstab_AB

**recovery.fstab** (non-A/B): Android fs recovery table. Format: `/dev/block/by-name/<name> <mnt_point> <type> <mnt_flags> <fs_mgr_flags>`. No slot-select flags. Covers: user_sd, external_sd, system, vendor, odm, product, system_ext, vendor_dlkm, odm_dlkm, cache, metadata, userdata, cust, custom, radical_update, misc, uboot, charge, resource, parameter, boot, recovery, backup, frp, trust, baseparameter, vbmeta, vendor_boot.

**recovery.fstab_AB**: DEAD. Contains slot-select flags (`wait,slotselect,logical,first_stage_mount`). Gen2 non-A/B → skipped. Omits many partitions from non-A/B fstab.

---

## dt-overlay.in (1-11)

DTS overlay template. `/dts-v1/; /plugin/` directives. Two blocks define reboot/charge/fastboot/loader/normal/recovery mode values (hex constants `0x5242C309` etc.).

**Tension**: `PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-overlay.in` (RadxaRock5BGen2.mk:19) but `BOARD_BUILD_DTBO_IMAGE := false` (BoardConfig.mk:61) prevents dtbo.img generation, and `BOARD_INCLUDE_DTB_IN_BOOTIMG := true` bakes DTB into boot.img. Template is effectively dead.

---

## media_profiles_default.xml (1-683)

CamcorderProfile table defining video/audio encoding capabilities.

**Schema**: MediaSettings > CamcorderProfiles(cameraId) > EncoderProfile(video+audio) > ImageEncoding > ImageDecoding > Camera.

**Video**: codec (h264|h263|m4v), bitRate, width, height, frameRate.
**Audio**: codec (amrnb|amrwb|aac), bitRate, sampleRate, channels (1|2).
**ImageEncoding**: quality levels 90|80|70|60|50|40.
**ImageDecoding**: memCap (e.g., 20000000).

**Repetition compression**: Many EncoderProfile entries repeated with only resolution/bitrate changes (e.g., four "480p" entries, three "timelapse480p" entries).

**RK3588-relevant codecs**: Only h264 present. H.265 (HEVC) and VP9 absent.

---

## bt_vendor.conf (1-5)

Bluetooth vendor config:
- Line 2: `UartPort = /dev/ttyS6`
- Line 5: `FwPatchFilePath = /vendor/etc/firmware/`

Defines UART port for Bluetooth controller and firmware patch file directory.

---

## idc/Vendor_0eef_Product_0005.idc (1-5)

Waveshare 7-inch HDMI touchscreen calibration:
- Line 3: `touch.deviceType = touchScreen`
- Line 4: `touch.orientationAware = 1`
- Line 5: `touch.displayId = local:0`

Defines touch screen type, orientation awareness, and display ID. `Vendor_0eef_Product_0005` = USB VID 0x0eef, PID 0x0005 = Standard Microsystems/Goodix-family touch controller.

---

## common/parameter/readme (1-8)

Guidelines for parameter updates during OTA:
1. Parameter updates only via full OTA package, not differential.
2. Backup partition cannot grow (can only shrink); must erase idb to enlarge.
3. Backup and all prior partitions' size/position must not change; subsequent partitions may be modified/added.
4. User partition may be moved; OTA package must not be placed on internal flash; must use external SD card, or position/size guaranteed unchanged.
5. Recovery partition address cannot change, otherwise recovery becomes unfindable after reboot.

---

## common/baseparameter/

### readme.txt (1-35)
baseparameter.img structure for RK platforms:
- Two disp_info groups, both HDMIA, connector_id 0 and 1.
- overscan_info: all scales = 100%.
- drm_display_mode: hdisplay=1920, vdisplay=1080, vrefresh=60, hsync_start=2008, hsync_end=2052, htotal=2200, vsync_start=1084, vsync_end=1089, vtotal=1125, vscan=0, flags=5, clock=148500.
- framebuffer_info: framebuffer_width=0, framebuffer_height=0, fps=60.
- bcsh_info: brightness=50, contrast=50, saturation=50, hue=50.
- All other parameters are 0.

### Android.mk (1-4)
Minimal: sets LOCAL_PATH and includes all sub-makefiles.

### v2.0/baseparameter.img (1,048,576 bytes)
1 MB prebuilt baseparameter image for RK3588 platforms. Contains two display info groups and calibration data (overscan, drm_display_mode, framebuffer_info, bcsh_info).

### saveBaseParameter/Android.mk (1-23)
Build script for saveBaseParameter executable. Links against libcutils, liblog, libdrm, libutils, libbaseparameter. Sources: baseparameter_utilv1.cpp, baseparameter_utilv2.cpp, main.cpp.

---

## common/recovery/

### Android.mk (1-12)
Builds `librecovery_ui_$(TARGET_PRODUCT)`. Sets `LOCAL_C_INCLUDES`, `LOCAL_SRC_FILES := recovery_ui.cpp`.

### etc/init.rc (1-122)
Init.rc for recovery mode:
- on early-init: sets strict SELinux checking (commented), setcon u:r:init:s0, starts ueventd (commented).
- on init: exports PATH, LD_LIBRARY_PATH, ANDROID_ROOT, ANDROID_DATA, EXTERNAL_STORAGE; creates mounts /mnt/internal_sd, /mnt/external_sd, /mnt/usb_storage, /radical_update; mounts tmpfs on /tmp.
- on fs: creates usb-ffs directories, mounts functionfs adb.
- on late-init: triggers early-fs, fs, post-fs, post-fs-data.
- Services: ueventd, healthd, recovery, console (disabled), adbd (disabled).
- Property actions: on boot sets RockChip volume label, SD roots; on property:sys.powerctl=* triggers powerctl.

### etc/init.bootmode.emmc.rc (1-6)
EMMC bootmode init: sets mmcblk0 read_ahead_kb 2048, mounts ext4 /dev/block/platform/emmc/by-name/cache /cache with noatime,nodiratime,nosuid,nodev,noauto_da_alloc,discard flags.

### etc/init.bootmode.unknown.rc (1-5)
Unknown bootmode init: legacy NAND references. mount ext4 mtd@cache /cache, insmod rk29-ipp.ko.

### res/ (empty directory)
No resources present.

---

## GEN2 FACTS ESTABLISHED

- Non-A/B device: `BOARD_USES_AB_IMAGE := false`. All `_ab`/`_ab_gki` configs dead.
- NVMe boot: `PRODUCT_BOOT_DEVICE := fe150000.pcie` (NVMe) when `BOARD_USES_SPI_NVME_BOOT := true`.
- Kernel 5.10, DTS `rk3588-rock-5b-gen2`.
- DTB in boot.img, no separate dtbo partition: `BOARD_BUILD_DTBO_IMAGE := false`, `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`.
- AVB disabled: `BOARD_AVB_ENABLE` defaults to false.
- No GO: `BUILD_WITH_GO_OPT := false` → full tablet branch.
- No GMS: `vendor/partner_gms` inherit commented out.
- HDMI primary, DSI extension; `ro.sf.lcd_density=280`.
- `PRODUCT_SHIPPING_API_LEVEL := 31` (Android 12).
- Baseparameter v2.0, 1 MB partition via `BOARD_WITH_SPECIAL_PARTITIONS := baseparameter:1M`.
- DynamicPartitions: `BOARD_SUPER_PARTITION_GROUPS := rockchip_dynamic_partitions`, super partition size 5608710144 (non-GO).
- `recovery.fstab` NOT shipped plain; generated `fstab.rk30board` differs in format/coverage.

---

## REAL USAGE

1. **Add data partition**: Edit parameter.txt, add mtdparts entry, rebuild parameter.txt via RebuildParameter.mk, update recovery.fstab.
2. **Change boot order NVMe → eMMC**: BoardConfig.mk: set `BOARD_USES_SPI_NVME_BOOT := false`, `PRODUCT_BOOT_DEVICE := fe2c0000.mmc,fe2e0000.mmc`. Reflash.
3. **Enable AVB**: Uncomment `BOARD_AVB_ENABLE := true` in BoardConfig.mk or common/BoardConfig.mk. Boot image must be AVB-signed.
4. **Add touchscreen calibration**: Add .idc file under idc/, reference in RadxaRock5BGen2.mk via PRODUCT_COPY_FILES.
5. **Modify baseparameter calibration**: Edit baseparameter.img (1 MB) in common/baseparameter/v2.0/ or rebuild via saveBaseParameter Android.mk.

---

## GEN2 FACTS ESTABLISHED

- Non-A/B device: `BOARD_USES_AB_IMAGE := false`. All `_ab`/`_ab_gki` configs dead.
- NVMe boot: `PRODUCT_BOOT_DEVICE := fe150000.pcie` (NVMe) when SPI+NVMe boot enabled.
- Kernel 5.10, DTS `rk3588-rock-5b-gen2`.
- DTB in boot.img, no separate dtbo partition.
- AVB disabled.
- No GO, no GMS.
- HDMI primary, DSI extension; `ro.sf.lcd_density=280`.
- `PRODUCT_SHIPPING_API_LEVEL := 31` (Android 12).
- Baseparameter v2.0, 1 MB partition.
- DynamicPartitions: super partition size 5608710144 (non-GO).
- `recovery.fstab` NOT shipped plain; generated `fstab.rk30board` differs from source.

---

## OPEN QUESTIONS

1. **config.cfg binary interpretation**: Are any parts consumed by Gen2 boot flow, or purely legacy RKDevTool artifact? Check rockdev/Image-RadxaRock5BGen2/config.cfg and U-Boot source.
2. **H.265/VP9 absence in media_profiles_default.xml**: Only H.264 present; HEVC/VP9 absent. Is this an oversight or declared elsewhere (vendor proprietary config)?
3. **dt-overlay.in tension**: `PRODUCT_DTBO_TEMPLATE` set but `BOARD_BUILD_DTBO_IMAGE := false`. Build system warning/error or silent ignore?
4. **Parameter.txt CMDLINE scope**: NOR mtdparts string passed to kernel cmdline? Or purely for maskrom/loader?
5. **Baseparameter v1 vs v2**: Structural differences between v1.0 and v2.0 images? Check v1.0 image or saveBaseParameter source (v1.cpp/v2.cpp).
6. **Recovery.fstab generation**: How init.rc-triggered mount commands map between recovery.fstab and generated fstab.rk30board during early boot.

---

Next: Session 11 covers `common/cfg/permissions` — permission XML files.
