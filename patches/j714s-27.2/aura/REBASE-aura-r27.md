# Aura r27: the J714s 27.2 series onto aura a50b4a4c (v1.0.0b21.3): empty

Old base faaeed17ca249a81b1a377b64afef770c19c7b6b (r26, tag v1.0.0b20, 2 patches). New base
a50b4a4c0409af57336935e3d7b46594c9d276a1, tag v1.0.0b21.3, "Merge pull request #894 from
aurora-silicon/backport/b21.3-272-gpu-handoff". It is the commit aurora-silicon/alarm-aurora main
ed6d74c ("packages: update Aura Stage 2 to b21.3 ...", #766, Ryan Murray) pins in
packages/aura/PKGBUILD as 1.0.0b21.r20261217-2. The rtb1 commit before it (3739ed8, #761) pinned
b21.2, f05476d78a58. 199 commits newer than faaeed17, 119 of them non-merge.

a50b4a4c is on release/v1.0.0b21.x, not on main. Main has moved on to 1.0.0b22 (ee06b328, VERSION
bump, 2026-12-16; tag v1.0.0b22). b21.1 (500e5111), b21.2 (f05476d7) and b21.3 are backports.
- b21.1 brings packed ESP Stage 2 logs and a J514C change.
- b21.2 brings the T6050 GPU handoff from the ADT (#874), apple,gpu-handoff-version (#875), #879
  and a T8152 S2R fix.
- b21.3 brings G13/G14/G15 27.2 GPU handoffs (#831-#844, #808). Nothing in it touches the T6050:
  `git diff f05476d7 a50b4a4c -- src/kboot_gpu.c` has no 6050 line.

New series: empty. The recipe applies no patch; aura-j714s-27.2.patch, 0001 and 0002 are removed.

## Per old patch

Neither patch is ported: the table both of them added rows to no longer exists.

- 0001 the M5 Max 27.3 GPU digest, aura #172 (TripleU, co-author joshuaswarren): DROPPED,
  SUPERSEDED UPSTREAM.
  - #874 (f5a01ed2 on the b21.x branch, 8cda9656 on main, Ryan Murray) removes the T6050 G17S/G17D
    build[] digest table and aura_sha256 from the handoff.
  - t6050_gpu_check() now derives fw-text and fw-data from the ADT's /arm-io/gfx-asc and gfx1-asc
    segment-ranges. It checks alignment, contiguity and that the six ranges do not overlap.
  - It enables what the GPU node's power-domains and mboxes phandles name, then the GPU. A GPU that
    is apple,agx-g17s or apple,agx-t6050 is admitted with no SHA-256 allowlist. Linux's fwid
    remains the only firmware identity check.
  - `git am -3` conflicted on the whole struct. There is no row to add.
- 0002 the M5 Max (J714c) G17C 27.2 GPU build 26B123 (XY55bqg6iAw8ttP): DROPPED, SUPERSEDED
  UPSTREAM by the same #874. r26 said to drop both rows at the first re-pin after v272-30. That is
  moot now.
  - With v272-30 the J714c's GPU is "apple,agx-g17c", "apple,agx-g17s", so it takes #281's G17C fill
    as before.
  - A tree that names only apple,agx-g17s goes through #874 and needs no digest.

## Upstream changes since faaeed17 that touch the T6050 / J714s

Authors are the commit authors, not the merge committers. "No change" means no change with
v272-30's t6050-j714s.dtb (checked in ush:~/m5/work/a27/k30pkg, from repo-aarch64's
linux-aurora v272-30 package) unless it says otherwise.

GPU
- #874 f5a01ed2 (Ryan Murray): ADT-derived G17S/G17D handoff, see above. **BEHAVIOUR CHANGE (the
  check, not the result).**
  - Aura no longer hashes fw-text.
  - fw-text's size is the ADT's GFX + GFX1 __TEXT sizes, no longer the build's 0xa4000.
  - fw-data's is the ADT's GFX __DATA through GFX1 __DATA_SHARED_RO, where it was a fixed 0x184000.
    On a sane 26B123 ADT these should be the same numbers.
  - The ADT side is strict: GFX __TEXT must end where GFX1 __TEXT starts, and __DATA, SRO, GFX1
    __DATA and GFX1 SRO must each start where the one before ends. Any gap means "refused at check 0"
    and the GPU stays off.
  - Checked against the only J714s ADT at hand: the macOS 27.3 ioreg of 2026-11-08
    (ush:~/m5-private/postupdate-27.3-20261108/04-j714s-full-27.3.txt). There, gfx-asc and gfx1-asc
    segment-ranges, gfx-data-base and gfx1-data-shared-ro-base/-size pass all seven checks, all
    16 KiB aligned. They give fw-text 0x10001028000+0xa4000 and fw-data 0x10002520000+0x184000,
    the old build's numbers. That ADT is 27.3, not the 27.2 stub's. 26B123 and 26C5035r shared the
    0xa4000 TEXT in the old table.
  - Indirect evidence: alarm-aurora ed6d74c credits b21.3 on a K114s, also a T6050 G17S.
  - Nodes it enables, from simulating its walk on v272-30's DTB (ush:~/m5/work/a27/tools/gpu_deps.py):
    - it resolves 6 dependencies: power-controller@100, @0 and @110 under power-management@2300e80000,
      pmp-report@284240000/report@f (already okay), mailbox@2302600000 and mailbox@2302e00000;
    - it enables the disabled parent power-management@2300e80000 first;
    - this is the same set aurora26 enabled from its fixed path list, and the GPU is still last.
  - All six /reserved-memory nodes exist. 6 of the 16 dependency slots are used.
  - New log line: "FDT: GPU: T6050 enabled, fw-text A+S, fw-data A+S" replaces "T6050 G17S 26B123
    enabled". A refusal is now "T6050 handoff refused at check N (0 ADT, 1 DT)".
  - apple,firmware-version is still written. The operating points (#534) are unchanged, but
    perf-state-table-count may now be 1..8 instead of exactly 2.
- #875 f768dc13 (Ryan Murray): apple,gpu-handoff-version beside the per-SoC properties. G15,
  T6040 and T6041 only, not dt_set_gpu_t6050(). No change.
- #879 3584e8a6 (Ryan): %#llx in that log line. Log only.
- #810 6bd5572f, f6d00ae2, 75626264 (Ryan, Ryan Murray): tools/fwabi checks of the GPU rows.
  Tooling only.

Boot arguments
- #453 ab6c1339 (Ryan Murray): aura no longer appends " idle=nop arm64.nowfxt" to /chosen/bootargs.
  **BEHAVIOUR CHANGE ON THE J714s.** The T6050 was not on the exempt list, so aurora26 added both.
  The kernel now handles WFI and WFxT itself by MIDR on M4 and later. v272-30's Image has "Apple:
  idling in WFI, ignoring idle=nop" (strings in the packaged vmlinuz). /proc/cmdline loses the two
  words. Any Limine fallback kernel older than the 2026-11-10 WFxT change would now run without
  arm64.nowfxt (see Open doubts).

Display / HDMI
- #796 fea190c9 (Vlad Tulitu): walk the HDMI fixed route of a hybrid engine (hdmi-hpd-gpios and
  typec-routes). It is written for upstream's J714s dcpext0 HDMI description, which the kernel
  reverted (#5543). Our HDMI is dcpext3 (dcp@306e00000, linux 0003): hdmi-hpd-gpios, no
  typec-routes in the built DTB. So it keeps #674's whole-route walk and the new fixed walk is never
  taken. No change.
- #471 d753e357 (Ryan Murray): an external DCP is handed over only if its firmware segments and its
  DARTs' pt-region-<sid> lie outside the OS's RAM. **NEW REFUSAL PATH on the J714s** for dcpext3
  (HDMI) and the USB-C engines. Expected to pass, since iBoot puts them in carveouts. If it does
  not, the log says "dcpextN: its memory is not outside the OS's RAM" or
  "...: pt-region-23 is missing, does not hold l1-tt-23 or lies in the OS's RAM", and that engine
  stays with iBoot.
- #748 4c41805a (Ryan): pins the 27.2.1 (26B131) and K114/K116 26B8132 DCP images. The J714s stub
  is 26B123. No change, unless the stub is ever moved to 27.2.1.
- 03fae91c, de732416 (vlad), 8d1ac3a0 (Ryan Murray), reverted by a8d9afa3 (DjDeveloperr): the
  SDR brightness ceiling. Net diff faaeed17..a50b4a4c: no line about nits or the override. No
  change.
- b1a41fed, 234e47d9 (Ryan Murray): withdraw dcpext readiness when its nub is missing, and a
  dcpext-only path for ADTs without dcp/disp0. The J714s has both nubs and a panel. No change.
- c9eb2dc5, 3fc26dbc (Ryan Murray), 246fe5b2: only where aura drives a DCP itself. Not our path.

/chosen names
- #708 ac704b98, ac01db9d (Ryan Murray): every /chosen name aura writes becomes aurora,*, and
  kboot_legacy.c adds the old asahi,* name beside each one until 2027-02-28. The aliases cover 13
  properties, the t6030-/t6031-/t6034-/t6041-/t6050-/t8122-/j613-/j615-/j713- families and 7 nodes.
  Among them are asahi,efi-system-partition, asahi,speaker-id and asahi,show-notch, which our
  tools read. aurora,s2r-mailbox was already aurora,* at faaeed17.
  - The /chosen speaker-safety profile becomes aurora-speaker-safety, with aurora,adt-speaker-safety
    and aurora,* properties. It has no legacy node. Nothing of ours reads it: there is no
    "speaker-safety" string in v272-30's Image or in any of its 1757 modules, nor in our recipes. speakerguardd (c7c47c81 and 2285f4a4) reads
    /chosen/aurora,speaker-id first and asahi,speaker-id as a fallback, and gets both now.
  - Stage 2 takes the old Stage 1's "chosen.asahi,..." lines and "m1n1.config-lost=1".
  - Expected: no change for our readers. /chosen gets both names.

Storage / PCIe / ADT
- #361 f0b98ccb (Ryan Murray): pcie_t6050 tries every GP port the ADT has a bridge for, and a stop
  in one port is local. Port 2 was required only if present, and the J714s has no port 2. Port 0
  (the N1) is sequenced as before. The log line gains "class 0x...". No change.
- #736 ffd7c271 (Espen Trydal): a port of a managed radio host whose DART has no
  apple,managed-sids is left to the OS. Expected no change (radio port only), not checked
  against the J714s DT.
- #806 a3f0e054 (Ryan Murray): ESP Stage 2 refuses to publish an empty ADT register window (the old
  reg stays). #767 c5f1ba11 and 874c6291, c35b05c1 (Jian Chao Man): ADT range checks, exclusive
  window ends, and cached subtree offsets. All chips. Expected no change.
- #714 cf758530 (Kyle Dahl): the nvram alias follows the boot NOR controller the ADT names. All
  chips. Expected no change on the J714s (one controller).
- #768 3627de1d (Jian Chao Man): the payload checks the root compatible before ranking a device
  tree. It matters because boot-ctxr.bin carries 46 trees. Expected: t6050-j714s still chosen.
- #803 5c67e9e9, 304e0593, c4fa6c0f (Jian Chao Man): cache and barrier fixes, batched MMU
  updates. All chips.

Sleep / CTXR
- #797 e22f3164 (Marcelo Alcantara): ctxr_range() also checks the ACC_CTXR_*_CTL_EL2 policy bits.
  A window whose CTL has only the lock bits counts as unarmed. It was written for a raw T8140 boot.
  Our Mach-O Stage 1 arms CTXR_D with policy bits, so the J714s should still read as confined, and
  #671 should still keep aurora,s2r-mailbox.
  - If that guess is wrong, a confined J714s is treated as unconfined. A secondary is then probed
    outside the window, and on a T6050 that hangs instead of faulting. Or the OS start is refused
    with "CTXR exec: the secondary CPUs can only run code in a window, and there is none for the OS:
    ... Not starting the OS."
  - So "Linux starts under the trial" is the first boot-test item. The K114s credit above is
    indirect evidence that it does on a T6050.
- Hibernation: no hib line changed in src/kboot.c. hib_chip_supported() is still T6040/T8142
  only, and only a T6040 test changed (#797). No change: the J714s still logs "hib: fixed layout
  refused: ..." once. That string is still in m1n1.bin.

Size, Stage 1, build
- #853 9febd5f5, e0433e3a, 0d52833e (Ryan Murray): PACK_LOGS is on by default for ESP_STAGE2.
  It packs the debug_printf literals, and the caller decodes them, so the console text is
  unchanged. kboot/sptm_virt files and the whole ESP Stage 2 build at -Oz. Consequence for us:
  grepping m1n1.bin for log strings no longer works (see Build).
- #709 e4f03bf3 (NotASithLord): SECONDARY_STACKS 32 -> 36 for the 36-core M5 Ultra. Stage 2 .bss
  grows 256 KiB. The raw ESP Stage 2 contains its .bss, because .stack follows it as PROGBITS, so
  the file grows too.
- #802 4c83b6e7, #804 292f8dbf (Ryan Murray): Stage 1 drops kboot, the HV and the Linux-only
  handoff. It only loads a Stage 2. STAGE1_DISPLAY is on by default. Our packaged Stage 1 shrinks
  from 1474560 to 770048 bytes. It is not enrolled by updates (see Stage 1).
- #710 21e72729, 698ae1db (Ryan Murray): Stage 2 reads the loader lines a Stage 1 appends after
  signed payloads. Secure boot only.
- Not T6050: T8152 (#738, #752, 15e82448, 6ea87e32, ff63d86d, b655f7bc, 257be7d5, e6fcc264);
  T8140 (3010f2b4, 6c1dd06d, f7630cd4, #800, #801, c12cc74b); T6040, T6041, T6030, T6034, J575
  display rows; G13/G14/G15 27.2 GPU (#808, #831-#844); ISP T6000/T6020/T8140 (#433); J514C
  (79f83735); T8103 ATC split; esp-macos and hv tooling.

Kernel pairing: alarm-aurora's 1.0.0b21 PKGBUILD still sets _monitor_free=1 and depends on
aurora-ctxr-execmem, the same as at faaeed17. src/ctxr_exec.c exists at both commits, so nothing new
is asked of the kernel beyond ab6c1339's WFI/WFxT handling, which v272-30 has.

## Stage 1

No re-enrol needed for package updates. Nothing enrolls Stage 1.
- The ESP Stage 2 still starts with "AURALOAD" version 1 at 0x808, flags 7. Only the footprint
  differs: 0x3e4000 against 0x3b0000 in aurora26.
- start.S, aura.ld, aura-raw.ld, fill_stage1_config.py and macho_boot_object.py are unchanged since
  faaeed17. The enrolled Stage 1 (22b71758 era) reads the header as before.

The packaged Stage 1 is a different program now (#802: no kboot), at half the size:

    aura-raw.bin     1474560 -> 770048   footprint 0x168000 -> 0xbc000
    aura.macho       1310720 -> 786432
    aura-boot.macho  1589248 -> 884736

An image built from this package enrolls it on a fresh install. That needs its own fresh-install test
before any image ships it. check() passed: it fills the Stage 1, pads it with --execute-window, and
checks MH_FILESET and the > 128 MiB size. alarm-aurora no longer builds Stage 1 from source. It
vendors the signed v1.0.0b21 release binaries (stage1 commit 4dbe902b). Ours is built from
a50b4a4c with the Omarchy logo, so it will not match their digests.

## Build

The r26 tree and package dirs (ush:~/m5/work/aura-r26, a26) are gone, so the build scripts were
rewritten from the r26 notes: ush:~/m5/work/a27/build.sh and build-in.sh.
- docker archlinux:base-devel (x86_64 cross-build), makepkg as user b, CARCH=aarch64 --ignorearch.
- Rust 1.99.0. That is still the pin in aura's stage1-size CI; alarm-aurora itself now uses stable.
- The same flags as r26: RELEASE=1 CHAINLOADING=1 USE_CLANG=1, Omarchy logo; then ESP_STAGE2=1,
  where PACK_LOGS=1 is now the default.
- New in the recipe: AURA_VERSION_TAG=1.0.0b21.3, after checking that tag v1.0.0b21.3 is _commit,
  as alarm-aurora does. Without it, VERSION says 1.0.0b21 on the branch and the tag would be
  1.0.0b21-N-ga50b4a4c.
- sha256sums regenerated with makepkg -g. The built PKGBUILD equals the one in this repo.
- check() passed.

Host tests in throwaway containers on a50b4a4c (ush:~/m5/work/a27/hosttest), 288 passed in total:
- 187 passed: test_t6050_g17s_fill, test_t6050_g17c_fill, test_t6050_hybrid_hdmi_route,
  test_t6050_mcc_handoff, test_chainload_run_base, test_chainload_macho, test_t6050_tree_shape,
  test_t6050_handoff_bounds, test_t6050_atc_dp_phy, test_s2r_mailbox_gate,
  test_pcie_t6050_link_speed, test_t6050_atc0_debug and tests/test_pack_logs.
- 101 passed: test_dptx_phy_t6050 and test_t6041_display_handoff, which runs t6050_display_host.c.
  The first container had no rustc, and those 7 test_dptx_phy_t6050 tests failed there.
- run-kboot-legacy.sh: kboot_legacy_host PASS (11 aliases).

Recipe: installer/recipes/m1n1-aurora-j714s/PKGBUILD (_commit a50b4a4c, pkgver 1.6.1.aurora27.v272,
pkgrel 1).
Package: ush:~/m5/work/a27/out/m1n1-aurora-1.6.1.aurora27.v272-1-aarch64.pkg.tar.zst
- sha256 83c26ac189a98d0960a17dfb70dfbe7cc00ceef6f1b57a16b0e2bc423f8bf5c2, 1258382 bytes
- usr/lib/asahi-boot/m1n1.bin (ESP Stage 2): ad0be9bc18a22494f2dc0289d5dca9a5d891b705fd524cd37beae85e9e7ce2f4
- Stage 1 aura-raw.bin: 126559ac7d8dbbffbbb114d5c9eedf68650f1a55ab02d93e1c7941ae454a15eb
- Stage 1 aura.macho: 94cb8cf82f659c029195c1ffe2b4f89d8732366345187fc62991326c2ca079c1
- Stage 1 aura-boot.macho: 5f6f11fb38ea18eaadbef89883e824a1a205657bcfaa133e52bcb6a529b2921a
- File list identical to aurora26's.

Verified in the ESP Stage 2:
- "chosen.aurora,aura-stage1-version=1.0.0b21.3" and "##aura_ver##1.0.0b21.3"; AURALOAD once;
  no "idle=nop" or "nowfxt".
- Log formats are packed, so they cannot be grepped in m1n1.bin. They were checked in the
  preprocessed sources the build packed (sb/aura/build/*.i): "T6050 enabled, fw-text ...",
  "T6050 operating points: ...", "T6050 MCC: enabled (...)", "dcpext%d handed off: ...".

Sizes (bytes), aurora26 (repo-aarch64's package, sha256 4207733f..., as in r26) -> aurora27:

    ESP Stage 2 m1n1.bin    3866624 -> 4079616  (+212992, 208 KiB; mostly #709's .bss, which the
                                                 raw file carries)
    Stage 1 aura-raw.bin    1474560 ->  770048  (-704512)
    Stage 1 aura.macho      1310720 ->  786432  (-524288)
    Stage 1 aura-boot.macho 1589248 ->  884736  (-704512)
    package                 3077512 -> 1258382

m1n1/boot.bin and boot-ctxr.bin each grow by the Stage 2's 212992 bytes. The ESP has about 100 MB
free, so it has room.

**The total is over the 11 MB loader limit: aurora27 cannot be installed under the policy as it
stands.**

boot-ctxr.bin is what asahi-scripts' update-m1n1 writes: m1n1.bin, every t6*/t81* tree, gzip -nc
u-boot-nodtb.bin, then the config lines. To check the method, release 10 was rebuilt from aurora24
(release 11's candidate set), v272-19's 46 trees and uboot-aurora 2026.07.aurora6.j714s3: 10389155
bytes plus 17 bytes of config, which is exactly the recorded 10389172. The same on ush with v272-30's
46 trees (6631591 B, 639661 more than v272-19's) and the same U-Boot (333993 B gzipped):

    aurora26 + v272-30 (release 12, booted on our J714s)  10832208 + 17 = 10832225 B
    aurora27 + v272-30                                    11045200 + 17 = 11045217 B

That is 45217 B over the 11,000,000 B the docs give as the Stage 1 loader limit. It is under
11 MiB (11534336) and under the 11.5 MB boot.bin known to boot (13.6 MB was refused: "overlaps live
Stage 1 heap"). Both are over bmboot-wdt.sh's 10 MiB, which only matters for RAM tests.
- Most of the growth since release 10 is the trees: v272-30 added 640 KB. Aura adds 213 KB, nearly
  all of it #709's four extra 64 KiB secondary stacks, which the raw image carries as zeros.
- r26's estimate of 10192564 B did not count the trees.
- Options, none applied here:
  - drop trees from linux-aurora-j714s's _trees list (another agent has uncommitted changes in
    that recipe);
  - or measure and write down a higher limit for the enrolled Stage 1.
  - Building Stage 2 with PACK_LOGS=0 would make it bigger, not smaller.

## What the boot test checks

Not before the size question above is settled. Then try it as an aura-try trial first. Before
installing, read the size of /boot/efi/m1n1/boot-ctxr.bin; 10832225 B is expected with aurora26. Dump /sys/firmware/fdt on the aurora26 boot and
on the trial boot and diff them as dts. That diff covers most of this list.
- Linux starts under the trial (#797). There is no "CTXR exec: the secondary CPUs can only run code in
  a window" screen. "CTXR exec: CTXR_D is armed at [...]: secondaries are confined at EL2" appears,
  and all 15 cores are online.
- GPU (#874): "FDT: GPU: T6050 enabled, fw-text 0x...+0xa4000, fw-data 0x...+0x184000". No "T6050
  handoff refused at check". The six /reserved-memory GPU nodes have the same reg as on aurora26.
  power-management@2300e80000, power-controller@0/@100/@110 and both GPU mailboxes are okay, as
  before. The asahi DRM driver logs that it admitted 26B123. Desktop and Vulkan work, and "T6050
  operating points" are filled.
- Boot arguments (#453): /proc/cmdline no longer has idle=nop or arm64.nowfxt. dmesg has "Apple:
  idling in WFI". /proc/cpuinfo has no wfxt. 15/15 cores online. Idle power is as on aurora26.
  Each Limine fallback kernel still installed gets the same check.
- HDMI: dcpext3 handed off, with no "its memory is not outside the OS's RAM" and no "pt-region"
  line (#471). The same goes for the USB-C dcpext lines. Hotplug an HDMI monitor, and a USB-C
  display if one is at hand.
- /chosen (#708): both aurora,* and asahi,* names are there: efi-system-partition, speaker-id,
  show-notch, the t6050-* properties. /chosen/aurora-speaker-safety replaces asahi-speaker-safety.
  speakerguardd finds the speaker id. The speaker self-check passes.
- Sleep (#671/#797): /chosen/aurora,s2r-mailbox present, no "FDT: no S2R mailbox" line. One s2idle
  cycle and wake.
- Stage 2 version: /chosen/aurora,aura-stage2-version (and asahi,m1n1-stage2-version) say
  1.0.0b21.3.
- PCIe (#361): Wi-Fi up. "pcie-t6050: port 0 endpoint ... class 0x028000" or similar. No "refusing
  T6050 handoff".
- Device tree choice (#768): the J714s tree picked (compatible apple,j714s).
- MCC/SLC, camera, panel hand-off, Touch ID, keyboard backlight: as on aurora26.
- Not a package-update test: the new Stage 1 (#802). It needs a fresh-install test of an image built
  with this package.

## Open doubts

- Size: boot-ctxr.bin would be 11045217 B, over the 11 MB policy (see Build). It assumes release
  12 still has uboot-aurora j714s3; release 12 did not change it.
- fw-text and fw-data now come from the ADT. They were checked against the J714s's 27.3 ioreg (0xa4000
  and 0x184000, all checks pass), not against the 27.2 stub's ADT.
- #797's policy-bit test has not been run on a J714s.
- Limine fallback kernels: ab6c1339 drops nowfxt for every kernel aura starts. A fallback older than
  the 2026-11-10 WFxT change would lose it.
- b21.x is a maintenance branch. The next upstream pin will likely be b22 from main, a bigger jump.
