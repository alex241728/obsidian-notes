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
- Google Gemini web interface.

The problem is related to **CJK font fallback**, rather than the input method itself.

CJK stands for Chinese, Japanese and Korean. Some characters share the same Unicode code point but have different regional glyphs.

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

**Result:** The original font matching problem has been confirmed. The proposed configuration and application-level rendering still require verification on the target system.

# Recovery

If the configuration file was created solely for this workaround, remove it:

```bash
rm ~/.config/fontconfig/conf.d/99-cjk-sc.conf
fc-cache -f
```

Restart the affected applications or log out and log back in.

If the configuration file existed before this procedure, restore its backup instead.

# Notes

- The workaround applies only to the current user and does not require changing the system locale.
- Fcitx5 does not need to be replaced with another input method.
- Different Linux distributions may ship different default Fontconfig rules and font packages. This issue was observed on Ubuntu but not on the previously tested Linux Mint and Fedora installations. The exact distribution-level differences have not been verified.
- Applications with independent font selection or sandbox-specific configuration may require additional adjustments.
- Keep the configuration in a dotfiles repository for reuse after reinstalling Ubuntu.
