---
tags:
  - "#linux"
  - ubuntu
  - intel
  - graphics
  - troubleshooting
---
# System Information

- **Device:** Xiaomi Book Pro 14
- **CPU:** Intel Core Ultra X7 358H (Panther Lake)
- **GPU:** Intel Arc integrated graphics
- **Display:** 3120 × 2080 OLED, 120 Hz
- **OS:** Ubuntu 26.04 LTS
- **Display Server:** Wayland

# Problem

The laptop experiences display corruption (graphical glitches or flickering) when running Ubuntu.

The problem is likely related to Intel's **Panel Self Refresh (PSR)** feature and its compatibility with the Linux Xe graphics driver.

PSR is a power-saving feature that reduces unnecessary display updates when the screen content remains unchanged.

# Solution

Disable Panel Self Refresh by adding the following kernel parameter:

```
xe.enable_psr=0
```

## Step 1: Edit the GRUB configuration

```
sudo nano /etc/default/grub
```

Find `GRUB_CMDLINE_LINUX_DEFAULT` and modify it:

```
GRUB_CMDLINE_LINUX_DEFAULT="quiet splash xe.enable_psr=0"
```

Preserve any existing kernel parameters.

## Step 2: Update GRUB

```
sudo update-grub
```

## Step 3: Reboot

```
sudo reboot
```

# Verification

After rebooting, confirm that the kernel parameter is active:

```
cat /proc/cmdline
```

The output should contain:

```
xe.enable_psr=0
```

Check whether the display corruption has disappeared.

**Result:** Disabling PSR successfully resolved the display corruption on this laptop.

# Recovery

To revert the change, remove `xe.enable_psr=0` from `/etc/default/grub`.

Then run:

```
sudo update-grub
sudo reboot
```

# Notes

- Disabling PSR may slightly increase power consumption.
- The parameter `xe.enable_psr=0` applies to Intel's Xe graphics driver.
- Future kernel updates may improve compatibility and make this workaround unnecessary.
- If graphical issues return, check the active kernel version using `uname -r`.
