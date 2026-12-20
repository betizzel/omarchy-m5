# linux-aurora r31 rebase: v272-30's 9 patches onto e5ad5200035c

- Old base: aurora-silicon/linux b45f167308d6 (v272-30) + 9 patches (this directory at v272-30).
  The v272-30 trees on ush were lost when ~/m5 there was wiped on 2026-12-16. ush ~/m5/work/k30-git
  was rebuilt from b45f1673 + the 9 committed patches (HEAD 976420e95). Its t6050-j714s.dtb is
  byte-identical to the one in the published v272-30 package (repo-aarch64, sha256 23a5aadd...3012fc).
- New base: e5ad5200035c3c17ee2f90e7a7be6af5b41b91c0, the commit aurora-silicon/alarm-aurora's
  packages/linux-aurora PKGBUILD pins as pkgrel 71 (alarm-aurora ed6d74c; rtb1 3739ed88e6f2). It is
  the head of upstream's `rtb-1` branch, not of main: main c7eccabbc8ee plus #6602, the revert of
  #6525 (tipd I2C async probe). 2712 commits after b45f1673 (GitHub compare). Upstream's version is
  still 7.3.0.
- Tree: ush ~/m5/work/k31-git (worktree of a fresh ~/m5/work/linux, shallow since 2026-11-20),
  HEAD ca01bfee7880.
- Series: 0001..0008, written with `git format-patch e5ad5200`. rerere was off for this pass.

## Per-patch decisions

| Old | Decision | New | Evidence |
| --- | --- | --- | --- |
| 0001 adaptive sync param name | ported clean | 0001 | Upstream still sends a bare `15` at both fw27 sites |
| 0002 fw 27.3 full IOMFB table | ported clean | 0002 | No upstream change to the 27.3 table or swap. #6507 (6777ae2e9, DjDeveloperr) admits 27.2 DCP images by version instead of build UUID; it does not touch the 27.3 path |
| 0003 J714s HDMI DT | ported, context only | 0003 | The include followed upstream's `&aop_audio` block that deleted apple,hpai-indicator and apple,lpai-indicator. #5295 (86051e41c, Ryan Murray) removed that block (microphones gated on the panel again). The include now follows `#include "t6050-aop.dtsi"`. Upstream's J714s is still Type-C only: no atc3-hdmi include, no HDMI node |
| 0004 HDMI: complete flips locally while connecting | ported, context only | 0004 | 3-way merge, no conflict. Context: dcp_hdmi_update_locked() takes a second argument, and iomfb_poweron() logs at dev_dbg. Upstream's new fixed-HDMI work (#5909 5ff21c2a5 and #5999 1c324c6e2, DjDeveloperr; #6069 832b3b3a3, Ryan Murray) keeps HPD lows, retrains, and defers release. None of it completes swallowed presents |
| 0005 HDMI: set the output up again after sleep | ported clean, see Unsure | 0005 | dcp_platform_resume() still calls dcp_fabric_hdmi_reinit() for `external_native` only. Upstream's J714c HDMI (dcpext0) relies on the crossbar's own s2idle route restore (#5667). Kept as in v272-30 |
| 0006 centauri WPA/WPA2 mixed (TKIP group) | ported clean | 0006 | Still no TKIP upstream |
| 0007 J716s front camera | ported, context only | 0007 | The &isp0 override now goes after upstream's new `#include "t6050-qspi-nvram.dtsi"` (#6548). Upstream's t6050-isp.dtsi presets are unchanged (one 1920x1080 preset), so the 1280x720 preset is still ours |
| 0008 J714c jack, mics, AOP; speakers held off | superseded, dropped, see Unsure | - | Upstream's J714c now has the jack and the whole sound card: #5635 (3b195ef2c, Andrea Ciceri, with Ryan Murray) includes t6050-jack.dtsi (CS42L84 on i2c2, AP pins 134/139) and t6050-sn012776-speakers.dtsi, with a "Speaker" dai-link. t6050-aop.dtsi gives aop_audio the spkr and sense channels. Our 0008 deliberately had no speaker link |
| 0009 J714s LSTX pin back | ported, context only | 0008 | Appended after upstream's new qspi-nvram include. Upstream's J714s AOP reservation is still `<0 79>, <80 1>, <82 3>`, and 0003's dtsi still re-reserves 79 |

Totals: 9 -> 8. Dropped: 0008 (superseded by upstream's J714c sound card).

Ported commits keep the original author, date and message. No commit was adapted, so there are no
"[r31 port: ...]" lines. `git range-diff` against the rebuilt r30 tree shows patch bodies
identical to v272-30 for all but the context lines named above.

## Checks

- Combined patch: the 8 files concatenated into linux-j714s-27.2.patch apply to the e5ad5200
  GitHub tarball (sha256 c56109eb...748fd1) with `patch -Np1 -F0`, with no fuzz or offset. All 13
  touched files match the git tree.
- DTBs: all 11 apple/t6050-*.dtb build at r30 (rebuilt), plain e5ad5200 and r31 HEAD (defconfig,
  LLVM=1, host dtc) with no dtc warnings (ush /tmp/o-k30-git, o-up31-git, o-k31-git). Properties
  were flattened and phandle references resolved to paths (ush ~/m5/work/k31-tools/flat.py,
  recreated from the k30-tools version).
  - J714s: the series' effect (base vs base+series) is 83 changed lines on both b45f1673 and
    e5ad5200. These are `grep -c '^[<>]'` counts. The 144 in REBASE-v272-30.md was a raw
    `diff | wc -l` with hunk headers, the same effect. The only differences are phandle numbering, and that upstream moved the PCIe-C
    DMA engines under /pcie-tunnel-N (#5801).
  - J716s: the series' effect is the same on both bases (only the &isp0 override).
  - J714c: the series no longer touches it.
- J714s DTB, shipped v272-30 vs this build (t6050-j714s.dtb, flattened; 234 changed lines, 74 of
  them SMC hwmon node renames, #6043):
  - Audio: /sound, the six SN012776 amps, the CS42L84 and aop_audio's dmas (cout, cin, spkr,
    sense, hpai) are identical. New: aop_audio `apple,hpai-indicator` and `apple,lpai-indicator`
    pointing at the internal DCP (#5295, microphones gated on the panel indicator again). The
    three display ADMACs (DP audio) differ only in apple,admac-control phandle numbers.
    macaudio_j714_cfg is unchanged.
  - Display: internal dcp@48ae00000 gains apple,panel-size, apple,panel-corner-radius and
    apple,panel-cutout-join-radius (#6121). The 12 ATC DP IN controllers (dpin@...) are no longer
    disabled (#5820). PCIe-C PIO DMA engines move from /soc to /pcie-tunnel-0..2 (#5801). Our
    dcpext3 HDMI and its routes are unchanged. ISP: apple,camera-indicator back to the internal DCP
    (#5295), apple,camera-privacy-led added.
  - Sleep and power: USB DARTs iommu@2a2f00000/2a2f80000/2aaf00000/2aaf80000/382f00000/382f80000
    get apple,keep-live-across-sleep (#1699). Power controllers 288300000 @150/@168/@180 get
    apple,sleep-wakeup-path (#1699). 280900000 @118/@138/@148 go from disabled to okay with
    apple,firmware-owned (#5816), and iommu@411000000 gains the @148 power domain.
    280600000 @248 loses apple,always-on and gains @1f0 as parent (#6533, AUSS power-gates when
    the routers are idle). aic-timebase is enabled (#6574). The PMP drops apple,sram-keep (#5737),
    and 286806000 gains apple,pmp-voter and a floor-soc-max domain that jpeg, prores, avd and the
    video encoder now hold as "perf" (#5659). The sleep-controller's own properties differ only in
    phandle numbers.
  - New: qspi spi@505118000 okay with flash@0 (jedec,spi-nor, 25 MHz, rx 2 / tx 1) and
    partitions/partition@700000 "nvram" (0x700000, 0xc0000) (#6548). See Unsure.
  - GPU: the gpu-fw DMA controller's clocks and the gpu apple,* phandles are renumbered.
- J714c, e5ad5200 (2(a) of the task): upstream now has
  - the SD card reader (pcie@1cb0000000/pci@1,0/mmc@0,0, t6050-sdreader.dtsi, #2291)
  - Type-C/Thunderbolt display routes on two engines, dcp@302e00000 and dcp@392e00000, three
    routes each, through t6050-j714s-display.dtsi (#2283). dcpext0 stays HDMI only. It also
    includes t6050-j714s-left-usb4.dtsi, t6050-atc1-dp-tunnel.dtsi and t6050-atc0-enable.dtsi.
    v272-29's J714c had routes on three engines. The J714s has them on three
    (dcp@2b2e00000, @302e00000, @392e00000).
  - not DisplayPort audio: t6050-j714s-dpaudio.dtsi is not included and the J714c DTB has no
    apple,t6050-dpaudio node.
- Config: olddefconfig of the recipe's config on e5ad5200 adds only upstream symbols at their
  defaults. validate-config.py passes, and config and j714s-required.config are unchanged. Compared
  with the recipe's config:
  - on: CAPTURE_PRIVACY (DEFAULT_MODE=0, STYLE_AUTO), APPLE_ADT_SYSFS, APPLE_J613_DISPLAY_SYNC,
    APPLE_MCC_BOOT_DMA, APPLE_PANEL_NOTCH, APPLE_PMGR_PSD, APPLE_PMP_T8103=m,
    APPLE_SEP_HDCP_INTERFACE, APPLE_TOUCHID_BUSY, ARM64_TPIDRRO_CPU, DRM_APPLE_CEC, and v272-30's
    APPLE_AURA_HIBERNATE, ARCH_HIBERNATION_CLEAN_IMAGE, DRM_APPLE_HDCP, DRM_NOUVEAU_GALAX_LED_CORE=m
  - off: CAPTURE_PRIVACY_PANEL_OFF_CONTINUE, DRM_APPLE_DCP_T8152, DRM_XE, HID_APPLE_MTP_KIWI,
    I2C_DP855, MM_SUBPAGE_PMD, TRUSTED_KEYS_IMPORT, USB_BILLBOARD, and v272-30's
    APPLE_AOP_VOICETRIGGER and SENSORS_APPLE_AON_PTD
  - CONFIG_PTDUMP=y in the recipe's config does not survive olddefconfig (nothing selects it,
    PTDUMP_DEBUGFS is off). Not checked whether this already happened in v272-30.
  - MTD: MTD=y (mtdchar is part of the MTD core), MTD_BLOCK=y, MTD_SPI_NOR=y, SPI_APPLE_QSPI=m.
    See Unsure (nvram).
- Build: on ush in ~/m5/work/k31, the same way as v272-30: build.sh in docker
  archlinux:base-devel, cross makepkg as user b, CARCH=aarch64, --ignorearch, Rust 1.98.1, clang
  23.1.7. Two differences from k30:
  - build.sh keeps the PKGBUILD's sha256sums, so makepkg checked the values in the recipe. All 9
    sources passed.
  - It sets OMARCHY_CROSS_KERNEL=1 (the PKGBUILD's own switch), so the headers package is not
    attempted. In k29b and k30 the headers package failed: the host strip cannot read the arm64
    vmlinux.
  - Our touched files (drm/apple dcp, iomfb and dcp-fabric; centauri_wifi.c) build without
    warnings. The build's 62 warnings are upstream's (nvme/host/apple.c and mt7932_bt_pcie.c
    thread-safety analysis, Rust dead-code warnings).
- Package: ush ~/m5/work/k31/linux-aurora-7.3.0.aurora17.v272-31-aarch64.pkg.tar.zst, sha256
  01c881cbe50157ffa085256f4fd3b39d02f6ede2f21d37b0494abf81733a8252.
  - kernelrelease 7.3.0-17.v272-31-ARCH.
  - 1758 modules: v272-30's 1757 plus pmp-t8103.
  - 11 t6050 DTBs. The packaged t6050-j714s.dtb is byte-identical to the one checked above.
  - It still ships the speakersafetyd hold drop-in and extract-mesa-calibration.
- KUnit: not run. Not booted.

## Upstream changes since b45f1673 that touch T6050 / J714s (for credits)

Commit authors, PR numbers from GitHub's commit-to-PR lookup.

- DjDeveloperr: #6548 boot NOR qspi and nvram on J714/J716 (ea65d2d240e8); #6459 apple-qspi
  25 MHz dual-IO reads on T6050; #6278 shared speaker and jack includes (J714s DT now includes
  t6050-jack.dtsi and t6050-sn012776-speakers.dtsi, byte-identical DTB); #1699 USB power domains on
  the wakeup path (with Joshua Warren: T6050 USB DARTs kept live across sleep); #5909 fixed-HDMI
  lows kept across the masked HPD interval; #5999 fixed-HDMI retrain when HPD returns; #6320
  idle-off fw27 external DCPs kept dark across deep sleep; #6502 T6050 SKU gates generalized; #6507
  27.2 DCP images admitted by version; 6329bedec sleep skips idle-off T6050 dispext ADMA restore;
  8e7691763 async suspend/resume incl. T6050 AOP2; the async probe/PM series (121691d76,
  a4a2c090d, 910737bba, ac20bc243, 32fc3231c)
- Ryan Murray: #5295 capture privacy core (camera and microphone indicators back on J714/J716,
  camera in-use light, apple,camera-privacy-led); #2283 J714c external displays through the J714s
  routes; #2291 shared SD reader and its DART power state (J714c gains it); #5801 PCIe-C DMA
  engines under their tunnels; #5816 USB4 power domains to the fabric; #5820 DP tunnel inputs
  enabled; #5798 shared ATC2 USB4 router description; #6043 SMC sensor and fan node names; #6121
  panel geometry; #5737 PMP SRAM data offset on T6050; #6574 aic-timebase on T6050; #6069
  fixed-HDMI release deferred until active; a9f87fa95 revert of remaining async-probe drivers
- Andrea Ciceri: #5635 J714c sound card and speakers; #5636 J714c suspend-to-RAM resources; #6152
  J714c SMC temperature probe labels
- vlad: #5659 SoC rail floor for the media engines and the PMP's PMC voter (J714s, J714c, K114s,
  K116s); 9654de6df nvme-apple T6050 sleep shutdown notification in suspend_late
- Erik Bourget: #6533 AUSS power-gates when routers are idle; async probing on drm/apple and the
  ATC PHY
- Joshua Warren: #1699 (with DjDeveloperr) T6050 USB DARTs live across sleep
- Audio, all Macs including the J714 card: Dylan Ironside, the tas2764 per-amplifier Apple
  shutdown dance (914caed98 and follow-ups; no J714s DT property uses it yet); Ryan Murray,
  per-amp gain limits (5fcfb7b83) and cs42l84 seated-plug detection at probe (fe03da6ad); Paul
  Mairhofer, speaker protection floored on PM_RESTORE_PREPARE (8a6c5380f). chrisohearn moved the
  K114s to v2-only protection (83028afdd); the J714 config is unchanged.
- Speaker grant rules (#3212-style): #3212 itself (refuse a grant after another file re-routes the
  speakers) is in both bases. In this window macaudio.c has only 7 commits (+22/-63): the J614/J616
  and J704/J815 config dedupe (0813d1eee), K114s to v2-only (83028afdd), the floor on
  PM_RESTORE_PREPARE (8a6c5380f), per-amp gain limits (5fcfb7b83) and async probe/PM (added, then
  partly reverted). None changes the grant or route checks or macaudio_j714_cfg.
- Touch ID / SEP: Ryan Murray, Touch ID sensor idled and settled after a no-frame timeout
  (b6dfba456); Erik Bourget, log levels; František Balázsy, read-only /dev/sep-key ioctls.
- Camera: Allan Clempe, H17 ISP tuning (face/body detection, tone mapping, noise reduction);
  Paul Mairhofer, ISP hibernation and ANE ops; Artyom Astafurov, H17 lens distortion data;
  Jian Chao Man, ISP firmware mapping bounds.

## Unsure

- **Boot NOR and nvram now exposed on the J714s (#6548, ea65d2d240e8, DjDeveloperr, committed
  2026-12-16 02:38 UTC).** e5ad5200 contains it (119 commits before it). The J714s DTB gains
  `spi@505118000` status okay, `flash@0` (jedec,spi-nor, 25 MHz, 1-1-2) and
  `partitions/partition@700000` label "nvram", reg 0x700000 size 0xc0000. The rest of the boot
  NOR has no node. The partition has no `read-only` property. The write limit is in the driver,
  not the DT: spi-apple-qspi (SPI_APPLE_QSPI=m here) starts read-only (module parameter
  `read_only`, default true, which boot arguments and insmod cannot clear). Root can clear it at
  runtime through /sys/module/spi_apple_qspi/parameters/read_only. After that, the driver allows
  bounded, verified programs and 4 KiB erases inside the DT's nvram partition only, and only on
  boot NOR parts on its list (spi-apple-qspi-policy.h: Winbond W25Q16/W25Q64 JEDEC IDs, Macronix
  and GigaDevice status rules). mtdchar is built into the MTD core (drivers/mtd/Makefile), so with
  MTD=y the PR's /dev/mtd/by-name/nvram -> mtd0 is what to expect. The PR reports asahi-nvram
  reading 45 variables and asahi-bless listing volumes on a J714s, read-only, and the NVRAM
  unchanged across s2idle. For comparison, chrisohearn keeps these closed on the K114s (his
  r3p-spk/0001). Not changed here; for the owner to decide (for example a `/delete-node/` or
  `status = "disabled"` for &qspi in our J714s patch, or keeping the module read-only).
- **J714c speakers (0008 dropped).** v272-30's J714c had no speaker link and no spkr/sense DMA
  channels. On this package it has upstream's "Speaker" dai-link and both channels. The kernel's
  grant/lease gate in macaudio (apple,j714-macaudio, macaudio_j714_cfg, unchanged) still holds the
  amps at the floor until an owner grants a lease. speakersafetyd-hold.conf also matches
  apple,j714c. Andrea Ciceri reports J714c speaker playback under speakerguardd v2. Not run on a
  J714c here.
- **0005 next to upstream's fixed-HDMI changes.** #5999 retrains on HPD return and #6069 defers the
  adopted fixed-HDMI release. Both act on our dcpext3 too. Untested together with 0004/0005.
- **Base is a release branch head.** e5ad5200 is not on main: it is rtb-1 (main c7eccabbc8ee +
  the #6602 revert). The next re-pin on main will need #6525 checked again.
- **Upstream config not taken.** Our recipe keeps its own config. alarm-aurora's linux-aurora
  config changed after pkgrel 59: xHCI core and xhci-pci as modules (fd004e1725d6), guest TPM and
  EFI measurement built in (2fd648635b2a), madvise THP (66c21e48fd15, 052f984128f9). None were
  applied here.
- **Async probe and suspend.** Many Apple drivers moved to async probe or async suspend and
  resume in this window, and some were reverted (a9f87fa95, #6602). J714s sleep with this mix has
  not been run.
- **Capture privacy (#5295).** The DT routes are back: the J714s microphones (hpai, lpai) and the
  camera point at the internal panel's indicator. This config has CAPTURE_PRIVACY_DEFAULT_MODE=0,
  which per its Kconfig help means "off: capture is not gated and the kernel shows no indicator;
  the desktop shows its own". So by default nothing is gated on this package, unless
  capture_privacy.mode= is set on the command line or raised at runtime. Not run here.
- The k30 build directory and its tools on ush were lost before this pass. build.sh and flat.py
  were recreated from the earlier session transcripts, so they may not be byte-identical to the
  k30 originals.

## Boot checks (owner)

1. Boots; `uname -r` is 7.3.0-17.v272-31-ARCH; dmesg shows no new DCP, AOP or SEP errors.
2. Internal panel, brightness, then the HDMI port: a TV at boot, hot-plug, unplug and replug.
3. s2idle (lid) with HDMI connected: HDMI comes back (0005 + #5999/#6069), Type-C displays too.
4. Deep sleep if enabled (apple_sleep.deep=1 on the 15-core): suspend, resume, Wi-Fi, USB, SD.
5. Left-front USB4 port: a dock or display (LSTX pin 79, 0008); no "failed to take the LSTX pin
   back".
6. Speakers under speakerguardd v2 (grant, playback, sense), headphones, jack detection with a
   plug seated at boot (fe03da6ad).
7. Internal microphones with the panel on, and with the lid closed on an external display
   (#5295; capture_privacy mode should read 0).
8. Camera: streams, green LED on, no extra gating.
9. Touch ID: enroll check and unlock (b6dfba456).
10. `cat /proc/mtd` and `ls -l /dev/mtd/by-name/`: whether nvram appears. Check that
    /sys/module/spi_apple_qspi/parameters/read_only reads Y, and whether anything in the image
    (asahi-nvram, a bless step) tries to clear it. Decide the nvram question above before booting
    this on the daily Mac.
11. Wi-Fi on a WPA/WPA2 mixed network (0006).
