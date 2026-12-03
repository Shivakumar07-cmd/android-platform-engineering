---
title: Common SEPolicy — Android SELinux Configuration
sidebar_position: 9
description: Line-by-line study of Android SELinux (SEPolicy) configuration in device/rockchip/common/sepolicy — MAC policies, context definitions, and Gen2-specific rules.
---

# Common SEPolicy — Android SELinux Configuration

This page covers the Android SELinux (SEPolicy) configuration in `device/rockchip/common/sepolicy`. The 118 files include mandatory access control (MAC) policies, context definitions (file_contexts, property_contexts, genfs_contexts, service_contexts, hwservice_contexts), and configuration files (mac_permissions.xml, keys.conf, te_macros). These files define the security boundaries for hardware abstraction layers (HALs), system services, and apps on the Rockchip platform.

---

## Why It Matters for Gen2

- `BOARD_USES_ROOT_PERMISSION := true` requires relaxing strict SELinux boundaries for shell and init domains to allow root-like access.
- Hardware access (e.g., `/dev/gpiochip`) for libgpiod tools must be explicitly granted in vendor/device.te for user-space control.
- Proprietary Rockchip services (rknn_server, RockchipPinnerService) require custom sepolicy domains defined in vendor/*.te files.
- sepolicy determines if untrusted apps can communicate with proprietary HALs (e.g., RKNN, Rockit).
- Incorrect sepolicy leads to 'avc: denied' messages in dmesg, causing functional failures for hardware interfaces or service startup.

---

## Mechanism: sepolicy.mk

```makefile
# device/rockchip/common/modules/sepolicy.mk:17-21
PRODUCT_SEPOLICY_SPLIT := true
BOARD_SEPOLICY_DIRS ?=     device/rockchip/common/sepolicy/vendor     device/rockchip/$(TARGET_BOARD_PLATFORM)/sepolicy_vendor
```

The `BOARD_SEPOLICY_DIRS` variable defines the paths searched for sepolicy files. For Gen2, the build system merges rules from `common/sepolicy/vendor` and `device/rockchip/rk3588/sepolicy_vendor` (target platform). The split policy model (`PRODUCT_SEPOLICY_SPLIT := true`) separates platform and vendor policies for compliance.

---

## Context Files

### file_contexts
```makefile
# common/sepolicy/vendor/file_contexts:1-3
/dev/ttyFIQ[0-9]*    u:object_r:serial_device:s0
/dev/mali[0-9]       u:object_r:gpu_device:s0
/dev/mali            u:object_r:gpu_device:s0
```
Maps device files to security contexts (labels). The ttyFIQ label is assigned to Rockchip debug serial ports. The Mali GPU devices are mapped to `gpu_device`. These labels are consumed by the kernel and SELinux to enforce read/write access.

### genfs_contexts
```makefile
genfscon sysfs /devices/virtual/thermal  u:object_r:sysfs_thermal:s0
```
`genfscon` maps virtual filesystems (sysfs, procfs, debugfs) to labels. This line labels the thermal management directory. Without this, services monitoring thermal state would be denied access.

---

## .te Files: Rule Syntax

```
allow source_type target_type : class { permissions };
```

Example: `allow init serial_device : chr_file { read write open ioctl };`
This rule allows the init process to read, write, open, and ioctl the serial_device.

---

## Gen2 Specifics: libgpiod and root

To enable libgpiod, one must add:
```makefile
allow shell gpiochip_device : chr_file { read write open ioctl };
allow init gpiochip_device : chr_file { read write open ioctl };
```
in `device/rockchip/common/sepolicy/vendor/device.te` and the corresponding `file_contexts`.

---

## EXAMPLES

### 1. Diagnosing AVC Denied:
```bash
dmesg | grep 'avc: denied'
# Example: 'avc: denied { read } for comm="my_service" path="/dev/my_device"'
# Resolution: Add 'allow my_service my_device : chr_file read;' to a .te file.
```

### 2. Adding a Rule:
File: `device/rockchip/common/sepolicy/vendor/my_domain.te`
```makefile
allow my_domain my_device : chr_file { read write ioctl };
```

### 3. Setting a Property:
File: `common/sepolicy/vendor/property_contexts`
```
vendor.my_service.enabled u:object_r:vendor_my_service_prop:s0
```

### 4. Mapping a Service:
File: `common/sepolicy/vendor/hwservice_contexts`
```
rockchip.hardware.myservice::IMyService u:object_r:hal_myservice_hwservice:s0
```

---

## REAL USAGE

1. **To add a rule**: Edit the relevant .te file (e.g., vendor/init.te), run `make sepolicy`, and flash the 'vendor' partition.
2. **Verify**: Run `getenforce` to ensure Enforcing mode, check `dmesg` for new denials.
3. If 'avc denied' persists, verify the label on the target file using `ls -Z /dev/...` and ensure it matches the context in file_contexts.

---

## GEN2 FACTS ESTABLISHED

- `BOARD_USES_ROOT_PERMISSION := true` requires specific allowances in init/shell domains.
- libgpiod access requires labelling `/dev/gpiochip` in file_contexts and adding allow rules.
- Gen2 uses split sepolicy (vendor/private/public).
- AVC denials are the primary source of truth for sepolicy debugging.

---

## OPEN QUESTIONS

1. **How exactly do the proprietary Rockchip services like rknn_server map to their sepolicy domains?** (Need to search for rknn_server.te in the full build tree).
2. **Is BOARD_USES_ROOT_PERMISSION applied consistently across all shell sessions, or only specific ones?** (Need to check system/core/init/sepolicy.cpp).
3. What specific rules in rk3588/sepolicy_vendor/ are needed for Gen2 NPU support?
4. How does the sepolicy handle the GPU device contexts for Mali-G610 (bifrost)?
