# Aura r26: the J714s 27.2 series rebased onto aura faaeed17 (1.0.0b20)

Old base f6d78b6872ac28eb6c1d92e998617642e70d5ee4 (r25, 3 patches), new base
faaeed17ca249a81b1a377b64afef770c19c7b6b (tag v1.0.0b20, "Merge pull request #705 release/1.0.0b20",
the commit alarm-aurora's packages/aura 1.0.0b20-4 pins; 189 commits newer, 102 of them non-merge).
New series: 2 patches (0001-0002 in this directory), concatenated as aura-j714s-27.2.patch
(sha256 3cd991d5193a2b2ec40181042a74e458295e8c9c259b151267edb2458fb48696).

## Per old patch

- 0001 the J714s 27.2 G17S GPU build 26B123 (TripleU): DROPPED, UPSTREAM. #668 (37698011, Rolando
  Trevino, PR from AlexVittorioCastellano's branch, merged 647f1d5a) adds the same row: the same
  eight boot-filled ranges (26B8125's: 0x224/4, 0x23c/8, 0x49764/0x740, 0x49ea4/0x231, 0x50224/4,
  0x5023c/8, 0x9d1ec/0x740, 0x9d92c/0x231), the same digest 2b4613c6 2a8a007f ... 913f0fd9, the same
  name "26B123" and letter 'S', so the J714s's log line ("T6050 G17S 26B123 enabled") does not
  change. Only upstream's comment differs (it names the J716s). Cherry-picking ours conflicted on
  that comment alone.
- 0002 the M5 Max 27.3 GPU digest, aura #172 (TripleU, co-author joshuaswarren): KEPT as new 0001,
  unchanged. The J714c still names its GPU apple,agx-g17s: v272-29's t6050-j714c.dts includes
  t6050-j714s-gpu-panel.dtsi, which includes t6050-j714s-j716s-gpu.dtsi (compatible =
  "apple,agx-g17s", line 131, checked in ush:~/m5/work/k29-git 8b458d18), so it goes through the
  G17S digest table, not the apple,agx-g17c fill. Same caveat as r25: 27.3-beta only, and the
  digest is not cross-checked against the kernel's "27.3 (26C5035r), G17C" entry.
- 0003 the M5 Max (J714c) G17C 27.2 GPU build 26B123 (XY55bqg6iAw8ttP): KEPT as new 0002, unchanged.
  Same reason as 0002 (J714c DT names the GPU apple,agx-g17s).

Both kept rows matter only with a v272-29-style J714c tree. The kernel rebase in progress beside
this one (patches/j714s-27.2/linux/REBASE-v272-30.md, uncommitted) drops our J714c GPU patches for
upstream's t6050-gpu-g17c.dtsi, whose node is "apple,agx-g17c", "apple,agx-g17s". dt_set_gpu()
tries t6050_g17c_applies() first, so with that kernel the J714c takes #281's ADT-driven G17C fill
and never reaches the G17S digest table: 0001 and 0002 become dead code (harmless). Drop both at
the first Aura re-pin after v272-30 ships. Neither row can match on a J714s (different digests).

Both kept patches apply to faaeed17 with git am, no 3-way merge and no fuzz (the PKGBUILD applies
them with patch --fuzz=0). The table grows build[5] -> build[7]; upstream's own 26B123 G17S row now
sits where our old 0001's was, so the hunks are byte-identical. No [r26 port] line:

    $ git range-diff c070f06a..f9614ffa faaeed17..HEAD
    1:  dab3e0da = 1:  79c41f3c kboot: T6050: also admit the M5 Max's 27.3 GPU build (aura #172)
    2:  f9614ffa = 2:  451f0386 kboot: T6050: admit the M5 Max (G17C) 27.2 GPU build (26B123)

The table is only ever indexed by the matched row (t6050_gpu.build[step - 2].gpu/.name in the log,
the loop in t6050_gpu_check()), so inserting the two rows before the G17D rows changes no
position-dependent code.

## Upstream changes since f6d78b68 that touch the T6050 / J714s

Authors are the commit authors, not the merge committers.

GPU
- #668 37698011 (Rolando Trevino): T6050 26B123 G17S build (see 0001). No change for us: we already
  had the row.
- #655 81bd7b05/bb47cd40 (Nick, m0d16l14n1): per-OPP opp-microvolt-sram from perf-states-sram.
  dt_set_gpu_g17() only, which serves T8140/T8142; the T6050 path (t6050_gpu_opps(), #534) is not
  touched. No change on the J714s.
- #645 66a1738b (Satya Benson), #656 c47039be (DjDeveloperr): packed property name lists, room in
  the ESP Stage 2. Size only.

Display / HDMI
- #674 9fb831ab (Alex Castellano): "enable the HDMI port's fixed route beside the internal display".
  BEHAVIOUR CHANGE ON THE J714s. t6050_ext_one() now treats an engine with hdmi-hpd-gpios and no
  typec-routes as a fixed route and walks it (PHY, hotplug/power GPIO controllers, and now the
  crossbar from mux-controls) even with the panel present. v272-29's J714s dcpext3
  (dcp@306e00000, t6050-j714s-hdmi.dtsi) is exactly that. Every node on its route is already
  enabled in the v272-29 DTB (pinctrl_aop okay, smc_pcio gpio no status, atc3_phy okay and its
  power domains, atc3_dpxbar okay), so the walk should enable nothing and log nothing; a route not
  fully described is logged "handed off without it" and is not fatal. Expected: HDMI unchanged.
- #592 9333aa75/d86af18d (Satya Benson): boot framebuffer to the engine that scanned it out. Only
  panel-less T6050 boards (headless path); the J714s has a panel. No change.
- #591 f7771e54/07635856 (Satya Benson): dcp speaks the firmware-27 dptx-port interface (endpoint
  0x2c) and answers OOB calls; #597 83946b1d (Satya Benson): bind the dptx endpoint that announces
  RemotePort. Only where aura itself drives a DCP's DPTX (modeset); the J714s panel is iBoot's and is
  handed off. Not expected on our path.
- #597 f8d4f63e (Satya Benson): a firmware-placed live RTKit buffer (T6050 dcpext OSLog) gets its own
  no-map carveout; fails closed if it can't. Only on a live DCP hand-off (aurora,dcp-retained-heap
  from an earlier aura stage, F_LIVE_DCP); our Stage 1 does not do that.
- #633 27193eda (Satya Benson): fw_versions strings inline (touches kboot_display_handoff.c and the
  t6050_display host test). Size only.

Sleep / hibernation
- #671 2fc0ac91 (Marcelo Alcantara): no aurora,s2r-mailbox on a raw Stage 1 boot of an
  execute-window chip (M4, A18 Pro, M5 and later; data/execute-window.json covers 0x6040-0x6fff).
  Decided by ctxr_exec_window(), the live CTXR probe. Our Stage 1 is the padded Mach-O with the
  execute window, so the J714s keeps the mailbox; if the probe ever fails Linux silently stays on
  s2idle (the J714s uses s2idle today anyway, per docs/maintenance.md).
- #653 8511cf8e/87848e66/551fdd3b/a6abf26b (František Balázsy): the ESP Stage 2 requests the
  hibernation layout on every boot (hib=0 turns it off). hib_chip_supported() is T6040/T8142 only,
  so on the T6050 no fixed CTXR window is requested and the layout is refused with one log line
  ("hib: fixed layout refused: the fixed layout is only known for T6040 and T8142"). The boot
  watchdog is kept across the hand-off only with hib=1, which we don't set. No change beyond the
  log line.
- #682 0f03267b/19755004/eb62892b (Ryan Murray): ISP DART filter from the ADT for sleep replay.
  dt_set_isp() returns dt_t6050_isp_transaction() first on T6050, before the replay label, so the
  J714s does NOT get this. No change (and no camera-after-deep-sleep fix for us).
- #667 e684ee89/45dbc463 (DjDeveloperr): no wake-time PCIe replay for a host the OS restores
  (nodes with apple,pcie-host). v272-29 DTs carry apple,pcie-host only for t6030, t8122, t8132 and
  the J700, not t6050. No change.
- #664 ffaa715a (Erik Bourget), #663 c1017d8b (Muness Castle), #659 6962307a (Satya Benson), #639
  ae08762a (Pim Jeursen): S2R wake fixes for A7-M3 / T6020 / T6021. Not T6050.

Audio
- #599 d0650301/9d5c5cdc (LiamRay11, Ryan Murray): kboot_audio_amp_config() now writes each speaker
  amp group on a malloc'd copy of the tree and keeps it only when the whole group was set, on every
  chip. Same result on the J714s unless the heap or the tree runs out of room, in which case the
  group is left as the DT gave it ("kboot: audio: ...: no memory for a copy of the tree").
  dt_set_speaker_safety() unchanged.

Storage / NVMe (post-M4, so the T6050 too)
- #593 7a55e1da/f547c53e/393f89bd/d82fa5db (Erik Bourget, František Balázsy), #650 56a0c678 (Ryan
  Murray): an ANS that is running from iBoot, says no HELLO, or crashes in a warm start is reset and
  started again. #426 d75cfcdd (DjDeveloperr): CSTS.RDY wait from CAP.TO, clamped 5-60 s. Only if
  the Stage 2 starts NVMe on this boot (boot= from storage); a working start is unchanged.

Stage 1 / chainload / build
- #554 3530b019/31690712 (DjDeveloperr): Stage 1 never copies a Stage 2 onto a live coprocessor log;
  needs an unlocked RVBAR, so M1-M3 only. #596 0316f176 (Satya Benson): Stage 1 can start a Mach-O
  Stage 2. Both are Stage 1 changes; our ESP Stage 2 is raw. Nothing enrolls the new Stage 1.
- #658 aa05fc66 (DjDeveloperr): exception vector tables placed together (aura.ld, aura-raw.ld).
  _file_limit 0x120000 unchanged.
- #643 31fe4e8d (Satya Benson): BUILD_TAG with the commit count. Our build reports
  "1.0.0b20-gfaaeed17-dirty" (the patch makes the tree dirty).
- #678 d4d5134c (stefano), #595 a671503a (Satya Benson), #594 2ebf1a90 (Satya Benson): boot= accepts
  zstd initramfs and several pieces, and says why a spec is refused. We don't use boot=.
- #690/#685 (Ryan Murray): CI on debian:trixie, gcc RELR packing. Not our toolchain (clang + lld).
- Not T6050: #677/#679/#689 (T8152), #660 (T8142 hibernation), #649/#656/#654/#675/#676/#673/#665
  (T6020/T6030/T6031), #651 (T8112 ANE), #648 (T8122), #646/#644/#686/#703 (guest tooling).

Kernel pairing: 1.0.0b20 says it pairs with Linux f5f6446c and that the hibernation layout and the
deep-sleep mailbox are read by f5f6446c and later. v272-29's upstream base adfbed8fafe0 contains
f5f6446c (git merge-base --is-ancestor in ush:~/m5/work/linux).

## Stage 1

No re-enrol needed. start.S and the load header are unchanged: the ESP Stage 2 still starts with
"AURALOAD" version 1 at 0x808, flags 7, only the footprint field differs (0x3b0000 vs 0x3a8000
in aurora25). The enrolled Stage 1 (22b71758 era) only tests F_RUN_BASE, as in r25. Not booted yet.

## Build

docker archlinux:base-devel on ush (x86_64 cross-build, as aurora25: ush:~/m5/work/a26/build.sh is
a25's with the label changed), makepkg as user b, CARCH=aarch64 --ignorearch, Rust 1.99.0 (still
the stage1-size CI pin alarm-aurora's job uses), clang 23.1.7. check() passed. The same flags as
r25 (RELEASE=1 CHAINLOADING=1 USE_CLANG=1, Omarchy logo; then ESP_STAGE2=1). alarm-aurora's
1.0.0b20-4 PKGBUILD applies no patches on faaeed17 and builds with Rust stable; its extra secure
Stage 1 flavour is not built here.

Host tests in a throwaway container on the patched tree: test_t6050_g17c_fill,
test_t6050_mcc_handoff, test_chainload_run_base, test_chainload_macho, test_t6050_tree_shape,
test_t6050_handoff_bounds, test_t6050_atc_dp_phy, test_dptx_phy_t6050, test_s2r_mailbox_gate,
test_pcie_t6050_link_speed, test_t6050_atc0_debug: 188 passed.

Recipe: ush:~/m5/work/a26/PKGBUILD (_commit faaeed17, pkgver 1.6.1.aurora26.v272, pkgrel 1).
Package: ush:~/m5/work/a26/m1n1-aurora-1.6.1.aurora26.v272-1-aarch64.pkg.tar.zst
  sha256 4207733f7e9beb991fb55159971ba2a185e3fa7e50488e1a78ac55cdc8bb3fc9, 3077512 bytes
  usr/lib/asahi-boot/m1n1.bin (ESP Stage 2) e39cf02ab102eecc4430cc0e05583a6555bbf83cf140f561950cc86a62a9fa9d
  Stage 1 aura-raw.bin ca2c2ba46c2d5b4b3cd797585ce438a769224ead4420167f7ab1b9d99c80fbcd
  Stage 1 aura.macho f0ca7236af98e18af1b3526627fe6153944982b329d41a57d45ec2e419fa791c
  Stage 1 aura-boot.macho 991d4d47d50fa29a4db08cbe8b246e336b338b23f8e96729409d15b33b680be6
Verified in the ESP Stage 2: digests 2b4613c6 (upstream's 26B123 G17S row), 6648ece7, b7971783,
85d0fd82, af68d034 present once each; "T6050 operating points" and "T6050 MCC: enabled" present.

Sizes (bytes), aurora25 -> aurora26:

    ESP Stage 2 m1n1.bin    3833856 -> 3866624  (+32768)
    Stage 1 aura-raw.bin    1458176 -> 1474560  (+16384)
    Stage 1 aura.macho      1310720 -> 1310720
    Stage 1 aura-boot.macho 1572864 -> 1589248  (+16384)
    package                 3014599 -> 3077512

m1n1/boot-ctxr.bin grows by the Stage 2's 32 KiB. Release 10's was 10389172 B with aurora24's
4063232-byte Stage 2, so with aurora26 and the same DTBs and U-Boot it would be about 10192564 B,
under the 11 MB Stage 1 loader limit by about 0.8 MB.

## What the boot test checks

Try it as an aura-try trial first. Dump /sys/firmware/fdt on the aurora25 boot and on the trial
boot and diff them as dts; this covers most of the list.
- GPU: "T6050 G17S 26B123 enabled" and "T6050 operating points" filled, as on aurora25.
- HDMI (#674): dcpext3 handed off, no "dcpext3: its route is not fully described" line, and no
  "route node(s) enabled" line expected; hotplug an HDMI monitor.
- Sleep (#671): "FDT: no S2R mailbox: raw boot of an execute-window chip" must NOT appear, and
  /chosen/aurora,s2r-mailbox must be there as before (no aurora,s2r-unavailable).
- Hibernation (#653): "hib: fixed layout refused: the fixed layout is only known for T6040 and
  T8142" is expected and harmless; no aura,hibernate-layout in /chosen.
- Speakers (#599): no "kboot: audio: ... no memory for a copy of the tree"; the speaker amp
  properties in the DT unchanged; the speaker self-check passes.
- Storage: no ANS reset or warm-crash lines from #593/#650.
- MCC/SLC, camera, panel hand-off, Touch ID, Wi-Fi: as on aurora25.
