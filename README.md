# Meow Linux

Small distro on top of **Void Linux**: runit instead of systemd, systemd-boot, no
desktop out of the box, and its own package manager
[meow](https://github.com/meowllluz/meowpm) written in Go.

Packages come from the official Void repos (the same `.xbps` binaries); meow is what
installs them. Personal project, not a product.

Russian: [README-ru.md](README-ru.md)

Website: [meowllluz.github.io](https://meowllluz.github.io/)

## What's inside

| Part | Choice |
|---|---|
| Base | Void Linux (glibc, x86_64) |
| init | runit, `/etc/sv` → `/var/service` |
| Bootloader | systemd-boot (UEFI), `/boot/loader/entries/meow.conf` |
| Package manager | meow, replaces xbps, DB in `/var/db/meow` |
| Privileges | doas (`permit persist :wheel`), `/usr/bin/sudo` is a symlink to doas |
| Desktop | none |
| Repos | `repo-default.voidlinux.org/current` (+ nonfree) |
| Branding | `os-release`, `issue`, fastfetch logo, `pm.conf` from the overlays |

`/etc/meow/pm.conf` keeps `IGNORE_PACKAGES=base-files`, so a `base-files` upgrade
never eats the branding.

## Requirements

- x86_64, UEFI. BIOS/Legacy won't boot;
- the ISO is ~2.4 GiB and gets unpacked onto the disk in full — plan the root
  partition with room for packages;
- to build the ISO: `xorriso`, `mtools`, `dosfstools`, `squashfs-tools`, `dracut`,
  `zstd`.

## Download

ISO lives in the releases: **[latest release](https://github.com/meowllluz/meow-linux/releases/latest)**

GitHub refuses files over 2 GiB, so the ISO is split — join and verify:

```sh
cat meow-live.iso.part-* > meow-live.iso
sha256sum -c SHA256SUMS
```

Writing to a stick (the stick gets overwritten completely):

```sh
sudo dd if=meow-live.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

## Install

1. Boot the stick in UEFI mode. Kernel cmdline is `root=live:LABEL=MEOW_LIVE`; root is
   squashfs + overlayfs in tmpfs.
2. Log in: `root`, password `meow`.
3. Network comes up on its own (dhcpcd); Wi-Fi via `iwctl` or the `wifi-connect`
   script (iwd and dbus are already running).
4. Run `meow-install`:
   - `cfdisk` for manual partitioning (EFI + root are enough);
   - optional LUKS on root (`/dev/mapper/cryptroot`);
   - `mkfs`, mount, unpack `rootfs.tar.zst`;
   - in the chroot: `meow install linux dracut systemd-boot`, hostname, root
     password, a wheel user, doas-or-sudo, fstab by UUID, `dracut` (`--add crypt`
     with LUKS), `bootctl install` + boot entry.
5. Reboot, then `doas meow sync` and `doas meow upgrade`.

## After install

```sh
doas meow sync              # refresh the repo index
meow search neovim          # search
doas meow install neovim    # install with deps
doas meow upgrade -n        # what would be upgraded
doas meow autorun           # run queued hooks (ldconfig, dracut, caches)
doas meow enable dbus       # enable a runit service
```

`meow` details live in its repo: commands, journal and `repair`, `.meow-new` and
`etc-update`, `IGNORE_PACKAGES`, `autorun`.

## Build from source

Two steps: install rootfs first, live ISO on top.

```sh
git clone https://github.com/meowllluz/meowpm.git
cd meowpm

# 1. rootfs: fresh Void rootfs -> bootstrap -> meow instead of xbps -> branding overlays
sudo ./scripts/build-rootfs.sh     # -> .build-rootfs/, rootfs.tar.zst

# 2. live ISO: rootfs + live parts (dracut initramfs, installer) -> squashfs -> ISO
sudo ./live/build-iso.sh           # -> meow-live.iso
```

Scripts take `rootfs.tar.zst` from their own dir and `OVERLAYS` from a sibling dir;
override with `ROOT`, `X2M_DIR`, `OVERLAYS_DIR`.

Live mechanics: squashfs at `/LiveOS/squashfs.img`, overlayfs, initramfs from
`dracut -N --add dmsquash-live` (same as void-mklive), EFI image via `xorriso`,
volume label `MEOW_LIVE`.

## Migrating an existing Void

No need to reinstall: [xbps2meow](https://github.com/meowllluz/xbps2meow) converts
`/var/db/xbps` into meow's format, then xbps goes away and meow keeps upgrading the
same packages from the same repos.

## Status

- [x] live ISO builds and boots (real hardware, UEFI)
- [x] network and DNS in the live system (dhcpcd, iwd, dbus, seatd)
- [x] `meow-install` runs: partitioning, LUKS, unpacking work
- [ ] install to disk verified end to end in a VM
- [ ] own dotfiles — separate repo, later

Young project: it builds and works, but hasn't seen much hardware.

## Repos

| Repo | What |
|---|---|
| [meowpm](https://github.com/meowllluz/meowpm) | the meow package manager, rootfs and ISO build scripts |
| [xbps2meow](https://github.com/meowllluz/xbps2meow) | xbps → meow DB migration |
| [meow-lazer](https://github.com/meowllluz/meow-lazer) | the desktop shell (meow!Lazer, Quickshell) |
| this one | description and ISO releases |

## About

One person's project. Most code is written by an AI agent from a text description of
the intended behaviour. Published as is; issues welcome.

*by AI agent

GNU GPL v2 — [LICENSE](LICENSE).
