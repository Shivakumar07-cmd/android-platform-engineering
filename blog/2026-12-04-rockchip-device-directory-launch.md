---
title: "Rockchip Device Directory: RK3588 Gen2 BSP Documentation"
date: 2026-12-04T00:00:00+05:30
authors: [shivakumar]
tags: [android, rk3588, bsp, documentation, rockchip, radxa, aosp]
image: /img/radxa-rock-5b-plus-android/rk3588-block-diagram.webp
---

# Rockchip Device Directory: RK3588 Gen2 BSP Documentation

After weeks of deep-diving into the RK3588 Gen2 BSP, I'm launching **Rockchip Device Directory** — a line-by-line documentation of the Radxa ROCK 5B Gen2 Android BSP.

**Full docs live at:** [android-platform-engineering](https://shivakumar07-cmd.github.io/android-platform-engineering/)

Navigate to **Docs → Rockchip Device Directory** for all 15 sessions.

## Key Highlights

### Two Parallel Inheritance Chains
The RK3588 BSP is driven by two separate makefile chains:

| Chain | Mechanism | Purpose |
|-------|-----------|---------|
| **BoardConfig** | `include` | Build-time hardware decisions (partition sizes, kernel DTS, AVB, filesystem types) |
| **device.mk** | `$(call inherit-product, …)` | What physically lands on the image (packages, properties, overlays) |

### Critical Include Order
```makefile
# RadxaRock5BGen2.mk
include $(LOCAL_PATH)/BoardConfig.mk          # Gen2 overrides
include device/rockchip/common/BoardConfig.mk # Common defaults (sees Gen2 values)
$(call inherit-product, device/rockchip/rk3588/device.mk)
$(call inherit-product, device/rockchip/common/device.mk)
```

**Gen2 files included BEFORE common** → Gen2 values seen first, common branches on them. Swapping breaks GO/non-GO kernel config branch.

### The `android-11.config` Duplication
`android-11.config` appears **twice** in `PRODUCT_KERNEL_CONFIG`:
1. Gen2 `BoardConfig.mk:55` (`:=` replaces)
2. `common/BoardConfig.mk:100` (`+=` appends)

Likely a deduplication bug.

### Overlay Precedence Footgun
```makefile
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/../overlay   # rk3588/overlay (FIRST)
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/overlay       # Gen2 overlay (second)
```

**First match wins** → rk3588 overlay shadows Gen2 overlay. Gen2's `def_screen_off_timeout = 0x7fffffff` (never timeout) **shadowed** by rk3588's 15-minute default.

### Key Variables Quick Reference
| Variable | Value | Where Defined |
|----------|-------|---------------|
| `BOARD_USES_AB_IMAGE` | `false` | `RadxaRock5BGen2/BoardConfig.mk:20` |
| `PRODUCT_BOOT_DEVICE` | `fe150000.pcie` | `BoardConfig.mk:31` |
| `PRODUCT_UBOOT_CONFIG` | `rk3588_rock5bplus_nvme` | `BoardConfig.mk:32` |
| `BOARD_BUILD_DTBO_IMAGE` | `false` | `BoardConfig.mk:61` |
| `BOARD_INCLUDE_DTB_IN_BOOTIMG` | `true` | `BoardConfig.mk:62` |
| `BUILD_WITH_GO_OPT` | `false` | `BoardConfig.mk:17` |
| `BOARD_AVB_ENABLE` | `false` | `common/BoardConfig.mk:58` |

---

**Full docs (15 sessions) live at:** [android-platform-engineering](https://shivakumar07-cmd.github.io/android-platform-engineering/)

Navigate to **Docs → Rockchip Device Directory** for all 15 sessions.

