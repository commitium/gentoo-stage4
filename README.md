# Gentoo stage4 — Dell Latitude 5430 (runit)

Private release of a Gentoo stage4 tarball built on 2026-12-06 for a Dell Latitude 5430.
Warning: You very likely don't need this, and the instructions are tailored for me, NOT for general purpose.

## What's in it

- Init: runit (`init=/sbin/runit-init`). OpenRC is kept as a fallback (boot the same entry without `init=`).
- Kernel: `gentoo-kernel-bin` 6.18.65 with a dracut initramfs and Intel microcode.
- Profile: `default/linux/amd64/23.0` (stable, non-systemd), `COMMON_FLAGS="-march=x86-64-v3 -O2 -pipe"`.
- Timezone America/Toronto, locale `en_CA.UTF-8`, hostname `latitude-gentoo`.
- No desktop and no bootloader. The root password is locked.
- The Gentoo package tree is not included. Run `emerge-webrsync` after deploying.
- More notes are in `/etc/runit/README-stage4.txt` on the image.

## Download

Get the tarball and checksum from the [v2026.12.06 release](https://github.com/commitium/gentoo-stage4/releases/tag/v2026.12.06). Verify before unpacking:

```
sha256sum -c gentoo-stage4-latitude5430-20261206.tar.xz.sha256
```

Expected sha256: `434155edfd9c066a8eec9e7c6b685304a8fdbaf02d8ec85f3d5e8b25938cd498`

## Install

This is not an installer image. Unpack the tarball onto a new partition from Arch or Void as root. Format only the new partition, never the EFI partition. See the release notes for the full steps, including the GRUB `init=/sbin/runit-init` entry and the OpenRC fallback.
