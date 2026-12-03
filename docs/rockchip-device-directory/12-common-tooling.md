---
title: Common Tooling — Build Scripts and Utilities
sidebar_position: 12
description: Line-by-line study of common/ build tooling — mkimage.sh, mkimage_ab.sh, releasetools.py, auto_generator.py, sparse_tool.py, get_partition_size.py, check_sdk.sh, gen_patches scripts, cifsmanager.sh, javaenv.sh, and related build utilities.
---

# Common Tooling — Build Scripts and Utilities

This page covers the host-side tooling in `common/` that turns module output into flashable images for Rockchip devices (≈1743 total lines).

---

## Why It Matters for Gen2

- `BOARD_AVB_ENABLE` defaults to `false` (`common/BoardConfig.mk:58`); `mkimage.sh:104-107` uses the embedded `device/rockchip/common/vbmeta.img` instead of the built `vbmeta.img`, making the Gen2 flash image include a static vbmeta.
- `BOARD_USES_AB_IMAGE := false` (established Gen2 fact): `mkimage_ab.sh` is dead code; its AB-specific branches are never executed.
- `PRODUCT_USE_DYNAMIC_PARTITIONS` evaluated per build; when `true`, `mkimage.sh` skips individual partition copies and uses `super.img` from OTA target_files.
- `resource.img` is deliberately not updated alone during OTA (`releasetools.py:148-156, 262-278`): it's a package component embedded inside `boot.img` and `recovery.img`.
- `TARGET_BASE_PARAMETER_IMAGE` set for box products; on tablet Gen2 this is typically empty, so `parameter.txt` is copied from device directory or `$OUT`.
- Gen2 boots from NVMe (`PRODUCT_BOOT_DEVICE := fe150000.pcie`, `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme`), so loader images (`MiniLoaderAll.bin`, `idbloader.img`) and trust chain are critical first-stage components assembled by `mkimage.sh:153-174`.

---

## mkimage.sh (265 lines) — Non-AB Image Generator

### Lines 1-10 — Environment Setup
```bash
#!/bin/bash
set -e
. build/envsetup.sh >/dev/null && setpaths
```
Standard shebang, strict mode, sources build environment.

### Lines 6-10 — Build Variable Resolution
```bash
TARGET_PRODUCT=$(get_build_var TARGET_PRODUCT)
TARGET_DEVICE_DIR=$(get_build_var TARGET_DEVICE_DIR)
PRODUCT_KERNEL_ARCH=$(get_build_var PRODUCT_KERNEL_ARCH)
TARGET_BASE_PARAMETER_IMAGE=$(get_build_var TARGET_BASE_PARAMETER_IMAGE)
HIGH_RELIABLE_RECOVERY_OTA=$(get_build_var HIGH_RELIABLE_RECOVERY_OTA)
BOARD_AVB_ENABLE=$(get_build_var BOARD_AVB_ENABLE)
```
Resolves all build variables via `get_build_var` from the make environment.

### Lines 26-28 — Image Path Setup
```bash
IMAGE_PATH=rockdev/Image-$TARGET_PRODUCT
UBOOT_PATH=u-boot
```
`IMAGE_PATH` → `rockdev/Image-$TARGET_PRODUCT` (output directory). `UBOOT_PATH` → `u-boot` directory.

### Lines 40-41 — Root Check
```bash
if [ "$UID" != "0" ]; then
    FAKEROOT=fakeroot
fi
```
If not root, uses `fakeroot` for file operations.

### Lines 44-61 — Target Validation and Kernel Check
```bash
if [ "$TARGET" != "ota" ] && [ "$TARGET" != "withoutkernel" ]; then
    echo "unknown target $TARGET"; exit 1
fi
if [ ! -f "$OUT/kernel" ]; then
    echo "kernel not found, please copy from TARGET_PREBUILT_KERNEL"
    exit 1
fi
```
Validates target (`ota` or `withoutkernel`), ensures kernel exists.

### Lines 63-71 — Copy Helpers
```bash
copy_images() {
    $FAKEROOT cp -a $1 $2
    echo "copy $1 to $2"
}
copy_images_from_out() {
    copy_images $OUT/$1 $IMAGE_PATH/$1
}
```
Helper functions for copying files with `fakeroot` if needed.

### Lines 77-90 — Image Copying (resource, dtbo, boot, vendor_boot, etc.)
```bash
# dtbo.img
if [ -f $OUT/dtbo.img ]; then
    copy_images $OUT/dtbo.img $IMAGE_PATH/dtbo.img
else
    $OUT/rebuild-dtbo.img
    copy_images $OUT/dtbo.img $IMAGE_PATH/dtbo.img
fi

copy_images $KERNEL_PATH/resource.img $IMAGE_PATH/resource.img

copy_images_from_out boot.img
copy_images_from_out boot-debug.img
copy_images_from_out vendor_boot.img
copy_images_from_out vendor_boot-debug.img

# super.img etc. — conditional on PRODUCT_USE_DYNAMIC_PARTITIONS
if [ "$PRODUCT_USE_DYNAMIC_PARTITIONS" != "true" ]; then
    copy_images_from_out super.img
    copy_images_from_out system.img
    copy_images_from_out system_ext.img
    copy_images_from_out vendor.img
    copy_images_from_out odm.img
    copy_images_from_out product.img
fi
```
**Gen2**: `PRODUCT_USE_DYNAMIC_PARTITIONS` evaluated per build; when `true`, individual images skipped, `super.img` used instead.

### Lines 103-109 — vbmeta.img Handling
```bash
if [ "$BOARD_AVB_ENABLE" = "true" ]; then
    copy_images_from_out vbmeta.img
else
    echo "BOARD_AVB_ENABLE is false, use default vbmeta.img"
    $FAKEROOT cp -a device/rockchip/common/vbmeta.img $IMAGE_PATH/vbmeta.img
fi
```
**Gen2**: `BOARD_AVB_ENABLE=false` → uses embedded `device/rockchip/common/vbmeta.img` (static).

### Lines 111-123 — misc and pcba images
```bash
copy_images $RKST_IMAGE_PATH/misc.img $IMAGE_PATH/misc.img
copy_images $RKST_IMAGE_PATH/pcba_small_misc.img $IMAGE_PATH/pcba_small_misc.img
copy_images $RKST_IMAGE_PATH/pcba_whole_misc.img $IMAGE_PATH/pcba_whole_misc.img
```

### Lines 117-123 — uboot.img
```bash
if [ -f $UBOOT_PATH/uboot.img ]; then
    copy_images $UBOOT_PATH/uboot.img $IMAGE_PATH/uboot.img
else
    echo "uboot.img not found in $UBOOT_PATH"
    exit 1
fi
```

### Lines 125-139 — trust.img (preference order)
```bash
if [ -f $RKST_IMAGE_PATH/trust_nand.img ]; then
    copy_images $RKST_IMAGE_PATH/trust_nand.img $IMAGE_PATH/trust.img
elif [ -f $RKST_IMAGE_PATH/trust_with_ta.img ]; then
    copy_images $RKST_IMAGE_PATH/trust_with_ta.img $IMAGE_PATH/trust.img
elif [ -f $RKST_IMAGE_PATH/trust.img ]; then
    copy_images $RKST_IMAGE_PATH/trust.img $IMAGE_PATH/trust.img
else
    echo "trust.img not found"
    exit 1
fi
```
Preference: `trust_nand.img` > `trust_with_ta.img` > `trust.img`.

### Lines 141-151 — HIGH_RELIABLE_RECOVERY_OTA
```bash
if [ "$HIGH_RELIABLE_RECOVERY_OTA" = "true" ]; then
    copy_images $UBOOT_PATH/uboot_ro.img $IMAGE_PATH/uboot_ro.img
    copy_images $RKST_IMAGE_PATH/trust.img $IMAGE_PATH/trust_ro.img
fi
```

### Lines 153-167 — MiniLoaderAll.bin (Loader)
```bash
# prefers *loader_*.bin files; falls back to *loader*.bin; px3 special case
```
Prefers `*loader_*.bin`; falls back to `*loader*.bin`; has `px3` special case.

### Lines 169-174 — idbloader.img
```bash
if [ -f $RKST_IMAGE_PATH/idbloader.img ]; then
    copy_images $RKST_IMAGE_PATH/idbloader.img $IMAGE_PATH/idbloader.img
else
    echo "idbloader.img not found"
    exit 1
fi
```

### Lines 176-182 — config.cfg
```bash
if [ -f $FLASH_CONFIG_FILE ]; then
    copy_images $FLASH_CONFIG_FILE $IMAGE_PATH/config.cfg
else
    echo "config.cfg not found"
    exit 1
fi
```

### Lines 184-207 — parameter.txt (complex conditional)
```bash
if [ "$HIGH_RELIABLE_RECOVERY_OTA" = "true" ]; then
    copy_images $OUT/parameter_hrr.txt $IMAGE_PATH/parameter.txt
else
    if [ -f $PARAMETER ]; then
        copy_images $PARAMETER $IMAGE_PATH/parameter.txt
    else
        echo "parameter.txt not found"
        exit 1
    fi
fi
```
Uses `parameter_hrr.txt` if `HIGH_RELIABLE_RECOVERY_OTA=true`, else `parameter.txt` (or `parameter_nor.txt`).

### Lines 213-219 — OTA update_loader.zip
```bash
if [ "$TARGET" = "ota" ]; then
    python3 package_loader_zip.py ...
    signapk.jar testkey.x509.pem testkey.pk8
fi
```

### Lines 221-219 — baseparameter.img
```bash
if [ -n "$TARGET_BASE_PARAMETER_IMAGE" ] && [ -f "$TARGET_BASE_PARAMETER_IMAGE" ]; then
    copy_images $TARGET_BASE_PARAMETER_IMAGE $IMAGE_PATH/baseparameter.img
fi
```

### Lines 233-250 — OTA Path (Dynamic Partitions)
```bash
if [ "$TARGET" = "ota" ]; then
    if [ "$PRODUCT_USE_DYNAMIC_PARTITIONS" = "true" ]; then
        copy_images $OUT/obj/.../super.img $IMAGE_PATH/super.img
        copy_images $OUT/obj/.../target_files*/IMAGES/* $IMAGE_PATH/
    fi
    # removes cache.img, recovery-two-step.img
    if [ "$PRODUCT_USE_DYNAMIC_PARTITIONS" = "true" ]; then
        $FAKEROOT rm -f $IMAGE_PATH/super_empty.img
    fi
    if [ "$BOARD_AVB_ENABLE" = "true" ]; then
        copy_images $OUT/obj/.../IMAGES/VENDOR/etc/recovery.img $IMAGE_PATH/recovery.img
    fi
fi
```

### Lines 252-263 — ebook/logo Handling
```bash
if [ "$BUILD_WITH_RK_EBOOK" = "true" ]; then
    bmp2gray16 ... logo.img
fi
```

### Line 265 — Final Permissions
```bash
chmod a+r -R $IMAGE_PATH/
```

---

## mkimage_ab.sh (292 lines) — AB Image Generator

**Gen2: Dead code** (`BOARD_USES_AB_IMAGE := false`). Key differences from `mkimage.sh`:

- Uses `parameter_ab.txt` and `config.cfg_ab` instead of `parameter.txt`/`config.cfg`
- Always copies `super.img` (no `PRODUCT_USE_DYNAMIC_PARTITIONS` conditional)
- AB-specific branches for `parameter_ab.txt` and `config.cfg_ab`
- Virtual AB OTA logic at lines 250-277

**Gen2**: Entire script is dead code; `BOARD_USES_AB_IMAGE := false`.

---

## releasetools.py (337 lines) — OTA Install Hooks

### Key Functions

#### `AddBootloaderAssertion` (lines 45-52)
Parses `OTA/android-info.txt` for `require version-bootloader`, asserts bootloader, stores pre-bootloader metadata.

#### `Install_Parameter` (lines 54-61)
Writes `parameter.bin` to OTA zip, formats `/data` partition.

#### `InstallRKLoader` (lines 65-72)
Writes `RKLoader.bin` to OTA zip. Comment: resource package is in boot/recovery, so standalone update not suggested.

#### `InstallUboot` (lines 75-78)
Writes `uboot.img` to OTA zip.

#### `InstallTrust` (lines 80-83)
Writes `trust.img` to OTA zip.

#### `InstallVbmeta` (lines 85-88)
Writes `vbmeta.img` to OTA zip.

#### `InstallDtbo` (lines 90-93)
Writes `dtbo.img` to OTA zip.

#### `InstallCharge` (lines 95-98)
Writes `charge.img` to OTA zip.

#### `InstallResource` (lines 100-108)
Writes `resource.img`. **Critical comment (lines 148-156):**
```
#resource package in the boot.img and recovery.img, so we suggest not to update alone resource.img
```
Resource is embedded in `boot.img`/`recovery.img`; standalone update not suggested.

#### `InstallVendorBoot` (lines 105-108)
Writes `vendor_boot.img`.

#### `FullOTA_InstallEnd` (lines 110-117)
Iterates: trust, uboot, vbmeta, dtbo, charge, resource (with warning), vendor_boot.

#### `IncrementalOTA_InstallEnd` (lines 180-278)
Same image set as FullOTA but with incremental logic — only writes images that differ between target and source.

---

## auto_generator.py (173 lines) — ODM App Template Generator

### Templates
- `templet`: Full Makefile template for APKs with JNI libs
- `copy_app_templet`: Simpler template for APK-only modules

### Main Logic
- Walks preinstall directory tree
- Extracts JNI libraries (arm/arm64-v8a/armeabi-v7a/armeabi)
- Writes `Android.mk` files per APK found
- Handles arm64 vs arm32 separation and library subdirectory creation

---

## sparse_tool.py (183 lines) — Sparse-to-Dense Image Converter

### Core Logic
- Reads sparse file header (magic `0xED26FF3A`)
- Processes three chunk types:
  - `0xCAC1` (raw): copies data
  - `0xCAC2` (fill): fills with 4-byte value
  - `0xCAC3` (don't care): fills with zeros
- Handles alignment (`align_unit`, default 1024K)
- Outputs dense image with alignment padding

---

## get_partition_size.py (26 lines)

```python
parten_str = '0[xX][a-zA-Z0-9]+@0[xX][a-zA-Z0-9]+(' + argv[2] + ')'
```
Parses `parameter.txt` for partition size (hex), multiplies by 512 (sector size in bytes).

---

## check_sdk.sh (160 lines) — SDK Consistency Check

- Parses manifest XML, compares against remote
- Checks `www.rockchip.com.cn` mirror
- Warns if SDK version mismatch
- Uses `repo manifest -r -o current_manifest.xml`

---

## gen_patches_skeleton.sh / gen_patches_body.sh

### gen_patches_skeleton.sh
```bash
BASEPATH=$(cd $(dirname $0); pwd)
TIMESTAMP=$(date +%Y%m%d-%H%M%S)
STUB_PATCH_PATH="$BASEPATH/PATCHES_$TIMESTAMP"
mkdir -p $STUB_PATCH_PATH
repo forall $BASEPATH/device/rockchip/common/gen_patches_body.sh
```

### gen_patches_body.sh
```bash
REMOTE_DIFF=`git log $REPO_LREV..HEAD`
LOCAL_DIFF=`git diff`
mkdir -p $STUB_PATCH_PATH/$REPO_PATH/
git format-patch $REPO_LREV..HEAD -o $STUB_PATCH_PATH/$REPO_PATH/
git diff --binary > $STUB_PATCH_PATH/$REPO_PATH/local_diff.diff
```
Generates patch deltas for BSP shipping via `repo forall`.

---

## cifsmanager.sh (25 lines)

```bash
# Reads getprop: sys.cifsmanager.user, password, mountpoint, path
# Mounts CIFS with guest or authenticated credentials
```

### javaenv.sh (6 lines)
```bash
export JAVA_HOME=/usr/lib/jvm/java-8-openx64
export CLASSPATH=...
export PATH=$JAVA_HOME/bin:$PATH
```

---

## GEN2 FACTS ESTABLISHED

- Non-A/B device (`BOARD_USES_AB_IMAGE := false`); `mkimage_ab.sh` dead code.
- `BOARD_AVB_ENABLE` defaults to `false`; `mkimage.sh` uses embedded `vbmeta.img`.
- Device boots from NVMe (`PRODUCT_BOOT_DEVICE := fe150000.pcie`).
- DTB in `boot.img` (`BOARD_BUILD_DTBO_IMAGE := false`, `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`).
- `PRODUCT_USE_DYNAMIC_PARTITIONS` evaluated per build; dynamic partitions use `super.img`.
- `resource.img` embedded in `boot.img`/`recovery.img`; OTA skips standalone update.
- `BUILD_WITH_GO_OPT := false` → normal tablet branch.
- No GMS (`vendor/partner_gms` commented out).
- HDMI primary, DSI extension; `lcd_density=280`.

---

## OPEN QUESTIONS

1. **preinstall.mk**: Appears empty (0 lines); verify actual content/purpose.
2. **auto_generator.py entry point**: Exact invocation site from makefiles not visible; grep "auto_generator" in broader build tree.
3. **BOX product path**: `TARGET_BOARD_PLATFORM_PRODUCT=box` sets `TARGET_BASE_PARAMETER_IMAGE` and enables `BOARD_FLASH_IMG_ENABLE`. Confirm if Gen2 has box variant.
4. **check_sdk.sh**: Is SDK verification automated in CI or manual?
5. **cifsmanager.sh getprop keys**: Verify `sys.cifsmanager.*` prop names exist in Gen2 build.

---

Next: Session 13 covers `13-gen2-remainder.md` — remaining Gen2-specific files and configurations.
