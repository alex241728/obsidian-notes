---
tags:
  - linux
  - ubuntu
  - grub
  - dual-boot
  - uefi
  - windows
  - troubleshooting
---
# System Information

- **Device:** Xiaomi Book Pro 14
- **OS:** Ubuntu 26.04 LTS + Windows 11
- **Boot Mode:** UEFI
- **Bootloader:** GRUB 2
- **Theme:** WhiteSur

## Disk Layout

|Disk|Partition|Purpose|
|---|---|---|
|Samsung SSD (`nvme0n1`)|`nvme0n1p1`|Ubuntu EFI System Partition|
|Samsung SSD (`nvme0n1`)|`nvme0n1p2`|Ubuntu root filesystem|
|YMTC SSD (`nvme1n1`)|`nvme1n1p1`|Windows EFI System Partition|
|YMTC SSD (`nvme1n1`)|NTFS partition|Windows 11|

Disk device names may change. Always verify them before modifying partitions.

# Objective

Configure GRUB to display only two entries:

```
Ubuntu
Windows
```

Requirements:

- Use the WhiteSur theme.
- Wait indefinitely for manual selection.
- Hide Advanced options for Ubuntu.
- Hide memory tests and UEFI Firmware Settings.
- Remove duplicate Windows boot entries.
- Automatically use the latest Ubuntu kernel after updates.

# 1. Install the WhiteSur GRUB Theme

Run the installation script from the theme repository:

```
sudo ./install.sh -t whitesur -i whitesur -s 4k
```

Options:

- `-t whitesur`: WhiteSur theme
- `-i whitesur`: WhiteSur icons
- `-s 4k`: High-resolution theme assets

The laptop uses a 3120 × 2080 display with a 3:2 aspect ratio.

# 2. Configure GRUB

Edit:

```
sudo nano /etc/default/grub
```

Important settings:

```
GRUB_DEFAULT=0
GRUB_TIMEOUT_STYLE=menu
GRUB_TIMEOUT=-1

GRUB_CMDLINE_LINUX_DEFAULT="quiet splash xe.enable_psr=0"

GRUB_GFXMODE=3840x2160,auto
GRUB_THEME="/usr/share/grub/themes/whitesur/theme.txt"

GRUB_DISABLE_OS_PROBER=true
GRUB_DISABLE_RECOVERY=true
```

Explanation:

| Setting                       | Purpose                                    |
| ----------------------------- | ------------------------------------------ |
| `GRUB_DEFAULT=0`              | Select the first entry by default          |
| `GRUB_TIMEOUT_STYLE=menu`     | Always display the menu                    |
| `GRUB_TIMEOUT=-1`             | Wait indefinitely                          |
| `GRUB_DISABLE_OS_PROBER=true` | Disable automatic Windows entry generation |
| `GRUB_DISABLE_RECOVERY=true`  | Hide recovery entries                      |
| `GRUB_GFXMODE`                | Set the preferred GRUB display resolution  |

The PSR parameter must be preserved to prevent display corruption.

> [!note]- Removing an Obsolete Windows EFI Entry (Xiaomi Book Pro 14)
> 
> **Background**
> 
> The Samsung SSD was transferred from another computer. It previously contained Ubuntu and Windows boot files.
> 
> Reinstalling Ubuntu replaced the old operating system but preserved some files in the EFI System Partition (ESP), causing GRUB to detect two Windows Boot Managers.
> 
> **1. Inspect UEFI Entries**
> 
> ```
> sudo efibootmgr -v
> ```
> 
> Original boot entries:
> 
> ```
> Boot0000 - Old Windows Boot Manager (Samsung SSD)
> Boot0001 - Ubuntu (Samsung SSD)
> Boot0002 - Windows Boot Manager (YMTC SSD)
> ```
> 
> The Windows entry on the YMTC SSD was tested and successfully booted Windows 11.
> 
> **2. Remove the Obsolete Firmware Entry**
> 
> ```
> sudo efibootmgr -b 0000 -B
> ```
> 
> **Warning:** Boot numbers are machine-specific. Always inspect `efibootmgr -v` before deleting an entry.
> 
> **3. Back Up Obsolete EFI Files**
> 
> ```
> sudo mkdir -p /root/efi-backup
> sudo cp -a /boot/efi/EFI/Microsoft /root/efi-backup/
> ```
> 
> After verifying the backup, remove the obsolete Microsoft directory from the Samsung EFI partition:
> 
> ```
> sudo rm -r /boot/efi/EFI/Microsoft
> ```
> 
> **Important:** Do not delete the entire EFI partition. Preserve:
> 
> ```
> EFI/ubuntu/
> EFI/BOOT/
> ```
> 
> **Result:** The remaining Windows Boot Manager on the YMTC SSD successfully booted Windows 11.

# 3. Create a Custom Windows Entry

Edit:

```
sudo nano /etc/grub.d/40_custom
```

Keep the existing script header and append:

```
menuentry "Windows" --class windows --class os {
    insmod part_gpt
    insmod fat
    search --no-floppy --fs-uuid --set=root 1416-D2C0
    chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}
```

Here, `1416-D2C0` is the filesystem UUID of the Windows EFI partition.

This is more reliable than using `/dev/nvme1n1p1`, because device names may change.

If the EFI partition is recreated, its UUID may also change. Update the custom entry accordingly.

# 4. Hide Unnecessary Menu Entries

Disable the memory-test generator:

```
sudo chmod -x /etc/grub.d/20_memtest86+
```

Disable the UEFI Firmware Settings generator:

```
sudo chmod -x /etc/grub.d/30_uefi-firmware
```

These commands disable the corresponding GRUB menu generators without deleting the underlying tools or firmware functionality.

# 5. Hide Advanced Options for Ubuntu

## Problem

The script `/etc/grub.d/10_linux` automatically generates:

```
Ubuntu
Advanced options for Ubuntu
```

The submenu contains entries for installed Linux kernels.

Setting `GRUB_DISABLE_SUBMENU=true` is not suitable because it can expand the kernel entries into the main menu.

## Back up the original script

```
sudo cp -a /etc/grub.d/10_linux /etc/grub.d/10_linux.backup
sudo chmod -x /etc/grub.d/10_linux.backup
```

## Modify the script

```
sudo nano /etc/grub.d/10_linux
```

Find:

```
if [ "x$is_top_level" = xtrue ] && [ "x${GRUB_DISABLE_SUBMENU}" != xtrue ]; then
    linux_entry "${OS}" "${version}" simple \
    "${GRUB_CMDLINE_LINUX} ${GRUB_CMDLINE_LINUX_DEFAULT}"
```

Insert `break` immediately after the `linux_entry` command:

```
if [ "x$is_top_level" = xtrue ] && [ "x${GRUB_DISABLE_SUBMENU}" != xtrue ]; then
    linux_entry "${OS}" "${version}" simple \
    "${GRUB_CMDLINE_LINUX} ${GRUB_CMDLINE_LINUX_DEFAULT}"

    break
```

## Explanation

The script sorts installed Linux kernels by version, with the newest kernel first.

It generates the main Ubuntu entry before generating the Advanced options submenu.

The `break` statement terminates the loop immediately after the first entry is generated.

Therefore:

- Only the main Ubuntu entry is generated.
- The newest kernel is selected automatically when GRUB is regenerated.
- Older kernels remain installed.
- Advanced options are not generated.

**Important:** This is a custom modification to a distribution-managed script. GRUB package upgrades may overwrite it.

It also removes access to older kernels and recovery entries through the normal GRUB menu.

# 6. Validate and Update GRUB

Check shell syntax:

```
sudo sh -n /etc/grub.d/10_linux
```

Regenerate the configuration:

```
sudo update-grub
```

Verify the generated menu:

```
sudo grep -E '^(menuentry|submenu) ' /boot/grub/grub.cfg
```

Expected output:

```
menuentry 'Ubuntu' ...
menuentry "Windows" ...
```

**Verified result:** Exactly two menu entries were generated, with no submenus.

The modified configuration still needs a successful Ubuntu boot after regeneration to confirm end-to-end functionality.

# 7. Backup and Recovery

Backup directory:

```
/root/grub-backup/
```

Suggested contents:

```
10_linux.backup
grub.bak
grub.cfg.bak
README.txt
```

These files must be moved into this directory explicitly; the directory is not created automatically by GRUB.

## Restore the original Ubuntu menu generator

```
sudo cp -a /root/grub-backup/10_linux.backup /etc/grub.d/10_linux
sudo update-grub
```

Only use this path if the backup was moved there.

## Important considerations

- Do not delete the Samsung EFI System Partition.
- Do not remove `/boot/efi/EFI/ubuntu`.
- Keep `xe.enable_psr=0` unless the graphics issue is resolved by a driver update.
- After upgrading GRUB, check whether the `10_linux` modification is still present.
- If the custom Windows entry fails, verify the Windows EFI partition's UUID.
- Keep a bootable Ubuntu USB drive available for recovery.

# 8. Useful Diagnostic Commands

Inspect firmware boot entries:

```
sudo efibootmgr -v
```

Inspect disk partitions:

```
lsblk -f
```

Inspect EFI directories:

```
sudo ls /boot/efi/EFI/
```

View the active kernel:

```
uname -r
```

List installed kernel images:

```
ls /boot/vmlinuz-*
```

View generated GRUB menu entries:

```
sudo grep -E '^(menuentry|submenu) ' /boot/grub/grub.cfg
```

