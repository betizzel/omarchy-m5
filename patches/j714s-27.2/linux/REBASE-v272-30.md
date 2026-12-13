# linux-aurora r30 rebase: v272-29's 11 patches onto main b45f167308d6

- Old base: aurora-silicon/linux adfbed8fafe0 (v272-29) + 11 patches (this directory at v272-29;
  ush ~/m5/work/k29-git HEAD 8b458d18d93a)
- New base: main b45f167308d6582875596800e64bf1d078448870 (3123 commits later). It is the commit
  aurora-silicon/alarm-aurora's packages/linux-aurora PKGBUILD pins as pkgrel 59.
- Tree: ush ~/m5/work/k30-git (worktree of ~/m5/work/linux), HEAD 02770e9a419e (tag r30a)
- Series: 0001..0009, written with `git format-patch b45f1673`. rerere was off for this pass.

## Per-patch decisions

| Old | Decision | New | Evidence |
| --- | --- | --- | --- |
| 0001 adaptive sync param name | (c) ported clean | 0001 | Upstream still sends a bare `15` at both fw27 sites |
| 0002 fw 27.3 full IOMFB table | (c) ported, context only | 0002 | Upstream added a 27.2 H17P (T8140) table, dcp_methods_27_2_h17p (73989fdcfc93), just before the 27.3 table. Ours follows it. No upstream change to the 27.3 table or swap. iomfb_v27_opaque_x_verified() is still 27.2 only |
| 0003 J714s HDMI DT | (c) ported, context only, see Unsure | 0003 | Upstream described the J714s HDMI port its own way (#4944, e57ff16b7d26: dcpext0 hybrid through t6050-atc3-hdmi.dtsi, PHY and crossbar left for the loader). It then reverted that (#5543, d12c53be6a1b, DjDeveloperr): the J714s loader does not hand the HDMI output off, so dcpext0 waited on a disabled PHY and every deep sleep was refused ("display 1: no provider"). The upstream J714s file is back to Type-C only, so ours is still needed. The include still goes after the &aop_audio block. That block is now upstream's lpai/hpai-indicator delete; the AOP moved into t6050-aop.dtsi (31bb133d4be8) |
| 0004 HDMI: complete flips locally while connecting | (c) ported, context only | 0004 | iomfb_template.c conflict only: upstream added `WRITE_ONCE(dcp->pipe_off_since_start, false)` at the same spot in iomfb_poweron(). Both kept. Upstream's fixed HDMI work since adfbed8f (#4970 refused HPD low and deep-sleep release, #5753 first hotplug, #5386 DSC modes) holds or reconnects the link. It still does not complete swallowed presents |
| 0005 HDMI: set the output up again after sleep | (c) ported clean, see Unsure | 0005 | dcp_platform_resume() is still `external_native` only upstream. New upstream #5667 (512c290115c9, vlad) restores the crossbar routes lost to an s2idle power-off from the crossbar driver. That covers the reason this patch gives. #4904 (Noremacam) stops and restarts fixed DP PHYs and crossbar routes across a deep sleep. Kept until the J714s shows HDMI after an s2idle without it |
| 0006 centauri WPA/WPA2 mixed (TKIP group) | (c) ported clean | 0006 | Still no TKIP upstream. #5814 (host roaming) and the power-save holds don't touch the connect cipher checks |
| 0007 J716s front camera | (c) ported, context only, see Unsure | 0007 | The &isp0 override goes after upstream's new macbook-pro-16-lcd-camera-cutout.dtsi include. It now also comes after upstream's J716s `/delete-property/ apple,camera-indicator` (#5169, c2307074efc7) |
| 0008 J714c GPU + panel hand-off | (b) superseded | - | Upstream's J714c now has its own G17C GPU (#5632, 74388eee52d0 and 9e8f4992c887, Andrea Ciceri and Ryan Murray: t6050-gpu-g17c.dtsi under T6050_GPU_BUS) and the internal display hand-off with the dcp and disp0 aliases and the display-subsystem (#5633, 503d5e8a519e). Both were tested on a J714c (Vulkan, glmark2). Keeping both sides would have described the GPU twice |
| 0009 J714c jack, mics, AOP; speakers held off | (c) ported, adapted | 0008 | Upstream now has the J714c AOP and microphone array (31bb133d4be8, shared t6050-aop.dtsi), and AP pin 138 is free for Touch ID. What is left is the jack: the CS42L84 on i2c2, AP pins 134 and 139, and the jack-only macaudio card. aop_audio's dmas are set again without "spkr" and "sense", because t6050-aop.dtsi now adds them. "[r30 port: ...]" line added |
| 0010 J714c described as the J714s | dropped, partly superseded, see Unsure | - | A regeneration would have replaced two things: upstream's hardware-tested J714c GPU, panel and HDMI (#5634, 2b3e6532d80b: dcpext0 with no Type-C routes, so aura hands off the fixed output) by our J714s dcpext3 description, and upstream's G17C layout by the J714s's. Upstream's own J714c now has Touch ID, the AOP, ATC0/1/2 with routers and PCIe tunnels, the PMP, High Power, the camera, the media engines and HDMI. It does not carry the SD reader, DisplayPort audio, or any Type-C/Thunderbolt display route: see Unsure. The peripherals.dtsi `T6050_J714C` hunk goes with it |
| 0011 J714s LSTX pin back | (c) ported, context only | 0009 | Appended after upstream's new J714s tail (AON PTD records #4866/#4930, camera cutout). Not upstream: the J714s's AOP reservation without our HDMI is still `<0 79>, <80 1>, <82 3>`, and 0003 re-reserves 79 |

Totals: 11 -> 9. Dropped: 0008 (superseded) and 0010 (partly superseded; see Unsure for what J714c users lose). 0009 is reduced to the jack.

Ported commits keep the original author, date and message. The one adapted commit (new 0008) has a
"[r30 port: ...]" line saying what changed.

## Checks

- Combined patch: the 9 files concatenated into linux-j714s-27.2.patch apply to the b45f1673
  GitHub tarball (sha256 67ca1d11...8c857d) with `patch -Np1 -F0`, with no fuzz or offset. All 14
  touched files match the git tree.
- DTBs: all 11 apple/t6050-*.dtb build at HEAD (defconfig, LLVM=1, host dtc) with no dtc warnings.
  They were also built at r29 HEAD, plain adfbed8f and plain b45f1673 (ush /tmp/o-r29, o-up29,
  o-up30, o-r30). Properties were flattened and phandle references resolved to paths (ush
  ~/m5/work/k30-tools/flat.py).
  - J714s: the series' effect (base vs base+series) is the same on adfbed8f and b45f1673, 144
    diff lines each. The only differences are phandle renumbering.
  - J716s: the series' effect is the same on both bases (only the &isp0 override, 17 lines).
  - J714c: on b45f1673 the series now adds only the jack: i2c2 and codec@4b, the /sound card with
    dai-link@0, aop_audio dmas without spkr/sense, and AP pins 134/139 freed.
- Audio path, J714s DTB v272-29 vs v272-30 (sound, aop, admac, i2c, speaker amps, dpaudio):
  - /sound and its 24 flattened lines are identical.
  - aop_audio dmas are identical (cout, cin, spkr, sense, hpai), and so are the six SN012776 amps
    and the CS42L84.
  - New: aop_audio `iommus = <&aop_dart 9>` and `apple,dma-range`, the low-power microphone ring
    (#5137, Ryan Murray). The rest is phandle renumbering of apple,admac-control.
  - macaudio_j714_cfg is unchanged.
- Config: olddefconfig of the recipe's config on b45f1673 adds only new upstream symbols at their
  defaults:
  - on: APPLE_AURA_HIBERNATE, ARCH_HIBERNATION_CLEAN_IMAGE, DRM_APPLE_HDCP,
    DRM_NOUVEAU_GALAX_LED_CORE=m
  - off: APPLE_AOP_VOICETRIGGER
  - APPLE_SIO_AES is now CRYPTO_DEV_APPLE_SIO_AES. It is still off, although the J714s DT now
    enables the SIO AES node (#4440).
  - SENSORS_APPLE_AON_PTD stays off, although the J714s DT now enables the AON PTD records
    (#4866, #4930).

  validate-config.py passes, and config and j714s-required.config are unchanged.
- Build: on ush in ~/m5/work/k30, the same way as v272-29 (k29b): build.sh in docker
  archlinux:base-devel, cross makepkg as user b, CARCH=aarch64, --ignorearch, Rust 1.98.1. It used
  clang 23.1.7 (v272-29: 23.1.5).
  - As in k29b, package_linux-aurora-headers() fails: the host strip does not read the arm64
    vmlinux. Only the kernel package is produced.
  - Our touched files (drm/apple dcp, iomfb and dcp-fabric; centauri_wifi.c) build without
    warnings. The build's warnings are upstream's (nvme/host/apple.c thread-safety analysis, and
    Rust dead-code warnings).
- Package: linux-aurora-7.3.0.aurora17.v272-30-aarch64.pkg.tar.zst, sha256
  23a5aadd557285297d7a68385f50ce8a070c9c8af18d7ef7a285bceb3d3012fc.
  - kernelrelease 7.3.0-17.v272-30-ARCH.
  - 1757 modules: v272-29's 1756 plus nouveau_galax_led.
  - 11 t6050 DTBs. The packaged t6050-j714s.dtb is byte-identical to the one checked above.
- KUnit: not run. Not booted.

## Unsure

- **0003 next to upstream's reverted J714s HDMI.** Upstream's #4944 described the J714s HDMI on
  dcpext0 and was reverted because dcpext0 then waited on a disabled PHY and refused every deep
  sleep. Ours is on dcpext3 with atc3_phy and atc3_dpxbar enabled in the DT, so
  dcp_fixed_phy_disabled() (2c637a3a7dc5, kept upstream) does not apply. The upstream revert says
  a stock J714s kernel without that commit sleeps. Ours is the v272-29 description, which already
  slept. Since #4904, the T6050 dp-phy driver also stops and restarts this fixed PHY across a deep
  sleep (729fe5eb996d), and the crossbar releases its common domain (88a7cc9a41c8). Both now act
  on our atc3 PHY and crossbar, which they did not in v272-29.
- **0005 next to #5667.** Upstream's crossbar now rewrites a route lost in an s2idle at
  resume_early. Our reinit then deselects and selects the same output again in
  dcp_platform_resume(). It should be idempotent; not run.
- **0004**: as before. Upstream's fixed-HDMI handling grew: #4970's deep-sleep release and
  reconnect apply to every firmware 27 dcpext with a fixed PHY and HDMI HPD, so to our dcpext3
  too. Untested together with the local flip completion.
- **0008/0010 dropped (J714c): a regression for J714c users, for the maintainer to decide.**
  Compared with v272-29's J714c (flattened DTBs), the new J714c loses:
  - the SD card reader (pcie@1cb0000000)
  - DisplayPort audio (apple,t6050-dpaudio x3 and their display ADMACs and DARTs)
  - every external display over USB-C/Thunderbolt. v272-29 gave dcpext0, dcpext1 and dcpext2
    three typec-routes each. Upstream's J714c has no typec-routes on any dcpext, and its dcpext0
    is HDMI only.
  - our dcpext3 HDMI, replaced by upstream's dcpext0 HDMI (tested on a J714c at 2560x1440)

  It gains upstream's G17C GPU and panel layout. Nobody has booted this combination. Another
  option is to keep upstream's J714c and add the SD reader, DP audio and the Type-C display
  routes from the J714s as a small patch, as was done for the jack. Not done here.
- **0007**: the J716s camera light (cil) override now sits beside upstream's decision that the
  J716s has a hardware camera light and needs no software indicator. Not the J714s.
- Upstream also dropped `apple,camera-indicator` from the J714s camera (#5169). On this package the
  J714s camera no longer waits for a software indicator on the panel; the green LED is the
  indicator. Microphone indicators on LED Macs are left to the desktop (3045ea45a786).
