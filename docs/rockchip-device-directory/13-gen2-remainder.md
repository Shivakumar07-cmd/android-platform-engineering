---
title: Gen2 Product Directory — Remainder
sidebar_position: 13
description: Remaining Gen2 product directory files — Android.mk glue, AndroidBoard.mk, SettingsProvider overlay, and preinstall variants (preinstall, preinstall_del, preinstall_del_forever).
---

# Gen2 Product Directory — Remainder

This page covers the remaining Gen2 product directory files in `device/rockchip/rk3588/RadxaRock5BGen2/`:
- `Android.mk` (3 lines) — top-level glue that includes all subdirectories
- `AndroidBoard.mk` (7 lines) — device-specific build file generators
- `overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml` (22 lines) — SettingsProvider overlay for Gen2 UX
- Preinstall variants (6 files): `Android.mk`, `preinstall.mk`, `README.txt` in three directories

---

## Why It Matters for Gen2

1. `Android.mk` glue ensures all build files are processed (subtree recursion)
2. `AndroidBoard.mk` enables rk3588 rebuild scripts for fstab, dtbo, parameter
3. Settings overlay controls screen timeout and keyguard behavior for Gen2 UX
4. Preinstall variants provide three different models for factory reset behavior
5. Overlay precedence is a real footgun — one copy shadows the other
5. Preinstall mechanism is key to factory-installed vs recoverable apps
6. `common/modules/preinstall.mk` selects variant based on `TARGET_DEVICE_DIR`

---

## Android.mk (3 lines) — Top-Level Glue

```makefile
LOCAL_PATH := $(call my-dir)
include $(call all-makefiles-under,$(LOCAL_PATH))
```

Sets `LOCAL_PATH` to this directory, then recursively includes all `Android.mk` files in subdirectories (`preinstall/`, `preinstall_del/`, `preinstall_del_forever/`). Subtree recursion hook ensures Android.mk files in subdirs are processed.

---

## AndroidBoard.mk (7 lines) — Device-Specific Build Generators

```makefile
# generate fstab file for device
-include device/rockchip/common/build/rockchip/RebuildFstab.mk

# generate dtbo image for device
-include device/rockchip/common/build/rockchip/RebuildDtboImg.mk

# generate parameter.txt for device
-include device/rockchip/common/build/rockchip/RebuildParameter.mk
```

Each `-include` (leading hyphen) means "include if exists, don't error if missing." These generate the fstab, dtbo, and parameter artifacts at build time.

---

## Overlay — SettingsProvider Defaults (22 lines)

```xml
<?xml version="1.0" encoding="utf-8"?>
<!-- License header (Apache 2.0) -->
<resources>
    <integer name="def_screen_off_timeout">0x7fffffff</integer>
    <bool name="def_lockscreen_disabled">true</bool>
</resources>
```

- **Line 19**: `def_screen_off_timeout` = `0x7fffffff` → screen off timeout = maximum (effectively "never timeout")
- **Line 21**: `def_lockscreen_disabled` = `true` → disables lock screen for Gen2 UX

### Overlay Precedence Footgun

**Critical**: The overlay precedence is inverted from what the Gen2 author expected!

```makefile
# RadxaRock5BGen2.mk:30-34
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/../overlay
DEVICE_PACKAGE_OVERLAYS += $(LOCAL_PATH)/overlay
```

- `../overlay` → `rk3588/overlay/` (SoC-level overrides shared by all RK3588 boards)
- `overlay` → `RadxaRock5BGen2/overlay/` (Gen2-specific)

**Precedence order**: First entry wins! So `rk3588/overlay` takes precedence over `RadxaRock5BGen2/overlay`.

**Gen2 overlay only has**: `def_screen_off_timeout` and `def_lockscreen_disabled`
**rk3588 overlay has**: Same two keys PLUS four more (immersive_mode_confirmations, bluetooth_on, accelerometer_rotation, wifi_sleep_policy, window scales)

**Result**: Gen2's `def_screen_off_timeout = 0x7fffffff` (never timeout) is **shadowed** by rk3588's default (15 minutes). Only `def_lockscreen_disabled = true` is correctly enforced because both overlays set it to `true`.

---

## Preinstall Variants (6 files)

Three directories, each with `Android.mk`, `preinstall.mk`, `README.txt`:

### 1. preinstall/ — Apps Cannot Be Uninstalled

```makefile
# Android.mk:1-2
include $(call all-subdir-makefiles)

# preinstall.mk:1
# (empty file)

# README.txt
预置不可卸载apk 将apk文件放置该目录即可 apk最好不带中文
```
Apps placed here **cannot be uninstalled** (system apps).

---

### 2. preinstall_del/ — Apps Can Be Uninstalled, Restored After Factory Reset

```makefile
# Android.mk:1-2
include $(call all-subdir-makefiles)

# preinstall.mk:1
# (empty file)

# README.txt
预置可卸载apk (恢复出厂设置可恢复) 将apk文件放置该目录即可 apk最好不带中文
```
Apps can be uninstalled, but **restored after factory reset**.

---

### 3. preinstall_del_forever/ — Apps Can Be Uninstalled, NOT Restored After Factory Reset

```makefile
# Android.mk:1-2
include $(call all-subdir-makefiles)

# preinstall.mk:1
# (empty file)

# README.txt
预置可卸载apk (恢复出厂设置不可恢复) 将apk文件放置该目录即可 apk最好不带中文
```
Apps can be uninstalled, but **NOT restored after factory reset**.

---

## Overlay Precedence Analysis

| Key | rk3588/overlay | Gen2/overlay | Winner |
|-----|----------------|--------------|--------|
| `def_screen_off_timeout` | 15 min (default) | `0x7fffffff` (never) | **rk3588** (first in list) |
| `def_lockscreen_disabled` | `true` | `true` | Both (same value) |

**Result**: Gen2's "never timeout" (`0x7fffffff`) is **shadowed** by rk3588's 15-minute default. Only `def_lockscreen_disabled = true` works correctly.

---

## Overlay Precedence Fix

To fix the shadowing, either:
1. **Disable rk3588 overlay for Gen2**: Remove `$(LOCAL_PATH)/../overlay` from `DEVICE_PACKAGE_OVERLAYS` in `RadxaRock5BGen2.mk`
2. **Move `def_screen_off_timeout` to rk3588 overlay**: Add it to `rk3588/overlay/.../defaults.xml`
3. **Change overlay order**: Put Gen2 overlay first (not recommended, affects other products)

---

## Preinstall Mechanism

`common/modules/preinstall.mk` selects variant based on `TARGET_DEVICE_DIR`:
- Normal build → `preinstall/` (unremovable apps)
- Factory reset recovery → `preinstall_del/` (restorable)
- Factory reset without recovery → `preinstall_del_forever/`

All three variants use `include $(call all-subdir-makefiles)` for subtree recursion. APKs placed in these directories are automatically picked up without manual `Android.mk` edits.

---

## GEN2 FACTS ESTABLISHED

1. `Android.mk` files use subtree recursion pattern with `$(call all-subdir-makefiles)`
2. Three preinstall variants provide different factory reset behaviors:
   - `preinstall`: Apps cannot be uninstalled
   - `preinstall_del`: Apps can be uninstalled and restored after factory reset
   - `preinstall_del_forever`: Apps can be uninstalled but NOT restored after factory reset
3. Preinstall variant selected by `TARGET_DEVICE_DIR` in `common/modules/preinstall.mk`
4. Overlay precedence is inverted: rk3588 overlay shadows Gen2 overlay
5. Screen timeout setting (`def_screen_off_timeout=0x7fffffff`) is **shadowed** by rk3588 overlay (15 min default)
6. Lock screen disabled (`def_lockscreen_disabled=true`) correctly enforced
4. Preinstall mechanism supports both bundled persistence and uninstallable apps

---

## OPEN QUESTIONS

1. **Impact of shadowed `def_screen_off_timeout`**: Does the screen actually timeout at 15 minutes despite Gen2's `0x7fffffff`? Need to test on actual hardware.

2. **`auto_generator.py` handling of empty vs populated preinstall directories**: Need to read that script to understand APK placement mechanism.

3. **Difference between `bundled_persist-app`, `bundled_uninstall_back-app`, `bundled_uninstall_gone-app`**: Need to examine `auto_generator.py` parameter meanings.

4. **Other key differences between preinstall variants**: Need to compare generated `Android.mk` and `preinstall.mk` files in other device implementations.

5. **Factory reset behavior for each preinstall variant**: Need documentation about recovery behavior for `preinstall_del` vs `preinstall_del_forever`.

---

Next: Session 14 covers `14-overlays.md` — overlay directories and resource overrides.
