---
title: Common Rootdir — Init Scripts and Filesystem Layout
sidebar_position: 8
description: Line-by-line study of common/rootdir/ — init.rc scripts, init.insmod.sh, ueventd, and filesystem layout for RadxaRock5BGen2 boot initialization.
---

# Common Rootdir — Init Scripts and Filesystem Layout

The `common/rootdir/` directory and top-level `.rc` files form the core of the Android boot initialization process on RadxaRock5BGen2. These 17 files (1,179 lines) define system services, kernel module loading (via `init.insmod.sh`), hardware node permissions (`ueventd`), and IO tuning. They transition the system from kernel boot to Android Zygote start.

---

## Why It Matters for Gen2

- **Boot Order**: Since Gen2 boots from NVMe (`PRODUCT_BOOT_DEVICE := fe150000.pcie`), ensuring that NVMe and PCIe modules are loaded early is critical. `init.insmod.sh` and its corresponding `.cfg` files orchestrate this by loading modules in the early-init phase.
- **Hardware Access**: The `ueventd.rockchip.rc` file sets permissions for critical hardware interfaces, including gpiochips and mali graphics devices, directly affecting the functionality of the user-space tools like `gpioset`.
- **Initialization Ordering**: The Android 12 init language enforces a specific boot sequence. Improperly configured services or triggers in `init.rk30board.rc` can delay the system initialization, leading to longer boot times or service failures.
- **Platform/Product Configuration**: The import statements in `init.rk30board.rc` allow the system to dynamically import device-specific configurations based on `ro.board.platform` and `ro.target.product` properties.

---

## rootdir.mk (17-27) — File Copy Rules

```makefile
ROCKCHIP_ROOT_DIR_PATH := device/rockchip/common/rootdir

PRODUCT_COPY_FILES +=     $(ROCKCHIP_ROOT_DIR_PATH)/init.rockchip.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.rockchip.rc     $(ROCKCHIP_ROOT_DIR_PATH)/init.mount_all_early.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.mount_all.rc     $(ROCKCHIP_ROOT_DIR_PATH)/init.tune_io.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/init.tune_io.rc     $(ROCKCHIP_ROOT_DIR_PATH)/init.insmod.sh:$(TARGET_COPY_OUT_VENDOR)/bin/init.insmod.sh     $(ROCKCHIP_ROOT_DIR_PATH)/init.rk30board.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.$(TARGET_BOARD_HARDWARE).rc     $(ROCKCHIP_ROOT_DIR_PATH)/init.rk30board.usb.rc:$(TARGET_COPY_OUT_VENDOR)/etc/init/hw/init.$(TARGET_BOARD_HARDWARE).usb.rc     $(ROCKCHIP_ROOT_DIR_PATH)/init.recovery.rk30board.rc:recovery/root/init.recovery.$(TARGET_BOARD_HARDWARE).rc
```

These lines copy common init files into the vendor partition. `TARGET_BOARD_HARDWARE` is used to dynamically construct the paths, ensuring that the appropriate init files are picked up for the specific board hardware.

---

## init.rk30board.rc (1-7) — Import Statements

```rc
import /vendor/etc/init/hw/init.rockchip.rc
import /vendor/etc/init/hw/init.connectivity.rc
import /vendor/etc/init/hw/init.box.samba.rc
import /vendor/etc/init/hw/init.${ro.board.platform}.rc
import /vendor/etc/init/hw/init.${ro.target.product}.rc
import /vendor/etc/init/hw/init.car.rc
import /vendor/etc/init/hw/init.optee.rc
```

These imports build the full init sequence. Note that `${ro.board.platform}` and `${ro.target.product}` are evaluated at runtime, allowing the same generic init file to adapt to different hardware and product configurations.

---

## init.insmod.sh (10-14) — Module Loading Logic

```sh
if [[ -e "/vendor/etc/init.insmod_charger.cfg" && "$(getprop ro.boot.mode)" == "charger" ]]; then
    cfg_file="/vendor/etc/init.insmod_charger.cfg"
else
    cfg_file="/vendor/etc/init.insmod.cfg"
fi
```

This script decides which module list to use based on the boot mode. For normal booting, it defaults to `init.insmod.cfg`. This is critical for loading essential kernel modules like `r8125` (Ethernet) or GPU drivers (`bifrost_kbase.ko`).

---

## ueventd.rockchip.rc (18-22) — GPIO Permissions

```rc
/sys/class/gpio/gpio* direction      0666       system     system
/sys/class/gpio/gpio* value      0666       system     system
/sys/class/gpio/gpio* active_low      0666       system     system
/sys/class/gpio/gpio* edge      0666       system     system
/sys/class/gpio/gpio* uevent      0666       system     system
```

These rules set world-writable permissions for GPIO sysfs entries, which is required for user-space applications (like the `gpiod` tools installed on Gen2) to interact with GPIO pins.

---

## EXAMPLES

1. **Check currently active init properties:**
   ```bash
   adb shell getprop | grep ro.board
   ```

2. **Modify kernel module loading behavior:**
   Edit `device/rockchip/common/rootdir/init.insmod.cfg` to add a module like `insmod /vendor/lib/modules/my_module.ko`.

3. **Change ueventd permissions:**
   Modify `device/rockchip/common/rootdir/ueventd.rockchip.rc`, change `/dev/gps 0660 gps gps` to `0666` for easier testing.

4. **Trace module load trigger:**
   The `init.rockchip.rc:8` triggers `start vendor.insmod_sh` during `early-init`. This runs the `/vendor/bin/init.insmod.sh` script, which processes `/vendor/etc/init.insmod.cfg`, demonstrating the chain from boot to module loading.

---

## REAL USAGE

1. **Add a kernel module:**
   - Add the line `insmod /vendor/lib/modules/new_mod.ko` to `device/rockchip/common/rootdir/init.insmod.cfg`.
   - Rebuild the image.
   - On the device, verify with `lsmod`.

2. **Change mount options for late-fs:**
   Modify `device/rockchip/common/rootdir/init.mount_all_early.rc` to adjust late-mount flags, impacting how quickly RW partitions become available.

---

## GEN2 FACTS ESTABLISHED

- RadxaRock5BGen2 uses rk3588 platform and tablet product type.
- The board boots from NVMe (`fe150000.pcie`).
- Essential modules are loaded by `init.insmod.sh` processing `init.insmod.cfg`.
- GPIO sysfs entries are set to `0666`, enabling user-space access for tools.
- The system relies on import statements in `init.rk30board.rc` to include product-specific configuration.

---

## OPEN QUESTIONS

1. **Why is `init.optee.rc` imported if `BOARD_ROCKCHIP_TRUST_MERGE_TO_UBOOT` is true** (indicating OPTEE is managed in U-Boot)? Need to examine if `init.optee.rc` is still active for Gen2.

2. **Which specific file controls the timing of NVMe initialization** if not purely through kernel modules in `init.insmod.cfg`? Potential file: `device/rockchip/rk3588/RadxaRock5BGen2/BoardConfig.mk` (already reviewed, but check further kernel bootargs).
