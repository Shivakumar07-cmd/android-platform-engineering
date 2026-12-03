---
title: Entry Point and the Two Inheritance Chains
sidebar_position: 1
description: Understanding how the Rockchip BSP registers products at lunch time and walks its two parallel makefile inheritance chains — the BoardConfig chain and the device.mk chain.
---

# Entry Point and the Two Inheritance Chains

This is the first session in a line-by-line study of the Rockchip BSP for the Radxa ROCK 5B Gen2. We start at the entry point: how `lunch RadxaRock5BGen2-userdebug` finds your device, and the two separate makefile chains that drive everything.

Almost every confusion when editing a device tree comes from mixing up these two chains. Once you keep them straight, the rest falls into place.

## The Big Idea

A Rockchip BSP is driven by **two parallel makefile chains**:

| Chain | Purpose | Key Variables |
|---|---|---|
| **BoardConfig** | Build-time hardware decisions | `BOARD_*`, `TARGET_*`, `PRODUCT_KERNEL_*` |
| **device.mk** | What physically lands on the image | `PRODUCT_PACKAGES`, `PRODUCT_COPY_FILES`, `PRODUCT_PROPERTY_OVERRIDES` |

These are included differently:

- `BoardConfig.mk` uses `include` — its variables must survive into the same make context
- `device.mk` uses `$(call inherit-product, …)` — its lists merge into the product's, and the build records the inheritance so it can detect conflicts

The order matters. In `RadxaRock5BGen2.mk`, the product-specific `BoardConfig.mk` is included **before** the common one, so common can see Gen2's flags (like `BOARD_USES_AB_IMAGE := false`) and adjust accordingly.

## How Lunch Finds Your Device

The file `rk3588/AndroidProducts.mk` is the registration point. Without it, `lunch RadxaRock5BGen2-*` simply does not exist.

```makefile
PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/rk3588_s/rk3588_s.mk \
    $(LOCAL_DIR)/RadxaRock5B/RadxaRock5B.mk \
    $(LOCAL_DIR)/RadxaRock5BGen2/RadxaRock5BGen2.mk \      # ← line 20, yours
    ... 14 more ...
```

- `LOCAL_DIR` points to `device/rockchip/rk3588`
- `PRODUCT_MAKEFILES` lists every product makefile the build system must parse at lunch time
- **Key point:** parsing all 17 products is not the same as building all 17. Only the one matching your lunch product is actually used. This list is a menu, not a chain.

```makefile
COMMON_LUNCH_CHOICES := \
    rk3588_s-userdebug \
    ...
    RadxaRock5BGen2-userdebug \      # ← lines 49–50
    RadxaRock5BGen2-user \
```

Each entry follows `<PRODUCT>-<BUILD_VARIANT>`:

- **user** — release build. No adb by default, no root, stricter, faster boot
- **userdebug** — engineering build. Root + adb, debuggable, more logging. **Use this for BSP work**
- *(eng also exists in AOSP; Rockchip doesn't offer it here)*

**Why this matters:** to add a new board, you create a directory under `rk3588/`, write `<name>.mk`, and add two lines here. Nothing else is required to register it.

## Three Distinct Makefile Roles

Both `rk3588/Android.mk` and `RadxaRock5BGen2/Android.mk` contain the same two lines:

```makefile
LOCAL_PATH := $(call my-dir)
include $(call all-makefiles-under,$(LOCAL_PATH))
```

This is **not** the product config. It's a build-file discovery hook for the old make system:

- Line 1 sets `LOCAL_PATH` to the directory containing this file. Every Rockchip makefile starts this way.
- Line 3 expands to a list of **every `Android.mk` found recursively underneath**, and includes each one. Think of it as "pull in my whole subtree" in one line.

Consequences to remember:

1. `rk3588/Android.mk` sweeps up *all* product subdirs' `Android.mk` files (like `preinstall/Android.mk`). These are package/module definitions — orthogonal to lunch.
2. There are **three distinct makefile roles** in this tree. Do not conflate them:

| File | Role | Read When |
|---|---|---|
| `AndroidProducts.mk` | Registers products in the lunch menu | At lunch, for all products |
| `<Product>.mk` | Defines one product's contents | Only for the selected product |
| `Android.mk` | Defines modules to compile / files to copy | During the build, for all |

## Your Product, Line by Line

### Lines 1–14: Apache License Header

Boilerplate AOSP header (copyright 2014, The Android Open-Source Project). Carried over when Radxa forked the reference `rk30board` product. No effect on the build. Ignore in future files too — I'll note it once and skip it.

### Lines 17–20: Product-Level Identity

```makefile
# First lunching is S, api_level is 31
PRODUCT_SHIPPING_API_LEVEL := 31
```

Declares the Android version this device shipped with: **API 31 = Android 12 "S"**. This is *not* the SDK the tree builds against — it gates **backward-compatibility behaviours**. Framework code checks it to decide which legacy defaults apply. A device shipping on API 31 does not get pre-31 compat shims (for example, permission model, scoped storage, and non-SDK interface rules are applied as of S).

Practical effect: getting this wrong silently changes runtime behaviour of installed apps, not the build.

```makefile
PRODUCT_DTBO_TEMPLATE := $(LOCAL_PATH)/dt-overlay.in
```

Points to `RadxaRock5BGen2/dt-overlay.in`, a template used to generate the DTBO (Device Tree Blob Overlay) image. DTBO is how you patch the kernel DTB at boot without rebuilding it — typically to describe display/camera panels. Consumed later by `common/build/rockchip/RebuildDtboImg.mk`.

:::note
Gen2 sets `BOARD_BUILD_DTBO_IMAGE := false` and `BOARD_INCLUDE_DTB_IN_BOOTIMG := true`, meaning the DTB is baked into `boot.img` instead of a separate dtbo partition. So this template is defined but effectively unused on Gen2 — a deliberate divergence from the stock Rockchip flow. We'll confirm this in Session 2.
:::

```makefile
# PRODUCT_BOOT_DEVICE := fe2c0000.mmc,fe2e0000.mmc
```

Commented out. These are the compatible strings of the storage controllers: `fe2c0000.mmc` = SD/eMMC host, `fe2e0000.mmc` = the second (SDIO, used for WiFi/BT). `PRODUCT_BOOT_DEVICE` tells init which block device to mount as `/data`, `/vendor`, etc. when fstab uses by-name paths. Commented here because the real value is set in `BoardConfig.mk` (lines 32–36) depending on the NVMe flag. This comment is a leftover hint of the eMMC variant.

### Lines 22–28: The Six Pulls — The Spine of Your Device

```makefile
include device/rockchip/common/build/rockchip/DynamicPartitions.mk   # Line 22
include $(LOCAL_PATH)/BoardConfig.mk                                 # Line 23
include device/rockchip/common/BoardConfig.mk                        # Line 24
$(call inherit-product, device/rockchip/rk3588/device.mk)             # Line 25
$(call inherit-product, device/rockchip/common/device.mk)            # Line 26
$(call inherit-product, frameworks/native/build/tablet-10in-xhdpi-2048-dalvik-heap.mk)  # Line 27
# $(call inherit-product, vendor/partner_gms/products/gms.mk)        # Line 28 (commented)
```

**Line 22** — Included first, before any BoardConfig. Sets up dynamic-partition (super partition) plumbing: `BOARD_SUPER_PARTITION_SIZE`, groups (system, vendor), and quota rules. Must precede the BoardConfigs because those *read* the variables it defines. Uses an absolute path (not `$(LOCAL_PATH)`-relative) — it points into `common/`, outside this directory.

**Line 23** — The Gen2-specific hardware config. This is *your* file: `rk3588/RadxaRock5BGen2/BoardConfig.mk` (62 lines, covered in Session 2). Normally the build system finds `BoardConfig.mk` automatically from `TARGET_DEVICE_DIR`. Including it explicitly here forces the order: product BoardConfig → then common BoardConfig → so common can see Gen2's flags and adjust. **This ordering is the whole reason line 23 precedes line 24.**

**Line 24** — The shared Rockchip hardware config (455 lines). All board-agnostic Rockchip defaults: AVB version, filesystem types, tool paths, partition naming, GKI settings.

**Line 25** — SoC-level contents. RK3588-specific packages and properties: `displayd`, GPU/Vulkan/NPU (`librknn_api_android`, `rknn_server`), the `init.rk3588.rc` copy, f2fs userdata, HWUI tweaks. Covered in Session 5.

**Line 26** — Platform-level contents. The big one: 1,144 lines, which in turn inherits ~24 files from `common/modules/`. This is where sepolicy, AVB, camera, GKI, thermal, vibrator, USB, media, and the app list come from. Sessions 6+. Order 25 then 26 matters only for `+=` accumulation and for `$(call add-product-variable)` conflict checks; both are additive here.

**Line 27** — Dalvik heap profile. A pre-tuned set of per-app memory limits (`dalvik.vm.heapsize`, growth limits, GDI/stack sizes) for a tablet-class device. Outside our directory tree, so out of scope to read — but note the mismatch: this file targets a ~10" xhdpi 2 GB-class profile, and the ROCK 5B Gen2 is an SBC (typically 4/8/16 GB). Radxa is reusing the tablet profile as a convenient middle ground. If you see odd memory-limit behaviour, this is a prime suspect.

**Line 28** — Commented out. Google Mobile Services (Play Store, GmsCore, SafetyNet, certified build.prop). Left disabled → this is an uncertified build: no Play Store, no CTS/GMS, no `android.software` GMS feature flags. Consistent with `common/modules/gms.mk` being a no-op without it. To sell a device with Play, this line and the signed `vendor/partner_gms` blob are required.

### Lines 30–34: The Two Overlay Layers, and Why Order Matters

```makefile
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/../overlay      # Line 30
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/overlay          # Line 31
```

`DEVICE_PACKAGE_OVERLAYS` is a search path list for AAPT resource overriding. When the framework asks for `R.string.foo` / `R.bool.foo` / `R.array.foo`, AAPT picks the first path in the list that contains a matching resource file, falling back to the original `frameworks/base` value otherwise. No code changes — only resources (`values/`, `xml/`, `drawable/`) are overridable.

- `../overlay` resolves to `rk3588/overlay/` → SoC-level overrides shared by every RK3588 board:
  - `frameworks/base/core/res/res/values/config.xml` — the big framework config (network, display, power, LED, biometric behaviour)
  - `frameworks/base/packages/SettingsProvider/res/values/defaults.xml` — initial Settings values
  - `SystemUI/res/values/config.xml` (×2 paths) — SystemUI behaviour
  - Three `default_wallpaper.png` files
- `overlay` resolves to `rk3588/RadxaRock5BGen2/overlay/` → board-level override, containing only one file: `frameworks/base/packages/SettingsProvider/res/values/defaults.xml`

The comment on lines 32–33 explains the purpose: *"to set screen never turn off and turn off screen lock"*. So Gen2 boots with **auto-suspend disabled and keyguard disabled** — the correct default for a headless/kiosk/SBC that you want to stay on.

:::caution
`+=` order = precedence. `../overlay` is listed *first*, so `rk3588/overlay` wins over the Gen2 dir for any resource both define. Both dirs define `SettingsProvider/.../defaults.xml`, so the **rk3588 version is the one that takes effect for any key present in both** — the Gen2 file only supplies keys rk3588's file omits. This is a real footgun: editing the Gen2 `defaults.xml` appears to do nothing for keys rk3588 also sets. (Verified in Session 7.)
:::

### Lines 36–43: Product Identity Strings

```makefile
PRODUCT_CHARACTERISTICS := tablet
```

A class tag, read by makefiles and by the framework to decide feature sets. Notably `common/device.mk` branches on `TV`/`car`/`tablet` to choose which base product to inherit (`full_base.mk` vs `tv_base.mk` vs `car.mk`) and whether to pull `rockchip_apps_box.mk`. Setting `tablet` selects the generic handset/tablet path.

It also affects PackageManager feature reporting and some density/scaling logic. It does **not** mean the hardware is a tablet — no touchscreen is implied. It's the "generic large-screen Android" bucket, chosen because Rockchip's BSP was originally TV-box/stick oriented and this avoids the TV and car code paths.

```makefile
PRODUCT_NAME       := RadxaRock5BGen2    # → ro.product.name, and the lunch key
PRODUCT_DEVICE     := RadxaRock5BGen2    # → ro.product.device; MUST equal the dir name
PRODUCT_BRAND      := Radxa              # → ro.product.brand
PRODUCT_MODEL      := rock5b_gen2        # → ro.product.model (what Settings shows)
PRODUCT_MANUFACTURER := Radxa            # → ro.product.manufacturer
PRODUCT_AAPT_PREF_CONFIG := xhdpi        # preferred resource bucket
```

`PRODUCT_NAME` and `PRODUCT_DEVICE` being equal here is conventional for single-board products. The build locates `device/rockchip/rk3588/$(PRODUCT_DEVICE)/` to find `BoardConfig.mk`, so **`PRODUCT_DEVICE` must match the directory name exactly** — a typo yields "cannot locate target device".

`PRODUCT_AAPT_PREF_CONFIG := xhdpi` tells AAPT which density bucket is native, so it can skip bundling others. Pairs with `ro.sf.lcd_density=280` below. (xhdpi nominal = 320 dpi; 280 is set explicitly because the panel isn't exactly that, so the real density wins for layout while xhdpi picks the art.)

The `PRODUCT_*` → `ro.product.*` mapping is what an app sees via `Build.BRAND`, `Build.MODEL`, `Build.MANUFACTURER`, `Build.DEVICE`.

### Lines 44–54: Rockchip Property Overrides

All go to `build.prop` (system partition) via `PRODUCT_PROPERTY_OVERRIDES`. (There's also `PRODUCT_VENDOR_PROPERTIES` → `vendor/build.prop`, used in `rk3588/device.mk`; and `PRODUCT_PRODUCT_PROPERTIES` → `product/build.prop`.)

```makefile
PRODUCT_PROPERTY_OVERRIDES += ro.sf.lcd_density=280
```

SurfaceFlinger logical density. 280 dpi. Overrides the density the kernel EDID / panel driver would otherwise report. **One line below, `PRODUCT_AAPT_PREF_CONFIG` still says `xhdpi`** — so layout uses 280 dpi but art comes from xhdpi (320 dpi) assets, mildly upscaled. Intentional for mixed HDMI/DSI output.

```makefile
PRODUCT_PROPERTY_OVERRIDES += ro.wifi.sleep.power.down=true
PRODUCT_PROPERTY_OVERRIDES += persist.wifi.sleep.delay.ms=0
PRODUCT_PROPERTY_OVERRIDES += persist.bt.power.down=true
```

WiFi/BT suspend power-down policy. When Android enters suspend:
- `ro.wifi.sleep.power.down=true` → the WiFi chip is powered off during suspend (saves power; costs reconnect latency on wake)
- `persist.wifi.sleep.delay.ms=0` → no delay before powering down
- `persist.bt.power.down=true` → BT also powered down

`ro.` = read-only, fixed at boot. `persist.` = stored in `/data/property`, survives reboot, changeable at runtime with `setprop`.

:::tip
For an SBC on a desk, these are usually wrong — you typically *want* WiFi to stay associated so wake-on-network / remote access works. If your ROCK 5B drops WiFi after the screen sleeps, these three lines are the cause. Set them to `false` to test.
:::

```makefile
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.primary=HDMI-A,DP
PRODUCT_PROPERTY_OVERRIDES += vendor.hwc.device.extend=DSI
```

Rockchip HWC (Hardware Composer) display topology. Read by the Rockchip HAL in `vendor/rockchip/hardware/interfaces` (or `hardware/rockchip/hwcomposer`), not by AOSP. `vendor.` namespace = HAL-owned property, only writable by vendor domain.

- `primary=HDMI-A,DP` → first display in that preference order; the kernel DRM connector name `HDMI-A` is matched first, else DP
- `extend=DSI` → DSI panel is treated as the secondary / extended display

So on Gen2, **HDMI is the main screen and the DSI panel is the extension** — the opposite of a phone. Important for kiosk/mirroring setups and for which screen gets the boot animation.

```makefile
# PRODUCT_PROPERTY_OVERRIDES += persist.vendor.framebuffer.main=1920x1080@60
```

Commented out. Would force the primary framebuffer to 1080p60, bypassing EDID negotiation. Useful when a monitor's EDID is bad or you want a fixed boot resolution. Left off → resolution is negotiated. Note `vendor.hwc.enable_dynamic_display_mode=1` in `rk3588/device.mk` enables runtime mode switching instead.

```makefile
PRODUCT_PROPERTY_OVERRIDES += sys.mouse.presentation=1
```

`sys.` = system-server-owned, runtime-settable. Controls how the **mouse cursor is drawn** (hardware overlay vs software). `1` = enabled/specific presentation mode. Relevant on an SBC because a real USB mouse is expected; phones get `InputMethodService` treatment instead. Read by the Rockchip HWC / InputManager patches in `frameworks/base`.

### Lines 56–67: The Radxa Display-Init String

The comment (lines 56–64) is in Chinese — here is the full translation and decode:

```
# Display string format
# x-xxxx-xxxx-xxxx... --> 8-0000-1000-2000-3000-4000-5000-6000-7000
#      x
#         The first X = how many CONNECTOR types there are
#      xxxx
#         screen type : hdmi0,1 → (0-1) / dp0,1 → (2-3) / edp0,1 → (4-5) / dsi0-1 → (6-7)
#         sub-type    : dsi (8hd, 10hd, 10fhd, ...)
#         vop         : (0,1,2,3)
#         enable flag : (0,1)
```

Each digit of `xxxx` describes one display output slot; the slot index tells which connector type it is, and the digit's value encodes the sub-config:

| Slot | Connector Type | Value | Decode |
|---|---|---|---|
| 0–1 | HDMI | `0001` | HDMI0 enabled, VOP0 |
| 2–3 | DP | `1011` | DP0 enabled, VOP1 |
| 4–5 | DP | `2021` | DP1 enabled, VOP2 |
| 6–7 | eDP | `3000` | Disabled |
| 8–9 | eDP | `4000` | Disabled |
| 10–11 | DSI | `5000` | Disabled |
| 12–13 | DSI | `6000` | Disabled |
| 14–15 | DSI | `7031` | DSI1 enabled, sub-type 3, VOP1 |

Taking `0001`: sub-type 0, vop 00, enable 1 → HDMI0 enabled on VOP0.
`1011` → DP0 enabled. `2021` → DP1 enabled, mapped to VOP2.
`3000`, `4000`, `5000` → DP1 / eDP0 / eDP1 disabled (trailing 0 = enable flag 0).
`6000` → DSI0 disabled. `7031` → DSI1 enabled, sub-type 3, VOP1, enable 1.

And line 66's comment says *"hdmi, dp0, dp1, dsi0(8inch)"*, which conflicts slightly with the strict decode above.

**Honest read:** this is a Radxa-proprietary encoding consumed by Radxa's own patch in the Rockchip HWC. The `vendor.radxa.*` namespace = Radxa, not Rockchip. It is *not* part of AOSP and has no upstream documentation. The comment's own example (`8-0000-1000-...`) and the actual value disagree on which digits are which, and the trailing comment disagrees with both.

To know its exact effect you must read the consumer, which lives outside our scope: `vendor/rockchip/hardware/interfaces` or the Radxa HWC patch. **Flagged as a to-verify item.** What we can say for certain: it declares the display pipeline topology (which connectors exist, which VOP drives them, which are enabled), and it works alongside `vendor.hwc.device.primary`/`extend` above.

### Lines 69–71: The Waveshare Touchscreen IDC File

```makefile
# Waveshare 7-inch HDMI touchscreen configuration
PRODUCT_COPY_FILES += \
    device/rockchip/rk3588/RadxaRock5BGen2/idc/Vendor_0eef_Product_0005.idc:\
    $(TARGET_COPY_OUT_VENDOR)/usr/idc/Vendor_0eef_Product_0005.idc
```

`PRODUCT_COPY_FILES` format is `<source>:<destination>` — copied verbatim into the image. Destination `$(TARGET_COPY_OUT_VENDOR)` expands to `vendor` (or `system/vendor` on legacy layout); the build resolves it per partition scheme.

`.idc` = Input Device Configuration. Read by `InputReader` in `system_server` when an input device appears. Naming convention: `Vendor_<VID>_Product_<PID>.idc` → `Vendor_0eef_Product_0005` = USB VID `0x0eef`, PID `0x0005` = Standard Microsystems / *Goodix*-family touch controller used by Waveshare DSI/HDMI touch panels.

So: the panel is a USB-attached touchscreen (VID/PID identified), and the `.idc` supplies orientation, axis scaling, and touch calibration properties. The comment says "7-inch HDMI touchscreen": HDMI for video, USB for touch.

:::note
Note this *contradicts* `vendor.hwc.device.primary=HDMI-A,DP` + `extend=DSI` only in that it names a different physical panel — both can coexist, since the IDC matches on USB VID/PID at runtime, independent of which display is primary.
:::

We read the file's contents in Session 7 (it's 14 lines). `PRODUCT_COPY_FILES` is the low-overhead way to install a prebuilt config file. Contrast with `PRODUCT_PACKAGES`, which builds/copies a *module*.

### Lines 73–85: Packages

```makefile
PRODUCT_PACKAGES += radxa_overlay
```

`PRODUCT_PACKAGES` = list of module names (from some `Android.mk`/`Android.bp`) to build and install. `radxa_overlay` is a RRO/static resource-overlay APK contributed by Radxa (defined outside our scope, likely in `vendor/rockchip` or `device/rockchip/rk3588/overlay`'s module). RROs override framework resources at *runtime* without recompiling the framework — the modern counterpart to `DEVICE_PACKAGE_OVERLAYS`, which is compile-time.

```makefile
# libgpiod
PRODUCT_PACKAGES += \
      RockchipPinnerService \
      gpioset \
      gpiomon \
      gpioinfo \
      gpioget \
      gpiofind \
      gpiodetect \
      libgpiod
```

libgpiod plus its 6 CLI tools. The modern Linux GPIO userspace API (chardev, `/dev/gpiochipN`), replacing the deprecated sysfs `/sys/class/gpio`. Having these means you can poke GPIOs from adb shell — directly relevant to an SBC:

| Tool | Purpose |
|---|---|
| `gpiodetect` | List chips |
| `gpioinfo` | Lines, direction, bias, drive |
| `gpioget` / `gpioset` | Read/write a line |
| `gpiomon` | Wait for edge events (interrupts) |
| `gpiofind` | Look up a line by name/consumer |

**`RockchipPinnerService`** — a Rockchip system service for pin muxing: RK3588 pins can serve many functions (GPIO / I2S / PWM / SPI / UART), and this service lets userspace re-pin a header at runtime ("pinner" = pin multiplexer). This is the SBC-specific 12-pin-header control service — it also appears in `rk3588/device.mk`, so it's a SoC-level feature that Gen2 re-declares (harmless duplicate; `PRODUCT_PACKAGES` is a set).

:::caution
Sepolicy consequence: `gpioset`/`gpiomon` in a shell domain need permission on `/dev/gpiochip*`. Expect a `.te` rule in `common/sepolicy` or `rk3588/sepolicy_vendor` granting it — if GPIO commands fail with `avc: denied`, that's where to look.
:::

## Build-Time Image Generators

`AndroidBoard.mk` is a special filename in the AOSP make flow: it is included early, at board-config time, before the general module scan. Used for rules that must generate files *other* makefiles then reference.

```makefile
# generate fstab file for device
-include device/rockchip/common/build/rockchip/RebuildFstab.mk

# generate dtbo image for device
-include device/rockchip/common/build/rockchip/RebuildDtboImg.mk

# generate parameter.txt for device
-include device/rockchip/common/build/rockchip/RebuildParameter.mk
```

`-include` (leading hyphen) = "include if it exists, don't error if it doesn't." Plain `include` fails the build on a missing file. That robustness matters here because these generator makefiles live in `common/` and differ across BSP versions. Compare lines 22–24 of `RadxaRock5BGen2.mk`, which use bare `include` — those are mandatory.

| Generator | Produces | Inputs |
|---|---|---|
| `RebuildFstab.mk` | `fstab.rk30board` (mounted by init) | `fstab_box.in` template + partition names from `parameter.txt` + A/B flag |
| `RebuildDtboImg.mk` | `dtbo.img` | `dt-overlay.in` (`PRODUCT_DTBO_TEMPLATE`, line 19) |
| `RebuildParameter.mk` | `parameter.txt` (partition table) | `config.cfg`, `parameter_nor.txt` |

This is why no fstab file exists in `RadxaRock5BGen2/` — it is *generated* from a template by `RebuildFstab.mk`, not checked in. The Gen2 dir has `recovery.fstab` (hand-written, for recovery only) but the normal boot fstab comes from generation. Confirmed: `ls` of the Gen2 dir shows no plain `fstab*` file. All three are read in full in Session 3.

## Summary — The Dependency Graph

```
lunch RadxaRock5BGen2-userdebug
  │
  ├─ reads rk3588/AndroidProducts.mk          (finds the product, picks variant)
  │
  └─ RadxaRock5BGen2/RadxaRock5BGen2.mk
       │
       ├── [BUILD SIDE — `include`, variables shared]
       │    ├─ common/build/rockchip/DynamicPartitions.mk   (first: sets sizes)
       │    ├─ RadxaRock5BGen2/BoardConfig.mk               (yours)
       │    │    └─ rk3588/BoardConfig.mk                   (SoC)
       │    │         └─ (A/B branches → common/BoardConfig_AB.mk,
       │    │                unused: AB=false)
       │    └─ common/BoardConfig.mk                        (platform, 455 l)
       │
       ├── [IMAGE SIDE — `inherit-product`, lists merged]
       │    ├─ rk3588/device.mk                             (SoC packages/props)
       │    └─ common/device.mk                             (1144 l → modules/*)
       │
       └─ AndroidBoard.mk (-include, generators)
            ├─ RebuildFstab.mk      → fstab.rk30board (generated)
            ├─ RebuildDtboImg.mk    → dtbo.img  (effectively off:
            │                         BOARD_BUILD_DTBO_IMAGE:=false)
            └─ RebuildParameter.mk  → parameter.txt
```

Also active: `rk3588/Android.mk` + `*/Android.mk` → `all-makefiles-under` (module defs).

## Verified Facts About Gen2

From this session:

- **Non-A/B device** — `BOARD_USES_AB_IMAGE := false`, `BOARD_ROCKCHIP_VIRTUAL_AB_ENABLE := false`
- **NVMe/spi boot path is on** — `BOARD_USES_SPI_NVME_BOOT := true`, `PRODUCT_BOOT_DEVICE := fe150000.pcie`, `PRODUCT_UBOOT_CONFIG := rk3588_rock5bplus_nvme` → your device boots from NVMe, not eMMC; the eMMC lines are the else branch
- **Kernel DTS:** `rk3588-rock-5b-gen2`, defconfigs: `rockchip_defconfig`, `android-11.config`, `rock5b_gen2.config`, `rtl8125.config`, `bcm_sdio_wifi.config` → NIC = Realtek RTL8125 (2.5GbE), WiFi/BT = Broadcom SDIO
- **DTB goes into boot.img**, no separate dtbo partition
- **HDMI is primary display**, DSI is extension; LCD density 280
- **No GMS** → no Play Store, uncertified build
- **Screen-off and keyguard disabled** via overlay
- **GPIO tools + RockchipPinnerService** present (12-pin header access works)

## Open Items to Verify Later

1. `vendor.radxa.display.init` digit semantics — needs the HWC consumer outside scope
2. Overlay precedence: does `rk3588/overlay/.../defaults.xml` shadow the Gen2 file for shared keys? (read both in Session 7)
3. Is `PRODUCT_DTBO_TEMPLATE` dead code given `BOARD_BUILD_DTBO_IMAGE := false`?
4. Tablet Dalvik heap profile on an SBC — intended? (line 27)

---

Next: Session 2 covers `rk3588/RadxaRock5BGen2/BoardConfig.mk` (62 l) → `rk3588/BoardConfig.mk` → `common/BoardConfig.mk` (455 l). This is where partition layout, AVB, filesystem types, kernel/uboot config, and the NVMe boot decision are actually made — and where we'll confirm the "spi+nvme boot" finding from today.
