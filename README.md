[![Speirix OS — Power without waste.](media/banner.svg)](https://www.corevoltlab.com/downloads)

# Speirix OS

![Arch Linux](https://img.shields.io/badge/Arch_Linux-x86__64-16789e) ![Hyprland](https://img.shields.io/badge/Hyprland-QuickShell-145960) [![VMware test build](https://img.shields.io/badge/VMware-2.3.1_test-56378a)](https://github.com/exgr00/omakase-os-releases/releases/tag/v2.3.1-385c269dba23)

**Power without waste.**

Formerly Omakase OS. The current immutable 2.3.1 VMware test build, filenames and recordings retain the original branding. A new branded ISO will be published after validation.

Built on Arch Linux. Powered by Hyprland. Crafted in Italy.

Open Walker with **Super + Space**, launch a terminal beside your browser and check the shortcuts with **Super + K**. Watch the desktop in motion before trying the public ISO on an empty VMware disk.

[**Download and install**](https://www.corevoltlab.com/downloads#download-title) · [Watch the 60-second tour](https://www.corevoltlab.com/downloads#tour) · [Release files](https://github.com/exgr00/omakase-os-releases/releases)

[![Tiling, app search and theme controls in the VMware demo](media/desktop.gif)](https://www.corevoltlab.com/downloads#tour)

| The desktop | Side by side |
| --- | --- |
| ![Waves wallpaper](media/waves.webp) | ![Tiled windows](media/tiling.webp) |
| **Walker** | **Themes** |
| ![Launcher](media/walker.webp) | ![Theme gallery](media/themes.webp) |

The tour shows a customized VM. Themes and controls may differ in the public test build.

This repository distributes the public VMware edition of the CoreVoltLab Arch Linux desktop. Only the maintainer, **@exgr00**, approves official builds. Published release assets and tags are locked. Corrections ship under new versions.

## Verify the download

For the 2.3.1 VMware test build, save parts 000, 001 and 002 and both checksum manifests together. Ignore the automatically generated source archives. Use the Windows assembly script on CoreVoltLab or, on Linux, run these commands in a new directory containing only those five files.

```sh
iso=omakase-os-public-2.3.1-385c269dba23-x86_64.iso
sha256sum -c PARTS-SHA256SUMS &&
cat "$iso.part-000" "$iso.part-001" "$iso.part-002" > "$iso" &&
sha256sum -c SHA256SUMS
```

Compare the final SHA-256 with the value on CoreVoltLab before booting. Use a new, empty virtual disk.

## Contribute

[Open an issue](https://github.com/exgr00/omakase-os-releases/issues) for hardware reports, bugs and design ideas. Include the build, machine model, expected behavior and steps to reproduce. Remove secrets and personal details. Reports do not grant release permissions. The maintainer reviews compatibility, performance and consistency with the Speirix desktop before accepting changes.


## 2027 priorities

These are proposed areas for testing. Dates and hardware support depend on results.

- Compare first boot, full screen and display scaling across VMware setups.
- Test the desktop on the Dell Precision 7540 before recommending a physical installation.
- Check keyboard navigation, contrast and narrow windows across light and dark themes.
