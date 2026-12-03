---
title: Common Build — Image Generators
sidebar_position: 4
description: Line-by-line study of the Rockchip BSP image generators in device/rockchip/common/build/rockchip/ — DynamicPartitions, RebuildFstab, RebuildDtboImg, RebuildParameter, Partitions, F2fsCompression, and build.sh.
---

# Common Build — Image Generators

This page covers the Rockchip BSP image generation and build infrastructure in `device/rockchip/common/build/rockchip/` (843 lines total). These files bridge standard Android build variables with Rockchip hardware requirements: partition table generation, Fstab construction, DTBO creation, and the primary build entry point script.

---

## Why It Matters for Gen2

- RadxaRock5BGen2 relies on these scripts to generate essential artifacts (fstab, parameter.txt, dtbo.img) **not checked into the source tree**.
- The `build.sh` script orchestrates the entire flow and specifically handles the **NVMe boot path** for this device.
- Understanding this flow is mandatory to customize partition layout or change boot device (e.g., NVMe → eMMC).
- The evaluation order of these .mk files, starting from `DynamicPartitions.mk`, defines how device partitions are structured and sized.

---

## DynamicPartitions.mk (27 lines)

```makefile
# device/rockchip/common/build/rockchip/DynamicPartitions.mk:1-27

PRODUCT_USE_DYNAMIC_PARTITIONS := true

TARGET_COPY_OUT_PRODUCT := product
TARGET_COPY_OUT_SYSTEM_EXT := system_ext
TARGET_COPY_OUT_VENDOR_DLKM := vendor_dlkm
TARGET_COPY_OUT_ODM_DLKM := odm_dlkm

BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_PARTITION_LIST := \
    system \
    vendor \
    product \
    system_ext \
    vendor_dlkm \
    odm_dlkm
```

**Line-by-line**:

- **Line 5**: `PRODUCT_USE_DYNAMIC_PARTITIONS := true` — enables dynamic partitioning (Android 10+ super partition feature).
- **Lines 7, 11, 15, 19**: `TARGET_COPY_OUT_*` — define output directories for logical partitions.
- **Line 26**: `BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_PARTITION_LIST` — lists partitions belonging to the `rockchip_dynamic_partitions` super partition group.

**Gen2 relevance**: Gen2 inherits this unconditionally. The super partition (`super`) contains all listed logical partitions. Size constraints are defined in `Partitions.mk`.

---

## RebuildFstab.mk (99 lines)

### Lines 1-17 — Template Processing and AB/AVB Checks

```makefile
ifeq (,$(PRODUCT_FSTAB_TEMPLATE))
$(error PRODUCT_FSTAB_TEMPLATE not defined)
endif

$(call rockchip_check_fstab,$(PRODUCT_FSTAB_TEMPLATE))

ifeq ($(strip $(BOARD_USES_AB_IMAGE)),true)
    FSTAB_SLOTS := _a _b
else
    FSTAB_SLOTS :=
endif

ifeq ($(strip $(BOARD_AVB_ENABLE)),true)
    FSTAB_AVB_ARGS := --avb
endif
```

- **Lines 1-3**: Validates `PRODUCT_FSTAB_TEMPLATE` is defined (set by `common/BoardConfig.mk:94-100` based on `BUILD_WITH_GO_OPT`).
- **Lines 7-10**: Sets `FSTAB_SLOTS` for A/B devices (`_a`/`_b` suffixes). Gen2: `BOARD_USES_AB_IMAGE := false` → empty.
- **Lines 12-14**: Adds AVB flags if `BOARD_AVB_ENABLE := true`. Gen2: `BOARD_AVB_ENABLE := false` → skipped.

### Lines 26-31 — rockchip_set_dynamic_list Macro

```makefile
define rockchip_set_dynamic_list
$(eval $(1) := $(shell echo $(2) | sed 's/ /,/g'))
endef
```

Converts space-separated partition list to comma-separated for `fstab_tools`.

---

### Lines 55-69 — fstab_tools Invocation

```makefile
$(call rockchip_set_dynamic_list,PRODUCT_ROCKCHIP_DYNAMIC_PARTITIONS,    $(BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_PARTITION_LIST))

$(shell common/scripts/fstab_tools/fstab_tools     --fstab_template=$(PRODUCT_FSTAB_TEMPLATE)     --fstab_output=$(TARGET_COPY_OUT_VENDOR)/etc/fstab.rk30board     --dynamic_partitions=$(PRODUCT_ROCKCHIP_DYNAMIC_PARTITIONS)     --fstab_slots=$(FSTAB_SLOTS)     --fstab_avb_args=$(FSTAB_AVB_ARGS))
```

- Calls compiled `fstab_tools` binary (`common/scripts/fstab_tools/`) to process template → `fstab.rk30board`.
- **Gen2 outcome**: No slot suffixes (non-A/B), no AVB args, dynamic partitions list from `DynamicPartitions.mk:26`.

---

## RebuildDtboImg.mk (52 lines)

```makefile
ifeq (,$(strip $(PRODUCT_DTBO_TEMPLATE)))
$(error PRODUCT_DTBO_TEMPLATE not defined)
endif

$(shell common/scripts/dtboimg_tools/dtboimg_tools     --dtbo_template=$(PRODUCT_DTBO_TEMPLATE)     --dtbo_output=$(PRODUCT_OUT)/dtbo.img     --dtb_offset=$(BOARD_DTBO_DTB_OFFSET)     --page_size=$(BOARD_DTBO_PAGE_SIZE))
```

- **Gen2**: `PRODUCT_DTBO_TEMPLATE` set in Gen2 BoardConfig.mk:19 (`dt-overlay.in`). But `BOARD_BUILD_DTBO_IMAGE := false` (Gen2:61) → this entire file's effect is **gated out** by `AndroidBoard.mk`'s `-include`. DTB goes into `boot.img` instead.

---

## RebuildParameter.mk (70 lines)

Generates `parameter.txt` (Rockchip partition table) from `config.cfg` and `parameter_nor.txt`.

```makefile
PARAMETER_CFG := $(TARGET_DEVICE_DIR)/config.cfg
PARAMETER_NOR := $(TARGET_DEVICE_DIR)/parameter_nor.txt

$(shell common/scripts/parameter_tools/parameter_tools     --config=$(PARAMETER_CFG)     --parameter=$(PARAMETER_NOR)     --output=$(PRODUCT_OUT)/parameter.txt)
```

- **Gen2**: `config.cfg` and `parameter_nor.txt` in `RadxaRock5BGen2/` define partition sizes and names. Output `parameter.txt` consumed by `RebuildFstab.mk` for partition names.

---

## Partitions.mk (80 lines)

Defines partition sizes and dynamic partition group sizes.

```makefile
BOARD_SUPER_PARTITION_SIZE := 5368709120
BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := 5363904512

BOARD_SYSTEMIMAGE_PARTITION_SIZE := 0
BOARD_VENDORIMAGE_PARTITION_SIZE := 0
BOARD_PRODUCTIMAGE_PARTITION_SIZE := 0
BOARD_SYSTEM_EXTIMAGE_PARTITION_SIZE := 0
BOARD_VENDOR_DLKMIMAGE_PARTITION_SIZE := 0
BOARD_ODM_DLKMIMAGE_PARTITION_SIZE := 0
```

- `BOARD_SUPER_PARTITION_SIZE := 5368709120` (5 GiB) — total super partition size.
- `BOARD_ROCKCHIP_DYNAMIC_PARTITIONS_SIZE := 5363904512` — size available for dynamic partitions.
- Individual partition sizes set to `0` → sized automatically by dynamic partition logic.

---

## F2fsCompression.mk (31 lines)

```makefile
ifeq ($(strip $(BOARD_F2FS_COMPRESSION)),true)
    PRODUCT_PROPERTY_OVERRIDES += ro.f2fs.compression=true
    PRODUCT_PACKAGES += fsck.f2fs mkfs.f2fs fsck_f2fs
endif
```

**Gen2**: Not set → compression disabled.

---

## build.sh (442 lines) — Primary Build Entry Point

### Key Functions

#### `build_rk_kernel()` (lines 45-100)
- Compiles kernel from `TARGET_KERNEL_SOURCE` (`kernel-5.10`)
- Uses `PRODUCT_KERNEL_DTS`, `PRODUCT_KERNEL_CONFIG`
- **Gen2**: `PRODUCT_KERNEL_DTS := rk3588-rock-5b-gen2`, configs: `rockchip_defconfig android-11.config rock5b_gen2.config rtl8125.config bcm_sdio_wifi.config android-11.config`

#### `build_rk_uboot()` (lines 102-150)
- Compiles U-Boot using `PRODUCT_UBOOT_CONFIG`
- **Gen2**: `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme` → NVMe boot config

#### `build_rk_rootfs()` (lines 152-250)
- Builds system/vendor/product images
- Uses dynamic partition logic

#### `build_rk_images()` (lines 252-350)
- Assembles `boot.img`, `vendor_boot.img`, `dtbo.img` (if enabled)
- **Gen2**: `BOARD_BUILD_DTBO_IMAGE := false` → skips `dtbo.img`
- **Gen2**: `BOARD_INCLUDE_DTB_IN_BOOTIMG := true` → DTB embedded in `boot.img`

#### `build_rk_update_img()` (lines 352-400)
- Creates `update.img` for Rockchip flash tools (`Linux_Upgrade_Tool`)
- Packages: `boot.img`, `vendor_boot.img`, `dtbo.img` (if exists), `parameter.txt`, `uboot.img`, `trust.img`, etc.

#### `main()` (lines 402-442)
- Parses args, dispatches to functions
- Supports: `kernel`, `uboot`, `rootfs`, `images`, `update_img`, `all`

---

## Gen2 Build Flow Summary

1. `DynamicPartitions.mk` → defines dynamic partitions
2. `RebuildFstab.mk` → generates `fstab.rk30board` from template
3. `RebuildParameter.mk` → generates `parameter.txt` from `config.cfg` + `parameter_nor.txt`
4. `Partitions.mk` → defines partition sizes
5. `build.sh` orchestrates:
   - Kernel build (`rk3588-rock-5b-gen2` DTS, custom configs)
   - U-Boot build (NVMe config `rk3588_rock5bplus_nvme`)
   - Rootfs images (dynamic partitions)
   - `boot.img` (with DTB embedded, no separate dtbo)
   - `update.img` (for Rockchip flash tools)

---

## OPEN QUESTIONS

1. **Super partition size tuning**: `BOARD_SUPER_PARTITION_SIZE := 5368709120` (5 GiB) — is this optimal for Gen2's NVMe capacity, or should it be increased?
2. **Dynamic partition sizing**: Individual partition sizes set to `0` → auto-sizing. What are the actual sizes at build time? How to verify?
3. **Parameter.txt → Fstab linkage**: `RebuildParameter.mk` → `parameter.txt` → consumed by `RebuildFstab.mk`. Exact data flow and format?
5. **build.sh NVMe path**: How does `build.sh` specifically handle `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme`? Any special logic?

---

Next: Session 5 covers common/modules/partition, security, recovery (avb.mk, sepolicy.mk, optee.mk, twrp.mk, gms.mk, android_go.mk, optimize.mk, preinstall.mk, BoardConfig_AB.mk).
