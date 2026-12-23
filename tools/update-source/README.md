# The [omarchy-m5] package repository

A signed pacman repository on the release [`repo-aarch64`](https://github.com/betizzel/omarchy-m5/releases/tag/repo-aarch64).
It serves our tested builds of the J714s boot and speaker packages: `linux-aurora`, `omarchy-aurora-firmware`,
`m1n1-aurora`, `hyprland-m5`, `aurora-sep` (since 2026-11-29),
the speaker stack `speakerguardd-v2`, `aurora-speaker-upgrade` and PipeWire with alarm-aurora's speaker patches
(since 2026-12-12), plus the optional `omarchy-brightness-auto` and `wluma`. With it on, `omarchy update` brings new J714s builds like any other
package, with no manual `pacman -U`.

## Turn it on (once, on the Mac)

```
curl -fsSLO https://raw.githubusercontent.com/betizzel/omarchy-m5/main/tools/update-source/enable
bash enable
omarchy update
```

`enable --disable` turns it off and pins the served packages again.

**GPU drivers (`mesa-aurora`, `vulkan-aurora`, `opencl-aurora`) come from `[omarchy]`.** From 2026-11-27 this repository
served a copy of omacom's Mesa. Every channel got that one copy, so when edge moved to libdisplay-info 0.4 the copy
still asked for `libdisplay-info.so.3`, Vulkan stopped loading and Hyprland did not start
([#46](https://github.com/betizzel/omarchy-m5/issues/46)). omacom's build drives the M5 Pro GPU and matches the
libraries of its own channel. If you are stuck on the old copy: `sudo pacman -S omarchy/mesa-aurora omarchy/vulkan-aurora`.

**Turned it on before 2026-11-27?** Run `bash enable` once more (the same three lines). The older script kept
`mesa-aurora` and `vulkan-aurora` pinned, so `omarchy update` stays on the j714s2 Mesa, which draws in software on
the M5 Pro. The new run unpins them.

**Turned it on before 2026-11-29?** Run `bash enable` once more. The older script kept `aurora-sep` pinned, so
`omarchy update` doesn't install aurora-sep 1.17-3. That version refuses to load the Touch ID driver
(`apple_sep`) until the owner opts in, because this kernel's driver ignores the old read-only options and always
opens the Secure Enclave's storage writable ([#39](https://github.com/betizzel/omarchy-m5/issues/39)). If Touch ID
is already set up, your opt-in file in `/etc/modprobe.d/` stays in charge and nothing changes.

**Turned it on before 2026-12-12?** Run `bash enable` once more. The older script kept `speakerguardd-v2` and
`aurora-speaker-upgrade` pinned. Kernel v272-29 needs the new speakerguardd-v2: with the old one, the speaker
self-check fails and the speakers stay at the kernel's safe floor (quiet, no harm). The new script serves both.

**Want omacom's omarchy-mac 0.2.13 (since 2026-12-12)?** Run `bash enable` once more. The older script kept
`omarchy-mac` pinned; the new one lifts that pin (faster disk writeback, the Touch ID re-arm helper). Nothing breaks
if you skip it.

**Want omacom's omarchy-mac-boot 20261213 (since 2026-12-19)?** Run `bash enable` once more. The older script kept
`omarchy-mac-boot` pinned; the new one lifts that pin (the unlock prompt takes as many tries as you need). Nothing
breaks if you skip it.

**Turned it on before 2026-12-10?** Run `bash enable` once more to get Omarchy 4.6. The images pin `omarchy` and
`omarchy-settings` at 4.5, and the older script kept that pin. 4.6 replaces the SDDM login screen with greetd; it
needs firmware j714s16-6 for the M5 display settings on that screen, and `omarchy update` installs both together.
Run on our J714s on 2026-12-10, and on image 11 in update-check.

What `enable` does, and why it's safe:

- It downloads the repository key and refuses it unless the fingerprint is
  `E86FAF980FDC450871B7EA99FCA533429F69AE22`. Then it adds the key to pacman's keyring and signs it locally.
- It writes `/etc/pacman.d/omarchy-m5.conf` (`SigLevel = Required`) and includes it **above `[omarchy]`**.
  pacman takes a package from the first repository that has it, so omacom's builds of these packages
  can't replace ours. That's why they leave `IgnorePkg`. It also lifts the pins on `omarchy` and `omarchy-settings`
  (Omarchy 4.6); every other pin stays.
- It installs itself as an Omarchy `pre-refresh-pacman` hook. `omarchy refresh pacman` rewrites
  `/etc/pacman.conf`, and the hook puts the repository line and the pins back.

Tested on our J714s (2026-11-24):
- `pacman -Sp` takes all four packages from `[omarchy-m5]`. omacom's are `linux-aurora 7.3.0.aurora1-1` and
  `m1n1-aurora 1.6.1.aurora23-4`.
- `pacman -Syu --print` leaves the four alone.
- A reinstall from the repository shows "Validated By: Signature".
- After `pacman.conf` was wiped of the repository line and every pin, the hook restored it byte for byte
  (blank lines aside).

## Publishing a package (maintainers)

The repository key's private half is on the build host (`ush:~/m5/private/repo-signing`), with a backup in
the Actions secret `REPO_SIGNING_KEY`. Never copy it anywhere else.

The usual way is the `publish-repo` workflow: it adds a draft release's packages, retires the files named in `retire`,
and signs with the Actions secret. Leave `candidate` empty to only retire. Do a dry run first. By hand:

1. Put the tested `.pkg.tar.zst` in `ush:~/m5/repo-aarch64/`. Remove the version it replaces; the
   repository keeps one version of each package.
2. Sign the packages and rebuild the database there, in `archlinux:base-devel` with the key mounted at
   `/g` ([`sign-repo.sh`](sign-repo.sh)).
3. Upload the changed packages, their `.sig` files, and `omarchy-m5.{db,files}{,.sig}` (the real
   files, not repo-add's symlinks) to the `repo-aarch64` release with `--clobber`. Delete the replaced
   package's assets.

Only publish a package that has booted on a J714s and passed this repo's update-check. Don't serve a copy of a package
that `[omarchy]` already ships: it can't follow the library versions of each channel. update-check fails when a
served package or the GPU driver misses a library after the upgrade.
