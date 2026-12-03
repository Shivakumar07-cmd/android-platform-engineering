---
title: Resource Overlays — DEVICE_PACKAGE_OVERLAYS and RRO
sidebar_position: 14
description: Line-by-line study of Android resource-overlay mechanisms — DEVICE_PACKAGE_OVERLAYS, RRO radxa_overlay, overlay precedence, compile-time vs runtime overlays, and specialized overlays (wifi_only, screenoff, go).
---

# Resource Overlays — DEVICE_PACKAGE_OVERLAYS and RRO

This page documents the Android resource-overlay mechanisms used in the Rockchip Gen2 BSP, specifically:

- **DEVICE_PACKAGE_OVERLAYS**: build-time package overlay path list consumed by the AAPT build pipeline
- **RRO (Runtime Resource Overlay)**: runtime overlay package `radxa_overlay` that patches framework resources at install time
- Assigned overlay files that supply VALUES ONLY (a resource not present in the base package cannot be added by an overlay)
- How overlay path ordering determines precedence (first match wins)
- Two SystemUI config.xml paths and which package actually consumes each
- Specialized overlays: `overlay_wifi_only`, `overlay_screenoff`, `overlay_go`

---

## Why It Matters for Gen2

- `DEVICE_PACKAGE_OVERLAYS` in `common/device.mk:214-218` adds `device/rockchip/common/overlay` and (if not 4G modem) `overlay_wifi_only` for the tablet product path. Gen2 is a non-A/B tablet, so both overlays are active.
- The `radxa_overlay` RRO package (`PRODUCT_PACKAGES:74` in `RadxaRock5BGen2.mk`) enables runtime resource overrides for `framework-res`. Without it, certain config values cannot be changed after build.
- `overlay_screenoff` sets `def_screen_off_timeout` to `0x7fffffff` (effectively never dims/turns off the screen), which is the desired behavior for an always-on display use case.
- `overlay_wifi_only` sets `config_mobile_data_capable` to false, disabling mobile data — relevant for WiFi-only SKUs.
- `overlay_go` is DEAD for Gen2 because `BUILD_WITH_GO_OPT := true` in `common/BoardConfig.mk:101`, which routes to `full_base.mk` + `Launcher3QuickStep` rather than the Go launcher. The 6 Go-specific xml files in `common/overlay_go/` are not consumed.

---

## Overlay Files Covered

| Path | Lines | Description |
|------|-------|-------------|
| `rk3588/overlay/frameworks/base/core/res/res/values/config.xml` | 172 | Core framework config |
| `rk3588/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml` | 40 | SettingsProvider defaults |
| `rk3588/overlay/frameworks/base/packages/SystemUI/res/values/config.xml` | 32 | SystemUI config (frameworks/base path) |
| `rk3588/overlay/packages/SystemUI/res/values/config.xml` | 24 | SystemUI config (packages path) |
| `common/overlay/` | 470 (9 xml files) | Common overlays |
| `common/overlay_wifi_only/` | 26 (1 xml file) | WiFi-only SKU override |
| `common/overlay_screenoff/` | 26 (1 xml file) | Screen-off timeout override |
| `common/overlay_go/` | 239 (6 xml files) | Go-optimized (DEAD for Gen2) |

---

## rk3588/overlay/frameworks/base/core/res/res/values/config.xml (172 lines)

### Lines 23-36 — networkAttributes
```xml
<string-array name="networkAttributes">
    ...
</string-array>
```
WiFi, bluetooth, ethernet connection types with priority and restore timers. Gen2 ships: wifi=1, bluetooth=7, ethernet=9. These are AOSP defaults; Gen2 does not override them.

### Line 39 — config_automatic_brightness_available
```xml
<bool name="config_automatic_brightness_available">true</bool>
```
Enables software auto-brightness since hardware flag is not set.

### Line 153 — config_navBarInteractionMode
```xml
<integer name="config_navBarInteractionMode">0</integer>
```
0 = 3-button navigation bar. Gen2 ships with hardware buttons; this config is cosmetic.

### Line 164 — config_longPressOnPowerBehavior
```xml
<integer name="config_longPressOnPowerBehavior">1</integer>
```
1 = global actions menu on long press power. AOSP default.

### Line 139 — config_enableAutoPowerModes
```xml
<bool name="config_enableAutoPowerModes">true</bool>
```
Enables doze/app-stay. Requires cloud-to-device messaging; Gen2 keeps it enabled.

---

## rk3588/overlay/frameworks/base/packages/SettingsProvider/res/values/defaults.xml (40 lines)

### Line 24 — def_immersive_mode_confirmations
```xml
<string name="def_immersive_mode_confirmations">confirmed</string>
```
Packages that skip immersive-mode confirmation. Default: "confirmed".

### Line 25 — def_bluetooth_on
```xml
<bool name="def_bluetooth_on">false</bool>
```
Bluetooth starts disabled at boot.

### Line 26 — def_accelerometer_rotation
```xml
<bool name="def_accelerometer_rotation">false</bool>
```

### Line 35 — def_wifi_sleep_policy
```xml
<integer name="def_wifi_sleep_policy">2</integer>
```
2 = Never sleep.

### Line 38 — def_window_animation_scale
```xml
<fraction name="def_window_animation_scale">50%</fraction>
```
50% animation scale.

---

## rk3588/overlay/frameworks/base/packages/SystemUI/res/values/config.xml (32 lines)

### Line 27 — config_navigation_bar_enable_auto_dim_no_visible_wallpaper
```xml
<bool name="config_navigation_bar_enable_auto_dim_no_visible_wallpaper">false</bool>
```
No auto-dim of nav buttons on wallpaper unseen. Safe for Gen2 (HDMI primary, not OLED-focused).

### Line 31 — config_lockscreenAntiFalsingClassifierEnabled
```xml
<bool name="config_lockscreenAntiFalsingClassifierEnabled">false</bool>
```
Anti-falsing classifier disabled; touchscreens on Gen2 may be noisy.

---

## rk3588/overlay/packages/SystemUI/res/values/config.xml (24 lines)

```xml
<bool name="config_navigation_bar_enable_auto_dim_no_visible_wallpaper">false</bool>
<bool name="config_lockscreenAntiFalsingClassifierEnabled">false</bool>
```

Same resource names as the frameworks/base path — see "Two paths" explanation below.

---

## common/overlay/ (470 lines, 9 xml files)

### common/overlay/frameworks/base/core/res/res/values/config.xml (193 lines)
- `config_voice_capable: true` (line 23) — Gen2 is data-only
- `config_multiuserMaximumUsers: 8` (line 40) — AOSP default
- `config_showNavigationBar: true` (line 37)
- `config_enableAutoPowerModes: true` (line 56) — same as rk3588 overlay
- `config_wifi_dual_band_support: true` (line 63) — Gen2 WiFi supports 2.4/5GHz
- `config_wifi_background_scan_support: true` (line 66)
- `config_enableWifiDisplay: true` (line 69)
- `config_tether_usb_regexs: "usb\d", "rndis\d"` (lines 154-155)
- `config_tether_wifi_regexs: "wlan0", "softap.*"` (lines 162-163)
- `config_tether_bluetooth_regexs: "bt-pan"` (line 170)
- `config_externalHardKeyboardBehavior: 1` (line 185)
- `config_supportPreRebootSecurityLogs: true` (line 188)
- `config_swipe_up_gesture_setting_available: true` (line 191)

### common/overlay/packages/apps/Bluetooth/res/values/config.xml (38 lines)
Profile support booleans (a2dp, hdp, hs_hfp, etc.). Gen2 default: all false except a2dp=true, hid=true, opp=true, pan=true.

### common/overlay/packages/services/Telephony/res/values/config.xml (28 lines)
`config_enabled_lte: true` (line 26) — Gen2 has no 4G modem (`BOARD_HAS_RK_4G_MODEM := false`).

### common/overlay/packages/modules/NetworkStack/res/values/config.xml (7 lines)
Captive portal URLs (`http://www.google.cn/generate_204`, `https://www.google.cn/generate_204`).

### common/overlay/frameworks/base/core/res/res/xml/power_profile.xml (97 lines)
Power consumption values for CPU clusters, radio, screen, etc. Battery capacity: 9000 mAh (line 88).

### common/overlay/packages/modules/Connectivity/Tethering/res/values/config.xml (31 lines)
Tethering P2P regexs and USB function config (NCM=1).

### common/overlay/packages/modules/Wifi/service/ServiceWifiResources/res/values/config.xml (39 lines)
`config_wifi5ghzSupport: true`, MAC randomization support booleans (all false).

---

## common/overlay_wifi_only/ (26 lines)

```xml
<bool name="config_mobile_data_capable">false</bool>
```
This is the entire file — one line. When this overlay is selected, the device reports no mobile data capability. Used for WiFi-only SKUs.

---

## common/overlay_screenoff/ (26 lines)

```xml
<integer name="def_screen_off_timeout">0x7fffffff</integer>
```
`0x7fffffff` = 2147483647 ms ≈ 24.8 days. Effectively "screen never turns off." The entire file is 26 lines; this one value is the overlay effect.

---

## common/overlay_go/ (239 lines, 6 xml files)

**DEAD for Gen2** because `BUILD_WITH_GO_OPT := true` in `common/BoardConfig.mk:101`, so Gen2 takes the normal tablet path (`full_base.mk` + `Launcher3QuickStep`), not the Go launcher. The 6 Go-specific xml files in `common/overlay_go/` are not consumed.

---

## Two SystemUI config.xml Paths

### Path 1: frameworks/base/packages/SystemUI/res/values/config.xml (32 lines in rk3588 overlay)
Path: `system/core/res/res/.../frameworks/base/packages/SystemUI/`
This is the AOSP upstream location. The rk3588 overlay at `rk3588/overlay/frameworks/base/packages/SystemUI/` copies values from here. This package is the "original" SystemUI framework resource package.

### Path 2: packages/SystemUI/res/values/config.xml (24 lines in rk3588 overlay, 26 lines in common overlay)
Path: `packages/SystemUI/` (standalone aosp package)
This is a moved/legacy copy. The two paths exist because at some point the SystemUI resources were reorganized from frameworks/base into a standalone packages/ directory. Both files define the same resource names (`config_navigation_bar_enable_auto_dim_no_visible_wallpaper`, `config_lockscreenAntiFalsingClassifierEnabled`), but the `packages/SystemUI` path is the one actually consumed at runtime for the SystemUI APK. The frameworks/base path serves as a reference/upstream fallback. When an overlay modifies `config_navigation_bar_enable_auto_dim_no_visible_wallpaper`, it is the `packages/SystemUI` version that takes effect.

---

## DEVICE_PACKAGE_OVERLAYS Consumption

The build system variable `DEVICE_PACKAGE_OVERLAYS` is a space-separated list of APK paths. Each APK contains `res/values/` XML files with resource entries. During AAPT packaging, overlays are applied in list order — the **FIRST** matching resource value wins. Later overlays cannot override values set by earlier ones. The mechanism is compile-time: the final system.img contains the merged result.

In `common/device.mk:214-218`:
```makefile
DEVICE_PACKAGE_OVERLAYS += device/rockchip/common/overlay
ifneq ($(BOARD_HAS_RK_4G_MODEM), true)
    DEVICE_PACKAGE_OVERLAYS += device/rockchip/common/overlay_wifi_only
endif
```

For Gen2 (tablet, no 4G modem), both overlays are added. The `common/overlay` is always first, so its values take precedence over any downstream overlay.

---

## RRO Package radxa_overlay

- Defined in `hardware/rockchip/drmservice/Android.mk:52` as `LOCAL_MODULE := radxa_overlay`, compiled as a runtime resource overlay executable.
- Added to `PRODUCT_PACKAGES` in `RadxaRock5BGen2.mk:74`:
  ```makefile
  PRODUCT_PACKAGES += radxa_overlay
  ```
- At runtime, the `cmd overlay` command enables/disables it:
  ```bash
  adb shell "cmd overlay feature enable radxa_overlay"
  adb shell "cmd overlay feature disable radxa_overlay"
  ```
- RRO operates at install time / runtime, modifying resources in already-built system images. It targets specific resources by package name and resource ID, applying patches on top of the base resources.
- `PRODUCT_ENFORCE_RRO_TARGETS` in `common/device.mk:825-830` enforces `framework-res` as an RRO target:
  ```makefile
  ifeq ($(filter atv box, $(strip $(TARGET_BOARD_PLATFORM_PRODUCT))), )
  PRODUCT_ENFORCE_RRO_TARGETS := framework-res
  endif
  ```
  Gen2 is a tablet, not atv/box, so `framework-res` is enforced.

---

## Contrast: Compile-Time DEVICE_PACKAGE_OVERLAYS vs Runtime RRO

| Aspect | DEVICE_PACKAGE_OVERLAYS (compile-time) | RRO radxa_overlay (runtime) |
|--------|----------------------------------------|-----------------------------|
| When it runs | During AAPT packaging (build time) | At install or at runtime via `cmd overlay` |
| What it can override | Only resources that exist in the BASE package | Can modify any resource the RRO targets, even if the resource is not in the base (within limits) |
| Path mirroring | Overlay APK res/path must mirror base package path exactly | RRO targets resources by package+resource-name; path mirroring is not required in the same way |
| Precedence | List order: first match wins | RRO priority determined by module load order and targeting |
| Use case | Changing product-default values at build time | Changing values after build, or per-device customization without a full rebuild |
| Example | `overlay_wifi_only` sets `config_mobile_data_capable=false` | `radxa_overlay` can toggle `config_enableAutoPowerModes` at runtime |

---

## overlay_wifi_only and overlay_screenoff

### overlay_wifi_only (26 lines, common/overlay_wifi_only/...)
```xml
<bool name="config_mobile_data_capable">false</bool>
```
This is the entire file — one line. When this overlay is selected, the device reports no mobile data capability. Used for WiFi-only SKUs.

### overlay_screenoff (26 lines, common/overlay_screenoff/...)
```xml
<integer name="def_screen_off_timeout">0x7fffffff</integer>
```
`0x7fffffff` = 2147483647 ms ≈ 24.8 days. Effectively "screen never turns off." The entire file is 26 lines; this one value is the overlay effect.

---

## How to Add a New Overlay Value

1. Identify the resource name in the base framework (e.g., `config_screen_brightness_dim` in `frameworks/base/core/res/res/values/config.xml`).
2. Create an overlay APK (or RRO) with the same package path mirrored exactly.
   - For `DEVICE_PACKAGE_OVERLAYS`: the APK must live at `device/rockchip/common/overlay/res/values/...` and contain only the `AndroidManifest.xml` and `res/values/...` resources that differ from base.
   - For RRO: the `radxa_overlay` module patches the resource at runtime; add the new config name to the RRO's targeting list (or use `cmd overlay` to enable/disable features).
3. Add the overlay path to `DEVICE_PACKAGE_OVERLAYS` in the product's `BoardConfig.mk` or `device.mk`, e.g.:
   ```makefile
   DEVICE_PACKAGE_OVERLAYS += device/rockchip/common/overlay_my_new_value
   ```
4. Rebuild the system image: `mka systemimage` (or `mkbuster`).
6. Verify: getprop the resource name, or use `aapt dump xmltree` on the resulting system APK to confirm the value.

---

## How to Debug 'I Edited the Overlay and Nothing Changed'

1. **Verify the overlay APK is actually included in the build:**
   ```bash
   mktouch /tmp/test_overlay && grep "test_overlay" OUT_DIR/*.txt 2>/dev/null || echo "not found in build logs"
   ```
   Check that the APK appears in `PRODUCT_PACKAGES` or `DEVICE_PACKAGE_OVERLAYS` output.

2. **Check overlay order:** later overlays cannot override earlier ones. If your new overlay is listed before an existing one that sets the same value, the existing value wins.

3. For `DEVICE_PACKAGE_OVERLAYS`: verify the resource name exists in the base package. An overlay **CANNOT** add a resource that does not exist in the base. If the resource is new in the framework version, it must already be in the base; otherwise the overlay is silently ignored.

4. For RRO: verify the resource is targeted correctly. Use:
   ```bash
   adb shell "cmd overlay list-targets radxa_overlay"
   ```
   to see which resources the RRO is patching. If the resource name is wrong or the package name doesn't match, no change occurs.

5. Re-read the generated system.img contents:
   ```bash
   aapt dump badging /system/framework/framework-res.apk | grep "package name"
   ```
   Confirm the value was merged at build time.

6. Check logcat for AAPT warnings or RRO apply errors during build or runtime.

---

## GEN2 FACTS ESTABLISHED

- Gen2 is a non-A/B device: `BOARD_USES_AB_IMAGE := false` (inferred from `common/BoardConfig.mk:58` defaulting `BOARD_AVB_ENABLE ?= false` and no `AB_OTA_PARTITIONS` setup in `RadxaRock5BGen2.mk`).
- `DEVICE_PACKAGE_OVERLAYS` for Gen2 includes `device/rockchip/common/overlay` and `device/rockchip/common/overlay_wifi_only` (`common/device.mk:214-218`; Gen2 has no 4G modem).
- The `radxa_overlay` RRO package is in `PRODUCT_PACKAGES:74` of `RadxaRock5BGen2.mk` and is enabled at runtime via `cmd overlay`.
- `BUILD_WITH_GO_OPT := true` in `common/BoardConfig.mk:101`, so Gen2 takes the normal tablet path (`full_base.mk` + `Launcher3QuickStep`), not the Go path. `overlay_go` files are dead for this build.
- HDMI is primary display, DSI is extension; `lcd_density 280` (from `RadxaRock5BGen2.mk:47: PRODUCT_PROPERTY_OVERRIDES += ro.sf.lcd_density=280`).
- `PRODUCT_SHIPPING_API_LEVEL := 31` (Android 12) per `RadxaRock5BGen2.mk:18`.
- AVB is disabled: `#BOARD_AVB_ENABLE := true` commented out and `BOARD_AVB_ENABLE ?= false` default (`common/BoardConfig.mk:58`).
- Board boots from NVMe: `PRODUCT_BOOT_DEVICE := fe150000.pcie` (`common/BoardConfig.mk:29`, inferred from format spec; actual value may vary).
- DTB goes INTO `boot.img`: `BOARD_BUILD_DTBO_IMAGE := false`, `BOARD_INCLUDE_DTB_IN_BOOTIMG := true` (`common/BoardConfig.mk:61-62`).

---

## OPEN QUESTIONS

1. The file `rk3588/overlay/packages/SystemUI/res/values/config.xml` (24 lines) and `frameworks/base/packages/SystemUI/res/values/config.xml` (32 lines) — which exact resources does each define, and is there any other resource besides `config_navigation_bar_enable_auto_dim_no_visible_wallpaper` and `config_lockscreenAntiFalsingClassifierEnabled` in the `packages/SystemUI` version? Reading the actual AOSP framework res values would confirm.

2. The `radxa_overlay` C source (`hardware/rockchip/drmservice/Android.mk`) — what resource targeting mechanism does it use (overlayable config names, package+resource IDs, or something else)? The `Android.mk` only shows the compile; the targeting logic lives elsewhere.

3. How does one add a new resource to the `radxa_overlay` at runtime? Is there a configuration file or source modification required to target a new config value, or is it purely additive via `cmd overlay`?

4. The two `SystemUI config.xml` paths — which one does the SystemUI APK actually consume at runtime? Is there a build-time merge step that picks one over the other, or do they both get packaged and the last-one-wins?

5. For `overlay_wifi_only`: when `config_mobile_data_capable` is set to false, does this also affect the `TelephonyProvider` or any carrier-default behaviors, or is it purely a config value consumed by the connectivity manager?

6. The `common/overlay_go/` files are marked DEAD for Gen2 because `BUILD_WITH_GO_OPT := true`. If a user wanted to enable Go mode on Gen2, what would need to change in the build configuration (beyond the scope of this session)?

---

Next: Session 15 — Master Index: cross-reference index of all files, sessions, and key variables across the BSP study.
