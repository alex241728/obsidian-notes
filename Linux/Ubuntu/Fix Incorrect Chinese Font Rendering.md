---
tags:
  - linux
  - ubuntu
  - fontconfig
  - fonts
  - cjk
  - troubleshooting
---
# System Information

- **Device:** Xiaomi Book Pro 14
- **OS:** Ubuntu 26.04 LTS
- **Desktop Environment:** GNOME
- **Display Server:** Wayland
- **System Locale:** `en_GB.UTF-8`
- **Input Method:** Fcitx5

# Problem

Some Simplified Chinese characters are rendered using Japanese glyphs instead of Simplified Chinese glyphs.

The issue has been observed in:

- Fcitx5 candidate window.
- Google Chrome (Flatpak).
- Microsoft Edge (Flatpak).
- Google Search and Google Gemini web interfaces.

The problem is related to **CJK font fallback**, rather than the input method itself.

Flatpak applications may continue to exhibit the issue even after the host system's Fontconfig configuration has been corrected.

# Diagnosis

## Step 1: Check the system locale

```bash
locale
```

Relevant output:

```text
LANG=en_GB.UTF-8
LANGUAGE=en_GB:en
```

The English locale does not need to be changed.

## Step 2: Check font matching

```bash
fc-match 'sans-serif:charset=5173'
fc-match 'sans-serif:lang=zh-cn:charset=5173'
```

`5173` is the hexadecimal Unicode code point of the Chinese character `关` (U+5173).

Actual output:

```text
NotoSansCJK-Regular.ttc: "Noto Sans CJK JP" "Regular"
NotoSansCJK-Regular.ttc: "Noto Sans CJK SC" "Regular"
```

| Font matching condition | Selected font |
|---|---|
| Default | Noto Sans CJK JP |
| Explicit Simplified Chinese language | Noto Sans CJK SC |

Both regional fonts are installed, but Japanese glyphs are preferred when no Chinese language is specified in this test.

# Solution

Configure Fontconfig to prefer Simplified Chinese glyphs for generic font requests without an explicit CJK language preference.

## Step 1: Install CJK fonts if necessary

```bash
sudo apt install fonts-noto-cjk
```

Skip this step if the fonts are already installed.

## Step 2: Create a user-specific Fontconfig configuration

```bash
mkdir -p ~/.config/fontconfig/conf.d
nano ~/.config/fontconfig/conf.d/99-cjk-sc.conf
```

If the file already exists, inspect and back it up before editing.

Add the following configuration:

```xml
<?xml version="1.0"?>
<!DOCTYPE fontconfig SYSTEM "urn:fontconfig:fonts.dtd">
<fontconfig>
    <match target="pattern">
        <test name="lang" compare="not_contains">
            <string>ja</string>
        </test>
        <test name="lang" compare="not_contains">
            <string>ko</string>
        </test>
        <test name="lang" compare="not_contains">
            <string>zh</string>
        </test>
        <edit name="lang" mode="append" binding="weak">
            <string>zh-cn</string>
        </edit>
    </match>
</fontconfig>
```

This adds Simplified Chinese as a secondary language preference without changing the system locale or explicitly requested Japanese, Korean or Chinese language preferences. It does not replace the default Latin font family.

## Step 3: Refresh font caches

```bash
fc-cache -f
```

Restart the affected applications. Log out and log back in if the GNOME session or input method candidate window still uses the previous font selection.

# Flatpak Applications

Flatpak applications have their own configuration directories and do not automatically inherit the host system's Fontconfig configuration.

Although the host system's fonts are accessible inside the sandbox, the custom font matching rules must be configured separately.

This issue has also been observed in:

- Google Chrome (Flatpak).
- Microsoft Edge (Flatpak).

| Application | Flatpak Application ID |
|---|---|
| Google Chrome | `com.google.Chrome` |
| Microsoft Edge | `com.microsoft.Edge` |

## Step 1: Check font matching inside the sandbox

For Google Chrome:

```bash
flatpak run --command=fc-match com.google.Chrome \
  'sans-serif:charset=5173'
```

For Microsoft Edge:

```bash
flatpak run --command=fc-match com.microsoft.Edge \
  'sans-serif:charset=5173'
```

If the output contains `Noto Sans CJK JP`, the application is still using Japanese glyphs by default.

## Step 2: Create application-specific configuration directories

```bash
mkdir -p ~/.var/app/com.google.Chrome/config/fontconfig/conf.d
mkdir -p ~/.var/app/com.microsoft.Edge/config/fontconfig/conf.d
```

## Step 3: Copy the host Fontconfig configuration

For Google Chrome:

```bash
cp -n ~/.config/fontconfig/conf.d/99-cjk-sc.conf \
  ~/.var/app/com.google.Chrome/config/fontconfig/conf.d/
```

For Microsoft Edge:

```bash
cp -n ~/.config/fontconfig/conf.d/99-cjk-sc.conf \
  ~/.var/app/com.microsoft.Edge/config/fontconfig/conf.d/
```

The `-n` option prevents existing configuration files from being overwritten.

If the destination file already exists, inspect it before making further changes.

There is no need to duplicate the XML configuration manually or modify Flatpak sandbox permissions.

## Step 4: Refresh font caches inside the sandboxes

```bash
flatpak run --command=fc-cache com.google.Chrome -f
flatpak run --command=fc-cache com.microsoft.Edge -f
```

## Step 5: Restart the browsers

Save any unfinished work before terminating the applications.

```bash
flatpak kill com.google.Chrome
flatpak kill com.microsoft.Edge
```

Reopen both browsers normally from the application launcher.

## Step 6: Verify font matching

```bash
flatpak run --command=fc-match com.google.Chrome \
  'sans-serif:charset=5173'

flatpak run --command=fc-match com.microsoft.Edge \
  'sans-serif:charset=5173'
```

Expected output for both applications:

```text
NotoSansCJK-Regular.ttc: "Noto Sans CJK SC" "Regular"
```

Check whether Simplified Chinese characters are rendered correctly in:

- Browser address bars.
- Search suggestions.
- Google Search.
- Google Gemini.
- Other websites containing Simplified Chinese characters.

## Configuration Directory Structure

The resulting configuration should be organised as follows:

```text
~/
├── .config/
│   └── fontconfig/
│       └── conf.d/
│           └── 99-cjk-sc.conf
└── .var/
    └── app/
        ├── com.google.Chrome/
        │   └── config/
        │       └── fontconfig/
        │           └── conf.d/
        │               └── 99-cjk-sc.conf
        └── com.microsoft.Edge/
            └── config/
                └── fontconfig/
                    └── conf.d/
                        └── 99-cjk-sc.conf
```

The same approach may be applied to other Flatpak applications that honour user-specific Fontconfig rules.

**Note:** Changes to the host Fontconfig configuration are not automatically propagated to the application-specific copies.

# Verification

Run:

```bash
fc-match 'sans-serif:charset=5173'
fc-match 'sans-serif:lang=zh-cn:charset=5173'
fc-match 'sans-serif:lang=ja:charset=5173'
fc-match sans-serif
```

The first two commands should select `Noto Sans CJK SC`. The third should retain Japanese font matching. The last command should continue to select the normal Latin font.

Check whether Chinese glyphs are rendered correctly in Fcitx5 and Gemini.

**Result:**

- **Fcitx5:** Correct Simplified Chinese glyph rendering
  has been restored.
- **Google Chrome (Flatpak):** Incorrect Japanese font
  matching has been confirmed inside the sandbox.
- **Microsoft Edge (Flatpak):** The same rendering issue
  has been observed.

The Flatpak-specific workaround requires verification in both browsers.

# Recovery

If the configuration file was created solely for this workaround, remove it:

```bash
rm ~/.config/fontconfig/conf.d/99-cjk-sc.conf
fc-cache -f
```

Restart the affected applications or log out and log back in.

If the configuration file existed before this procedure, restore its backup instead.

## Flatpak Applications

If the application-specific configuration files were created solely for this workaround, remove them:

```bash
rm ~/.var/app/com.google.Chrome/config/fontconfig/conf.d/99-cjk-sc.conf

rm ~/.var/app/com.microsoft.Edge/config/fontconfig/conf.d/99-cjk-sc.conf
```

Refresh the application-specific font caches:

```bash
flatpak run --command=fc-cache com.google.Chrome -f
flatpak run --command=fc-cache com.microsoft.Edge -f
```

Restart the affected applications.

If either configuration file existed before this procedure, restore its backup instead.

Removing the Flatpak-specific configurations does not affect the host system's Fontconfig configuration.

# Notes

- The workaround applies only to the current user and does not require changing the system locale.
- Fcitx5 does not need to be replaced with another input method.
- Different Linux distributions may ship different default Fontconfig rules and font packages. This issue was observed on Ubuntu but not on the previously tested Linux Mint and Fedora installations. The exact distribution-level differences have not been verified.
- Applications with independent font selection or sandbox-specific configuration may require additional adjustments.
- Keep the configuration in a dotfiles repository for reuse after reinstalling Ubuntu.
- Flatpak exposes host fonts to applications but does not automatically expose host Fontconfig configuration files.
- Each affected Flatpak application may require its own Fontconfig configuration.
- Native DEB applications generally inherit the host system's Fontconfig configuration directly.
- No additional Flatpak filesystem permissions are required for this workaround.
- Keep both the host and Flatpak-specific configurations in a dotfiles repository for reuse after reinstalling Ubuntu.
