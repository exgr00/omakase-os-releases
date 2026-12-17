# Omakase-OS

[Watch the tour and open the VMware guide](https://www.corevoltlab.com/downloads) · [Official releases](https://github.com/exgr00/omakase-os-releases/releases)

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

[Open an issue](https://github.com/exgr00/omakase-os-releases/issues) for hardware reports, bugs and design ideas. Include the build, machine model, expected behavior and steps to reproduce. Remove secrets and personal details. Reports do not grant release permissions. The maintainer reviews compatibility, performance and consistency with the Omakase desktop before accepting changes.
