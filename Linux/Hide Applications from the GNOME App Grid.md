---
tags:
  - linux
  - ubuntu
  - gnome
  - desktop-entry
  - customisation
  - troubleshooting
---
# System Information

- **Device:** Xiaomi Book Pro 14
- **OS:** Ubuntu 26.04 LTS
- **Desktop Environment:** GNOME
- **Display Server:** Wayland

# Problem

Some installed applications appear in the GNOME app grid even though they are not intended to be launched directly.

For example, installing Steam through certain Ubuntu packages may also install **XTerm**, which then appears as a separate application icon.

Removing XTerm itself may be undesirable if another package depends on it. The goal is to **hide its launcher without uninstalling the program**.

# Solution

Add `NoDisplay=true` to a user-local copy of the application's `.desktop` launcher.

GNOME reads application launchers from locations including:

| Location | Purpose |
|---|---|
| `/usr/share/applications/` | System-wide application launchers |
| `~/.local/share/applications/` | User-specific launchers and overrides |

A user-specific launcher with the **same filename** takes precedence over its system-wide counterpart.

`NoDisplay=true` keeps the application available but tells application menus not to show its launcher.

## Step 1: Locate the desktop entry

For XTerm, check the installed launchers:

```bash
find /usr/share/applications ~/.local/share/applications \
  -maxdepth 1 -type f -iname '*xterm*.desktop' -print 2>/dev/null
```

Depending on the package, the filename may be `debian-xterm.desktop`, `xterm.desktop`, or something else.

**Always use the actual filename found on the system.**

## Step 2: Copy the launcher to the user directory

The following example assumes that the system launcher is `/usr/share/applications/debian-xterm.desktop`:

```bash
mkdir -p ~/.local/share/applications
cp /usr/share/applications/debian-xterm.desktop \
   ~/.local/share/applications/debian-xterm.desktop
```

If the filename differs, replace it in both paths.

Do not modify the original file in `/usr/share/applications/`. Package updates may overwrite system files.

If a user-local launcher with the same name already exists, inspect and back it up before changing it rather than overwriting it with `cp`.

## Step 3: Hide the launcher

Edit the copied file:

```bash
nano ~/.local/share/applications/debian-xterm.desktop
```

Under the `[Desktop Entry]` section, add:

```ini
NoDisplay=true
```

For example:

```ini
[Desktop Entry]
Name=XTerm
Type=Application
NoDisplay=true
```

**Do not replace the full file with this shortened example.** Preserve its existing `Exec`, `Icon`, and other keys.

If `NoDisplay` is already present, change its value instead of adding a duplicate key.

## Step 4: Refresh the application grid

Open the GNOME app grid and check whether the icon has disappeared.

If the icon remains, **log out and log back in** to refresh the GNOME session.

A full reboot is normally unnecessary.

# Verification

Confirm the user-local launcher contains the setting:

```bash
grep -n '^NoDisplay=' ~/.local/share/applications/debian-xterm.desktop
```

Expected output:

```text
NoDisplay=true
```

The application icon should no longer appear in the GNOME app grid, while XTerm remains installed and can still be launched by other programs.

**Note:** The above describes the expected result, not a verified change on this particular system.

# Recovery

If the user-local file was created only for this override, remove it:

```bash
rm ~/.local/share/applications/debian-xterm.desktop
```

This reveals the original system-wide launcher again. Log out and back in if necessary.

If the user-local file existed before this procedure, **do not delete it**. Instead, remove only the added `NoDisplay=true` setting or restore its backup.

# Notes

- `NoDisplay=true` hides an entry from application menus; it does **not** uninstall or disable the program.
- `Hidden=true` is different: it marks a desktop entry as deleted for that user. Use `NoDisplay=true` when the goal is simply to hide a menu icon.
- The override applies only to the current user. Other user accounts are unaffected.
- A Flatpak-installed application's launcher may be stored under `~/.local/share/flatpak/exports/share/applications/` or `/var/lib/flatpak/exports/share/applications/`. If working with one, identify its exact desktop-file ID and use the same-filename override in `~/.local/share/applications/`.
- If the application has multiple `.desktop` files, each visible launcher may need a separate override.
- Package updates may alter the original launcher; an existing user override may then become outdated.
