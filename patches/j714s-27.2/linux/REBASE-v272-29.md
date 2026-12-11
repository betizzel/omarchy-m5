# linux-aurora r29 rebase: v272-28's 16 patches onto current upstream, plus #4286

> 2026-12-06: re-pinned again, on main adfbed8fafe058d3e4fd9a11f95ab2f98e9c76d3 (1680 commits after
> 03e250c8). The series is now 11 patches. The table and checks below describe the first pin;
> the "Re-pin on adfbed8f" section at the end has the decisions for this one. Tree: ush
> ~/m5/work/k29-git HEAD 8b458d18d93a (tag r29a is the first pin's head).
> - Dropped as upstream:
>   - 0014-0015, #4286: its commits 9e8fe6433743 and 46232f7d211f are on main (merge 9747d281ca7d).
>   - 0008, J716s jack: replaced by upstream's J716s audio, 29b2af51f442.
>   - 0009, J714c Touch ID: replaced by dbbdb58d3148.
> - #3964 (T6050 ANE engine bridges, merge 66622e235e62) comes with the base. The J714s DTB's
>   neural-processor node has reg-names "engine", "pmgr", "pwgate", "xl".

- Old base: aurora-silicon/linux b32acf0b7844 (v272-28) + 16 patches (this directory at v272-28)
- New base: main 03e250c8a1d37a4ff404cec6e448f6e1122261fe (2107 commits later)
- Tree: ush ~/m5/work/k29-git (worktree of ~/m5/work/linux), HEAD eb69ac0a1f95
- Series: 0001..0015, written with `git format-patch 03e250c8`
- Control: all 16 old patches still `git am` in order onto b32acf0b (tag r29-old in the tree)
- New at the end: aurora-silicon/linux #4286 (tully-8888), head 46232f7d211f, both commits cherry-picked unchanged
- Build: package built on ush, see Checks

## Per-patch decisions

| Old | Decision | New | Evidence |
| --- | --- | --- | --- |
| 0001 adaptive sync param name | (c) ported clean | 0001 | Upstream still sends a bare `15` at both fw27 sites (iomfb_template.c 2676, 4455). No functional change |
| 0002 fw 27.3 full IOMFB table + 27.3 swap record | (c) ported, context only | 0002 | iomfb_v27.h conflict only: upstream added the D003 extended bandwidth reply declarations at the same spot (8f9a1eb3c5d9, bdff788a215b, af1d77fc4081). Both kept. No upstream commit touches the 27.3 table or swap; iomfb-peer-runtime-v27.inc unchanged |
| 0003 J714s HDMI DT | (c) ported, context only, see Unsure | 0003 | The #include goes before the camera-indicator block, which is now upstream (#3661). This is the same file order as v272-28. Upstream 529fabddbcf6 added a shared t6050-atc3-hdmi.dtsi (dcpext0, hybrid, PHY and crossbar disabled until the boot loader enables them). Only the K114s/K114c include it. Its message says the J714s "can once their HDMI is tested", so ours is kept beside it |
| 0004 T6050 HDMI: complete flips locally while connecting | (c) ported clean, see Unsure | 0004 | No upstream equivalent. Upstream #3667 (106a78345f37, 7ad8a08fe73e) holds the firmware's unplug report after the converter's power-up HPD blink. That is the same blink, handled by a different mechanism: it does not complete swallowed presents |
| 0005 T6050 HDMI: set the output up again after sleep | (c) ported, adapted | 0005 | Upstream #3867 (df35e00a666d) dropped the `external_native` gate in dcp_fixed_hdmi_reinit_locked(). It now reinits every fixed HDMI output after a deep sleep, which covers the J714s deep-sleep path. dcp_platform_resume() (s2idle) is still `external_native` only upstream. Our dcp_fixed_hdmi_sleeps() is gone, and the T6050 check moved to that caller. The reinit comment is kept. "[r29 port: ...]" line added |
| 0006 centauri t6050 WPA/WPA2 mixed (TKIP group) | (c) ported, adapted | 0006 | Upstream #3282 (f18d9d05cee8, 41d06c6a4ed9) added open networks. The connect refusal now has an `!open && (...)` branch, and the group check moved into it. #3944 (band caps) does not touch ciphers. Upstream still has no TKIP. "[r29 port: ...]" line added |
| 0007 J716s front camera | (c) ported, context only | 0007 | Upstream's J716s gained ATC0, the right router, the LSTX pins, High Power mode and the GPU/panel include after the ISP include. The &isp0 override is appended after them. t6050-isp.dtsi is unchanged. #3928 (c15fc569938a) picks setfiles by platform ID; `apple,imx958-setfile`, the cil reg and the cil properties still have no reader in the kernel tree (as in v272-28) |
| 0008 J716s jack, mics, AOP; speakers held off | (c) ported clean | 0008 | Upstream J716s still says "Audio is not brought up". The pinctrl_ap reservation is a different controller from upstream's new pinctrl_aop LSTX line |
| 0009 sleep: admit binned part (#3419) | (a) upstream | - | 9c56dce5a3b2 is on main (merge 5f711217e01d). Its +/- lines are identical to old 0009 (the patch-id differs only through context). Checked in sleep.c on main: fewer_cpus, the DT CPU inventory and the s2idle default |
| 0010 J714s software camera indicator (#3661) | (a) upstream | - | 2c29469663cf is on main (merge 6c0352e751ca). +/- lines identical. The new J714s DTB has `apple,camera-indicator-surface = <3>` on dcp and `apple,camera-indicator = <&dcp>` on isp0 from upstream |
| 0011 J714c SEP and Touch ID | (c) ported, context only | 0009 | Appended after upstream's new J714c tail (ports and High Power). Replaced by new 0012 anyway |
| 0012 J714c High Power mode | (a) upstream | - | 2832e58dd4b6 adds `apple,high-power-mode` to t6050-j714c.dts (and the other M4/M5 Pro/Max MacBook Pros) |
| 0013 J714c GPU + panel hand-off | (c) ported, context only | 0010 | Old 0012's High Power block was in the context and is left out |
| 0014 J714c jack, mics, AOP; speakers held off | (c) ported clean | 0011 | - |
| 0015 J714c described as the J714s | (c) ported, file unchanged | 0012 | Upstream t6050-j714s.dts changed only by #3661, which was already in the series, so a regeneration gives v272-28's file byte for byte. It replaces upstream's newer J714c work (c1022cbe5354 left-back port and left-front router, 647786f06b15, 2832e58dd4b6), as before. The peripherals.dtsi hunk (T6050_J714C) applies unchanged. "[r29 port: ...]" line added |
| 0016 J714s LSTX pin back | (c) ported clean | 0013 | Not upstream. Still needed: new 0003 re-reserves AOP pin 79 |
| - | new, #4286 commit 1 | 0014 | 9e8fe6433743 "t6050-j714s: set the busy CPU memory floor", cherry-picked clean (author vlad, message and Signed-off-by kept). `apple,cpu-busy-floor = <6 2>` on &clpc |
| - | new, #4286 commit 2 | 0015 | 46232f7d211f "clpc: lift fabric while GPU and ANE work run together", cherry-picked clean (author, message and Signed-off-by kept) |

Totals: 16 old patches -> 13 kept. 3 dropped as upstream: 0009 (#3419), 0010 (#3661), 0012 (2832e58dd4b6). 2 added from #4286, so the series is 15.

Ported commits keep the original author, date and message. Each adapted one has a
"[r29 port: ...]" line saying what changed.

### ANE patches on top of v272-29

| New | Change | Upstream commit |
| --- | --- | --- |
| 0016 | Set up both T6050 ANE engine bridges at power-up when the DT supplies the xl window | `6941b4a89548` (cleanup context refreshed around `free_irq`) |
| 0017 | Add the xl window to the shared T6050 ANE node | `5f7173c8b5aa` |
| 0018 | Add the same window to the J775c's separate ANE node | `7f74912e9c1f` |

All three are by vlad (tully-8888), from [aurora-silicon/linux #3964](https://github.com/aurora-silicon/linux/pull/3964).

### #4286

- State on 2026-12-04: open, not reviewed by a maintainer. The project's automated reviewer
  approved the head; review is still required.
- Base: 9c9e5f035baa, 304 commits behind 03e250c8. Both commits apply to 03e250c8 without
  conflicts.
- Hardware testing: the author tested on a J714s with an earlier version of the clpc.c commit,
  not identical to 46232f7d. That version was on another base and carried other CLPC changes,
  and the floor came from a Stage 2 DT overlay, not this DTS. Nobody has tested this exact head
  on hardware.
- Scope: the floor is on the J714s only. The J714c file (new 0012) does not get it.
- Host check on the new base: `tools/asahi/clpc-gpu-demand-tests.py` passes (52 PASS lines,
  negative controls included).

## Checks

- Combined patch: the 15 files concatenated into linux-j714s-27.2.patch apply to the 03e250c8
  GitHub tarball with `patch -Np1 -F0` (no fuzz). All 17 touched files match the git tree.
- DTBs: all 11 apple/t6050-*.dtb built at HEAD (defconfig, LLVM=1, host dtc, O=/tmp/r29-o), with
  no dtc warnings.
- Old vs new DTBs: J714s, J714c and J716s built from the old series (scratch worktree /tmp/r29-base
  at r29-old) and from the new one. Both were also built at plain b32acf0b and 03e250c8, so the
  effect of the series can be compared on each base (properties flattened, phandle references
  resolved to paths where the property is a known reference).
  - J714s: the series' effect is the same on both bases, except that camera-indicator-surface and
    camera-indicator now come from upstream, and `apple,cpu-busy-floor` is new. The other
    differences are phandle renumbering.
  - J714c and J714s, old vs new: the same upstream-caused changes on both boards. Besides
    renumbering, the J714s-only differences are `apple,cpu-busy-floor` and the SPMI node path
    (the Max's soc-max layout).
  - J716s: the series' effect is the same on both bases (phandle renumbering only).
- C objects: aurora_defconfig + COMPILE_TEST, DRM_APPLE=m, APPLE_SOC_SLEEP, APPLE_CLPC,
  APPLE_CENTAURI_T6050(_WIFI); RUST off; LLVM=1 (clang 23.1.5).
  - Built: drivers/gpu/drm/apple/ (67 objects), drivers/soc/apple/sleep.o and clpc.o,
    drivers/net/wireless/apple/centauri/t6050/.
  - Result: no errors or warnings at the default W level.
  - The first compile caught a missing parenthesis in the 0006 port; it was fixed before
    format-patch.
- Config: `make olddefconfig` of the recipe's config on 03e250c8 adds only new upstream symbols at
  their defaults (APPLE_ADT_SYSFS, APPLE_J613_DISPLAY_SYNC, APPLE_MCC_BOOT_DMA, APPLE_PANEL_NOTCH,
  APPLE_PMGR_PSD, APPLE_SEP_HDCP_INTERFACE, ARM64_TPIDRRO_CPU, DRM_APPLE_CEC; off: DRM_XE,
  DRM_APPLE_DCP_T8152, HID_APPLE_MTP_KIWI, I2C_DP855, SENSORS_APPLE_AON_PTD, USB_BILLBOARD).
  None is needed by the J714s: I2C_DP855 is used only by the K114/K116 DT. validate-config.py
  passes. config and j714s-required.config are unchanged.
- KUnit: not run.
- Package: see the v272-29 build below.

## Unsure

- **New 0003 against upstream's t6050-atc3-hdmi.dtsi (529fabddbcf6).** The two descriptions of the
  same port differ:
  - Upstream: dcpext0 as a hybrid pipeline, crossbar index 0, PHY core window 0x2d000, PHY and
    crossbar left disabled for the boot loader to enable.
  - Ours: dcpext3, crossbar index 6, core window 0x2c400, both enabled.
  - The T6050 dp-phy driver needs at least 0x2c400 for a non-combo PHY (atc-t6050-dp.c, unchanged
    since its first commit).
  - Moving the J714s to the shared file needs hardware tests and a matching Aura hand-off.
- **New 0005 in s2idle**. The s2idle reinit now runs on every apple,t6050-dcpext with a fixed PHY
  and an HDMI HPD GPIO. That now includes the K114 HDMI port on dcpext0 (upstream's new file), not
  only the J714s. It is the same crossbar block, but untested there.
- **New 0004 next to #3667.** Our local flip completion and upstream's held unplug both act during
  the converter's HPD blink, and both are active on the J714s HDMI port. Untested together on
  hardware.
- **New 0006**: built, not run. The open-network branch and the TKIP group check have not been
  tried together on hardware.
- **New 0012**: a verbatim copy of v272-28's file. Upstream's own J714c now describes ATC0 through
  t6050-atc0-enable.dtsi with K114c values (and an atcphy0 alias); ours keeps the J714s's
  t6050-j714s-left-back.dtsi. The same caveats as in REBASE-v272-28.md still apply (the SMC
  soc-die limits come from the J714s ADT).
- **New 0014-0015 (#4286)**: see the #4286 section. On the J714s, CPU memcpy now runs at DCS 6
  instead of 5, and concurrent GPU and ANE work lifts fabric to 3. Power and thermal effects on
  this machine are not measured here.
- Carried over from v272-28 and still open: 0006 (now 0005) PHY reasoning after #3591; the AVE
  question is gone (old 0004 was dropped at v272-28).
- Tooling note: rerere is enabled in ~/m5/work/linux. It reused v272-28's resolution for 0003's
  j714s.dts conflict (checked: the same order as the v272-28 tree).

## Re-pin on adfbed8f (2026-12-06)

- Old base: 03e250c8 + the 15 patches above (tag r29a, eb69ac0a1f95)
- New base: main adfbed8fafe058d3e4fd9a11f95ab2f98e9c76d3 (1680 commits later)
- Series: 0001..0011, written with `git format-patch adfbed8f`. rerere was off for this pass.

| First pin | Decision | New | Evidence |
| --- | --- | --- | --- |
| 0001 adaptive sync param name | (c) ported clean | 0001 | Upstream still sends a bare `15` at both fw27 sites |
| 0002 fw 27.3 full IOMFB table | (c) ported clean, see Unsure | 0002 | No upstream change to the 27.3 table or swap. New upstream opaque-X code (fa3415c1ea3b) sends A352 0x4f only where the build's table names A352. Upstream's 27.3 table does not; ours does |
| 0003 J714s HDMI DT | (c) ported, context only | 0003 | The include now sits after &aop_audio, before upstream's new &aop_accel and Stockholm NFC nodes. The camera indicator moved into t6050-isp.dtsi (8a55a4873924). t6050-atc3-hdmi.dtsi now takes the engine and crossbar state from the board (d6990964e103, the J716s on dcpext1). The J714s still does not include it |
| 0004 HDMI: complete flips locally while connecting | (c) ported clean, see Unsure | 0004 | Upstream extended the held-unplug path again (1ec5949923ba: standby displays, plus accd656c6400, 31d7899c9807, e5d091ebc881). It still holds unplug reports and does not complete swallowed presents |
| 0005 HDMI: set the output up again after sleep | (c) ported clean | 0005 | dcp_platform_resume() is still `external_native` only upstream. The new T6050 runtime idle-off (7bf81725acc2) skips DCPs with a fixed PHY or an HDMI HPD GPIO, so dcpext3 is not idled |
| 0006 centauri WPA/WPA2 mixed (TKIP group) | (c) ported, adapted | 0006 | Upstream reworked wifi_connect(): refusals go through validate_done (roam teardown, dev may be NULL; 57426dbd0bb9). The group check takes the new form, and the SAE-with-TKIP refusal now uses the same exit. Still no TKIP upstream. "[r29 port: ...]" line extended |
| 0007 J716s front camera | (c) ported, context only | 0007 | The &isp0 override is appended after upstream's new J716s tail. t6050-isp.dtsi gained apple,center-stage and the camera indicator; the isp0 reg and reg-names are unchanged |
| 0008 J716s jack, mics, AOP; speakers held off | (b) superseded, see Unsure | - | Upstream 29b2af51f442 brings up J716s audio as on the J716c: jack, mics, AOP and the six amps with a speaker dai-link. apple,j716-macaudio maps to macaudio_j716_cfg, which has spk_v2_only: speakers only behind the v2 Speaker Protection lease |
| 0009 J714c SEP and Touch ID | (a) upstream | - | dbbdb58d3148 includes the shared t6050-touchid.dtsi with the same j714c factory files and frees AP pin 138 |
| 0010 J714c GPU + panel hand-off | (c) ported clean | 0008 | Not upstream |
| 0011 J714c jack, mics, AOP; speakers held off | (c) ported, context only | 0009 | Our pinctrl_ap ranges replace upstream's Touch ID split. They also free 134, 138 and 139 |
| 0012 J714c described as the J714s | (c) regenerated, adapted | 0010 | The first pin's file plus the J714s's upstream changes since 03e250c8: shared kbd-backlight and magsafe dtsi; the ANE now in t6050-peripherals.dtsi, so t6050-j714s-ane.dtsi is gone; the camera indicator in t6050-isp.dtsi; the aop_accel label. Not taken: the J714s busy CPU floor (measured on the J714s) and the Stockholm NFC node (not in upstream J714c). "[r29 port: ...]" line replaced |
| 0013 J714s LSTX pin back | (c) ported clean | 0011 | Not upstream |
| 0014-0015 #4286 | (a) upstream | - | 9e8fe6433743 and 46232f7d211f are on main (merge 9747d281ca7d). The J714s DTB has `apple,cpu-busy-floor = <6 2>` from upstream |

Totals: 15 -> 11. Dropped: 0008 (superseded), and 0009, 0014 and 0015 (upstream).

### Checks (re-pin)

- Combined patch: applies to the adfbed8f GitHub tarball with `patch -Np1 -F0`. All 15 touched
  files match the git tree.
- DTBs: all 11 t6050 DTBs build at HEAD with no dtc warnings.
- Series effect, compared with the first pin (flattened DTBs, as above):
  - J714s: the same, minus the busy CPU floor, which now comes from upstream.
  - J716s: only the &isp0 override remains.
  - J714c: ANE, Touch ID and the camera indicator are now upstream on the J714c too. The rest
    of the effect is unchanged.
  - Every remaining difference is phandle renumbering.
- C objects: drivers/gpu/drm/apple/ (69 objects) and centauri t6050, aurora_defconfig +
  COMPILE_TEST, RUST off, LLVM=1. No errors or warnings.
- Config: olddefconfig adds one more new symbol at its default (APPLE_TOUCHID_BUSY=y). DRM_ACCEL_ANE
  and NFC_APPLE_STOCKHOLM are already m. validate-config.py passes. config and
  j714s-required.config are unchanged.

### Unsure (re-pin)

- **0008 dropped**: v272-28/29 kept the J716s speakers off in the DT. Upstream now describes the
  speaker link, and the speakers are gated only by macaudio's v2 Speaker Protection lease. The J716s
  is not the J714s, and this package's speakersafetyd hold is the J714s's.
- **New 0002**: with our full 27.3 table, a firmware 27.3 panel whose primary blends X as alpha
  (xrgb_x_alpha) now gets the A352 0x4f opaque-X property. Upstream measured 0x4f as the right id
  on 27.3 (K114c, linux#1878). The flag is set for the T8142 and T6041 alpha-only primaries, so it is
  likely inert on the J716s; not checked.
- New 0003-0005: as in the first pin. Upstream's held-unplug path now also covers displays in
  standby, beside 0004's local flip completion. Untested together.
