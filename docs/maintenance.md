# Repo maintenance

Pull requests and issues on this repo: what came in, what we did, where it stands. Newest first.

## 2026-12-23: #46, stale GPU drivers

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| #46 Vulkan doesn't load after `omarchy update` | merlinkraemer, confirmed by Janso123 | `[omarchy-m5]` sits above `[omarchy]`, so its byte copy of omacom's edge Mesa (`27.0.0_devel.20261211`) won over `20261220`. The copy's `libvulkan_asahi.so` needs `libdisplay-info.so.3`; edge ships libdisplay-info 0.4.0 (`.so.4`), rc and stable still 0.3.0. Newer copies would break stable and rc instead, so we stop serving both packages and each channel uses its own set | fixed in `enable` and docs; retire the two files with publish-repo (below) |
| Retire | this repo | publish-repo with an empty `candidate` and `retire` set to `mesa-aurora-1.27.0.0_devel.20261211.242281.b55088aa4ee-2-aarch64.pkg.tar.zst vulkan-aurora-1.27.0.0_devel.20261211.242281.b55088aa4ee-2-aarch64.pkg.tar.zst`. Dry run first, then for real | to do |
| Why pacman and update-check missed it | this repo | The packages depend on `libdisplay-info` without a version, and update-check only looked at pacman's exit code. It now runs `ldd` over our packages, the GPU drivers, Hyprland and greetd after the upgrade, and fails on a missing library | in update-check |

## 2026-12-19: release 13

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| Kernel v272-31 (rtb-1 head e5ad5200, 8 patches) | upstream aurora-silicon/linux (pinned by alarm-aurora ed6d74c as linux-aurora 71) | Rebased v272-30's 9 patches: 8 ported, the J714c jack patch dropped as superseded by upstream #5635. J714s audio DT identical. New on the J714s: qspi `spi@505118000` with the nvram partition (#6548), read-only unless root enables writes; kept as upstream ships it. Notes: `patches/j714s-27.2/linux/REBASE-v272-31.md` | published 2026-12-19 |
| Kernel package installs only `t6050-*.dtb` | this repo | update-m1n1 appends every installed tree to Aura's Stage 2 in `boot-ctxr.bin`. With all 46 trees v272-31 plus aurora27 came to 11.61 MB, over the loader's limit (11.5 MB boots, 13.6 MB was refused). With the 11 T6050 trees: 6.58 MB on our J714s. The image builder's `device_trees` policy (installer/patches-j714s-r2/0016 and the image profile) still lists other trees and must shrink to T6050 before image 12/13 | published 2026-12-19; image policy open |
| m1n1-aurora aurora27 (aura b21.3 a50b4a4c, no patches) | upstream aurora-silicon/aura (alarm-aurora ed6d74c) | Both our patches dropped: #874 (Ryan Murray) replaces the T6050 GPU digest table with checks on the ADT's own segment ranges. #453 drops Aura's `idle=nop arm64.nowfxt`; our Limine entries still carry both. Notes: `patches/j714s-27.2/aura/REBASE-aura-r27.md` | published 2026-12-19 |
| speakerguardd-v2 35.1, aurora-speaker-upgrade 50.1, PipeWire 1.6.12-1.6 (patch 1016) | aurora-silicon/speakerguardd 2285f4a4 and alarm-aurora ed6d74c, packaging only | All 21 PipeWire splits rebuilt, since they depend on each other's exact version. The boot-time `not granting: the protect stage was built with no wiring` line also appears on v272-30 and v272-31 on every boot; the next line is `protection ready` and grants follow on play, so it is a startup ordering message, not a failure | published 2026-12-19 |
| omarchy-mac 0.2.14, omarchy-mac-boot 20261213 | omacom | 0.2.14 only adds tiny-dfr (Touch Bar daemon; nothing to drive here). omarchy-mac-boot: UKI rebuild in the same transaction, `rd.luks.options=<uuid>=tries=0`, display-gate modules in the initramfs, earlier vendor firmware, unlock OnFailure, new Plymouth unlock screen, and a 97 boot-ctxr hook. On our J714s the hook ran and `boot-ctxr.bin` still starts with aurora27's Stage 2 and carries the J714s tree. `enable` moves omarchy-mac-boot to RELEASED | released 2026-12-19 |
| Signing in Actions | this repo | ush lost its copy of the repo key on 2026-12-16 (see below). `.github/workflows/publish-repo.yml` signs new packages and the database with the `REPO_SIGNING_KEY` secret, checks every served signature and the published key first, and keeps the newest version of each package in the database. Run 50569262742 published release 13 | in use |
| ush `~/m5` wiped 2026-12-16 (about 11:00 to 11:25) | unknown | Everything user-owned under ush `~/m5` went: the local repo copies, the repo signing key, the installer developer signer, the kernel and Aura trees and build scripts. Root-owned build output survived. The trees and scripts were rebuilt; the keys live on as the GitHub secrets `REPO_SIGNING_KEY` and `INSTALLER_DEV_SIGNING_KEY` | cause unknown |
| Release 13 test | this repo | update-check 49877799517 on image 11: pacman exit 0. Boot on our J714s with the owner, v272-30 kept as the Limine fallback entry (v272-29 UKI moved to `/root/efi-backup-20261219`): unlock with `tries=0` on the command line, speakers (owner heard them), camera LED, lid sleep and wake with the lock screen retrying a wrong PIN, Wi-Fi, Aura b21.3 in DMI, no failed units, no coredumps. The panel runs XRGB8888 (8-bit); nothing in the config has asked for 10-bit, so not a change from release 12 | passed |
| Omarchy Mac Lab speaker checks | omacom/omarchy-maclab | The lab's `audio.speaker-protection`, `audio.speaker-dsp` and `audio.speaker-amps-unlocked` look for speakersafetyd, an `audio_effect.*-convolver` sink and `Speaker volumes unlocked`, so J714s reports on our kernels show gaps while speakerguardd-v2 runs. Reported as [omacom/omarchy-maclab#201](https://github.com/omacom/omarchy-maclab/issues/201) | open |

## 2026-12-12: release 12 (everyone's current work in one update)

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| Kernel v272-30 (main b45f1673, 9 patches) | upstream aurora-silicon/linux (pinned by alarm-aurora as linux-aurora 59) | Rebased v272-29's 11 patches: 7 ported, J714c GPU and panel dropped as superseded by upstream #5632/#5633, J714c board description dropped (upstream #5634), J714c patch reduced to the jack. J714s audio DT identical apart from upstream's LP mic ring (#5137). Notes: `patches/j714s-27.2/linux/REBASE-v272-30.md` | published 2026-12-12; J714c loses SD reader, DP audio and USB-C displays (owner chose upstream's J714c) |
| m1n1-aurora aurora26 (aura 1.0.0b20 faaeed17, 2 patches) | upstream aurora-silicon/aura | Our 26B123 G17S patch dropped (upstream #668); the two M5 Max rows kept. Brings #674 (HDMI fixed route). Notes: `patches/j714s-27.2/aura/REBASE-aura-r26.md` | published 2026-12-12 |
| Mesa/Vulkan b55088aa4ee-2 | omacom edge | glmark2 5428 (a6853: 5421), same validate result, vkcube OK | served by us, published 2026-12-12 |
| speakerguardd-v2 26.1, aurora-speaker-upgrade 42.1 | aurora-silicon/speakerguardd c7c47c81 (alarm-aurora 16919de2d4) | Packaging only | published 2026-12-12 |
| omarchy-mac 0.2.13-5 | omacom | Reviewed: one UKI rebuild, mq-deadline and 8/64 MB dirty limits, new dep aurora-touchid-rearm; nothing touches speakers or Touch ID. `enable` moves it to RELEASED. omarchy-mac-boot stays pinned (its boot-ctxr hook and cmdline changes) | released 2026-12-12 |
| Release 12 test | this repo | update-check 49051325627 on image 11: pacman exit 0. Boot on our J714s with the owner, v272-29 kept as fallback entry: speakers (self-check holds, grant on play, owner heard it), mic, camera LED, Touch ID, OpenGL and Vulkan on b55088, no failed units, no new kernel error lines, idle CPU 98.8%. Lid sleep not exercised (lid ignored on charger) | passed |

## 2026-12-11 to 2026-12-12: v272-29 and the speaker stack

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| Kernel v272-29 (main adfbed8fafe0, 11 patches, 539c286) | this repo; upstream aurora-silicon/linux | Booted on our J714s with the owner: Wi-Fi, desktop, Touch ID, camera and camera dot, lid sleep, ANE node (`/dev/accel/accel0`, probe only), `busy CPU floor: DCS 6, fabric 2`, no other failed units. Speakers: the speakerguardd self-check fails on every run, so the speakers stay at the kernel's floor. The speaker PCM (`hw:AppleJ714,1`, S24_LE, 6 channels) reaches PREPARED but never starts (hw_ptr 0, write EIO). The J714s sound and AOP audio DT nodes are the same as v272-28's apart from new AOP accel/gyro nodes (#4441); unbinding those did not help. Rolled back to v272-28 by reinstalling its package (UKI and m1n1 DTBs), speakers protected again | cause found and fixed, see the next row; published 2026-12-12 |
| Speaker stack: speakerguardd-v2 1.0.0alpha.2-25.1, aurora-speaker-upgrade 0.1-41.1, PipeWire 1.6.12-1.5 | aurora-silicon/speakerguardd b9a33b4c and alarm-aurora 31db547914 (packages speakerguardd-v2, aurora-speaker-upgrade, pipewire patches 1000-1015), unchanged apart from packaging | The v272-29 failure: aurora-silicon/linux #3212 (in v272-29) refuses the next speaker grant after another file writes "Speaker Playback Mux"; our speakerguardd-v2 (pin 04169c44) self-check set the mux with a separate `amixer` call, so its own grant was refused. speakerguardd 6c102ff861 routes the mux on the owner's file. The new pin needs `pipewire-speaker-graph>=3`, so PipeWire is rebuilt from ALARM's 1.6.12 recipe with alarm-aurora's 16 patches (`installer/recipes/pipewire-aurora`). Upstream dropped the legacy gate drop-in; ours puts it back because Omarchy's aurora-audio still pulls in speakersafetyd and speakerguardd 0.1 (they stay off). On our J714s with the owner, on v272-28 and then v272-29: the self-check passes, "protection granted" while a stream plays (login sound and test sounds), the mic records, no failed units. update-check run 49045065827 (image 11, the candidates preinstalled): pacman exit 0. `enable` now serves speakerguardd-v2 and aurora-speaker-upgrade (were pinned); every PipeWire split is in the repo, since they depend on each other's exact version | published to [omarchy-m5] 2026-12-12 with v272-29 (v272-28 retired); v272-28 kept as the Limine fallback on our J714s; watch.sh now watches ALARM's extra/pipewire |

## 2026-11-27 to 2026-11-28: #35 to #37

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| #12: tully-8888's J714s report (v272-27) | tully-8888 | Asked for `CONFIG_USB_UAS=m` and `CONFIG_INPUT_UINPUT=m` (both off in v272-27): on in v272-28. Mesa: omacom edge's a6853addcd0 (Chromium GL fix, aurora-silicon/mesa #1300) was held back by our repo serving e705eca833f; installed on our J714s 2026-11-30, GL 4.6 and Vulkan 1.4 on the GPU, glmark2 8110, vkcube clean, no GPU errors; signed into `repo-aarch64` on ush, e705 moved to `repo-retired`. Chrome VA-API flag: comes from `omarchy-mac-setup-user` (omacom `omarchy-mac` 0.2.3-2, all Apple Silicon, for green frames through libva-v4l2_request-avd), not from us; 2026-12-01 told them how to remove it and to link an upstream M5 change if they open one | Mesa upload waits for a desktop session on it; UAS/uinput ship with v272-28 |
| Kernel v272-28, Aura aurora25, Mesa a6853, firmware j714s16-5 (published 2026-12-02) | this repo; upstream aurora-silicon/linux, aura, mesa | v272-28 on main b32acf0b7844 (16 patches; `patches/j714s-27.2/linux/REBASE-v272-28.md`), Aura on main f6d78b68 (3 patches; `patches/j714s-27.2/aura/REBASE-aura-r25.md`), Mesa a6853addcd0. Firmware j714s16-5: upstream alsa-ucm-conf-aurora 10.aurora4 and avd-fw 0.2.aurora4 now own the J714 UCM files and avd-fw-v5-t2.bin, which stopped `omarchy update` with file conflicts; ours dropped, depends added; upstream laptops/HiFi.conf equals our omarchy-j714/HiFi.conf; aurora-audio 4.1.aurora4 disables the monitor's AppleJ714 PCM 1 node, which sgv2 already disables (sgv2 opens the PCM itself). Booted on our J714s 2026-12-01: no failed units, apple-mcc on 16 planes, GPU voltages from the ADT, desktop on Mesa a6853, Wi-Fi, speakers via sgv2, camera, Touch ID, s2idle 20:50 to 23:17 clean. #3419 merged: our 0009 drops at the next re-pin | Watch the first owner updates; camera indicator not re-checked by eye on v272-28 |
| Kernel v272-27 and aurora-sep 1.17-3 published | this repo; Erik Bourget (#3084), XY55bqg6iAw8ttP (#39), erikwb (#3419 review) | v272-27 is v272-26 plus patch 0012 v3 (deep sleep off on the binned part unless `apple_sleep.deep=1`; every DT CPU must be present). Booted on our J714s 2026-11-29: 15 CPUs, `mem_sleep` `[s2idle]`, no LSTX error, no failed units, Wi-Fi, speaker protection ready, `speaker-sense-test.sh` shift 0 everywhere and amp faults 0, camera captures with the ISP's indicator line, Touch ID matches (the owner's finger). `enable` serves aurora-sep now (was pinned); v272-24 retired | published 2026-11-29 |
| [#35](https://github.com/betizzel/omarchy-m5/pull/35) kernel v272-26 candidate: speaker V/I sense from a driver-owned ring (linux 0014-0017, renumbered 0020-0023) | betizzel | Backport of aurora-silicon/linux #3084 (four commits, unchanged). Checked here: the patches are those commits, speakerguardd untouched, merges cleanly. Includes 0013, so it replaces the unpublished v272-25 | merged 2026-11-28 after #37; v272-26 = 0001-0023, build on ush and one boot on our J714s (camera indicator plus the sense test) |
| [#36](https://github.com/betizzel/omarchy-m5/issues/36) J714c test report (27.2 stub, v272-20 + J714c patches) | XY55bqg6iAw8ttP | 18 CPUs, G17C GPU on Mesa e705 (the j714s2 pin falls back to llvmpipe), 120 Hz panel, a Dell U4025QW over Thunderbolt at 5120x2160@60 with its USB hubs, Touch ID, camera frames, mics, jack, Wi-Fi/Bluetooth, s2idle. Recorded under "Other M5 boards" | closed with the record |
| [#37](https://github.com/betizzel/omarchy-m5/pull/37) J714c board DT and Aura rows (linux 0014-0019, aura 0010-0011) | XY55bqg6iAw8ttP | DT and Aura rows keyed on `apple,j714c`; 0019 also touches `t6050-peripherals.dtsi`. They report the J714s, J716c, K116s, J775c, K114s and J716s DTBs byte-identical with and without it. Numbers 0014+ collide with #35, so one of the two is renumbered on merge. They found that the v272-25 recipe's patch checksum was stale: fixed (6e25c18), the build on ush had used the right value | merged 2026-11-28 (with #38, the J714c admission in developer builds); #35 renumbered after it; DTBs checked on ush with v272-26 |
| [#38](https://github.com/betizzel/omarchy-m5/pull/38) J714c admission in developer builds | XY55bqg6iAw8ttP | Experimental, tested on one machine, like the J716s (#29) | merged 2026-11-28 |
| [#39](https://github.com/betizzel/omarchy-m5/issues/39) J714c image findings: speakerguardd waits with no speaker card; apple_sep xART options ignored; AOP pin 79 reserved twice | XY55bqg6iAw8ttP | Pin 79: our J714s logs the same `failed to take the LSTX pin back: -22`; the reservation came from our 0005 (HDMI), fixed in linux 0024. apple_sep: our J714s logs the same `unknown parameter` lines; this kernel's driver always opens xART writable (guard level 1 on T6050), so `aurora-sep-xart.conf` never made a load read-only. aurora-sep 1.17-3 refuses every load (`install apple_sep /bin/false`) until the owner's /etc file replaces it; on our J714s the opt-in still wins. speakerguardd: not ours to change (speaker safety stack), pointed upstream | 0024 and aurora-sep -3 go out with v272-26. 2026-11-29: XY55bqg6iAw8ttP booted v272-26 on the J714c (no failed units, TB display and panel at 120 Hz; the J714c DT already had the pin 79 reservation, so 0024 is a no-op there). J714s booted v272-27 2026-11-29: no LSTX error. Shipped in v272-27 and aurora-sep 1.17-3; closed 2026-11-29 |

## 2026-11-26: release 11

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| Kernel v272-26: patches 0020-0023 (0014-0017 in #35, renumbered after the J714c 0014-0019), speaker V/I sense from a driver-owned ring | Erik Bourget (aurora-silicon/linux #3084, merged after our pin), backported unchanged | Found on our J714s after the v272-24 update: audio from a video sounded dull and the right side dropped out. The amps were healthy (no faults, same feed both sides); the 12 sense words were rotated across the amplifiers (shifts of 2 to 10) every time PipeWire restarted the sense capture, so speakerguardd v2 protected each speaker on another's voltage and current. On v272-26: shift 0 in every steady stretch over six forced restarts and the owner hears both sides normally; after 2 of the 6 restarts the shift was off for under a second and came back by itself (to report on #3084). Details in `patches/j714s-27.2/README.md` | built and booted on our J714s 2026-11-27; not published |
| v272-21 kernel: 98 upstream PRs since v272-20 | aurora-silicon/linux upstream | Re-pinned on main 7f00dc6bc52c, same 11 patches (0010's J716 jack now points at upstream's identical K114 config). Booted on our J714s with the owner 2026-11-26: Wi-Fi, Bluetooth, 120 Hz panel, Mesa (later found to be drawing in software, see the next row), camera capture, sound cards, Touch ID, s2idle (23 s, key wake), no failed units. v272-20 kept as the Limine fallback | published to [omarchy-m5] 2026-11-26 |
| GPU drivers: Mesa/Vulkan e705eca833f and hyprland-m5 0.57.2-5 | omacom edge channel (Asahi/Borealis M5 work by DjDeveloperr, jgoyvaerts, funkzy and others); hyprland-m5 rebuilt for hyprgraphics 0.7.0 with omacom's held-pointer patch | The pinned j714s2 Mesa has no G17S support, so every release drew in software (llvmpipe). e705: OpenGL 4.6 / Vulkan 1.4 on the M5 Pro, glmark2 3003 against 89, `--validate` no failures. 2026-11-27 after a fresh login: Hyprland renders through zink on Vulkan "Apple M5 Pro (G17S B1)", eDP-1 at 120 Hz, screenshots fine, no failed units | published to [omarchy-m5] 2026-11-27; installs that turned the repo on earlier run `enable` once more |
| J714 microphones on the HPAI card (omarchy-aurora-firmware j714s16-2) | Isaac-Duarte (aurora-silicon/asahi-audio #45, merged) | Since t8152-aop-audio the array is card "MacBook Pro J714 HPAI"; our `j714-mic.conf` matched only `hw:AppleJ714AOP,0`, so apps got the raw array. With the ACP profile the node path is `hw:0`, so the HPAI card is matched by name. On our J714s: speech -54.9 dBFS peak before, -37.4 after (+17.5 dB), the J714 graph attached from the package alone; same file list as -1. Noted on #45 | published to [omarchy-m5] 2026-11-27 |
| Kernel v272-24: patch 0012 v2 | this repo, after the review on aurora-silicon/linux #3419 | The inventory comes from the DT's CPU nodes (a kernel clipped by `nr_cpus` is refused) and on a part with fewer cores than its profile the driver itself keeps s2idle as the default. On our J714s: `15 of the profile's 18 CPUs: deep sleep is offered, s2idle stays the default`, `mem_sleep` `[s2idle] deep`, no failed units; s2idle 261 s with lid wake, Wi-Fi, Bluetooth, 120 Hz panel, speaker protection back, CPUs uncapped. Hardware row posted on #3419 | published to [omarchy-m5] 2026-11-27 (v272-23 retired) |
| Kernel v272-23 and firmware j714s16-4: the deep sleep driver, s2idle kept as the default | this repo (patch 0012, aurora-silicon/linux #3419); upstream's T6050 sleep driver (DjDeveloperr, RyanTheTide, Isaac-Duarte, sithglan, axboe and others) | v272-21 plus `CONFIG_APPLE_SOC_SLEEP=y` and 0012 (the 15-core J714s). Deep sleep and wake work on our J714s, but the PMP doesn't come back, so firmware j714s16-4's `/usr/lib/tmpfiles.d/j714s-mem-sleep-s2idle.conf` keeps lid sleep on s2idle; deep is opt-in. On our J714s: boots, no failed units, s2idle 57 s with lid wake, Wi-Fi, Bluetooth, 120 Hz panel, speaker protection back, CPUs uncapped; the tmpfiles rule puts `mem_sleep` back to s2idle | published to [omarchy-m5] 2026-11-27 (v272-21 retired from the database) |
| Wi-Fi power save on (omarchy-aurora-firmware j714s16-3) | erikwb (measured about -0.35 W on a J716c) | `/etc/NetworkManager/conf.d/zz-j714s-wifi-powersave.conf` (`wifi.powersave = 3`, a backup file) sorts after Omarchy's `omarchy-wifi-powersave.conf` (2, off). On our J714s from the package: `iw` power save on, 5/5 pings, no failed units; the only change from -2 is that file | published to [omarchy-m5] 2026-11-27 |
| `omarchy-brightness-auto` and `wluma` | joshuaswarren (omacom/omarchy-mac-pkgs #144); wluma from the AUR | Packaged unchanged, off by default; on our J714s the panel followed the light sensor (450 to 93 at 2 lux), `off` stopped it | published to [omarchy-m5] 2026-11-26 |

## 2026-11-19 to 2026-11-24: #27 to #32

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| [#27](https://github.com/betizzel/omarchy-m5/pull/27) aurora-sep read-only loader with a modprobe.d install command | cameroncooper | An `install` line in modprobe.d no longer reads as an xART writes request; the loader reports the driver's own state and exits 0 when it is read-only | merged 2026-11-19 |
| [#28](https://github.com/betizzel/omarchy-m5/issues/28) J716s test report (release 9's image on the 27.2 stub) | ja-818 | CPUs, panel, keyboard, trackpad, USB, Bluetooth, lid sleep work; Wi-Fi needs the N1 port's `pwren-gpios` gone (macsmc has no T6050 smc-gpio cell); recorded in the README | open for the follow-ups |
| [#29](https://github.com/betizzel/omarchy-m5/pull/29) admit the J716s in developer builds | ja-818 | `installer/patches-j716s/0001`, a board input in `installer-app.yml`; the J714s logic is unchanged, the engine pin moves | merged 2026-11-24 |
| [#30](https://github.com/betizzel/omarchy-m5/pull/30) linux 0022: N1 joins WPA/WPA2 mixed networks | ja-818 | TKIP accepted only as the group cipher with CCMP pairwise; pairwise TKIP and SAE with a TKIP group stay refused. Upstream aurora-silicon/linux #2872 (open). Tested on a J716s; applies to every M5 Pro | merged 2026-11-24; in the next kernel |
| [#31](https://github.com/betizzel/omarchy-m5/pull/31), [#32](https://github.com/betizzel/omarchy-m5/pull/32) linux 0023-0026: J716s camera; jack, mics, light sensor (speakers held off) | ja-818 | Both made on main, so 0026 did not apply after 0024; both blocks kept in 0026, and a stray `t6050-j716s.dts.orig` dropped from 0024 and 0026 (d7fe51d). On ush 0001-0026 apply on 677be395b9d2 and the J716s and J714s DTBs build | merged 2026-11-24; in the next kernel |
| Upstream: [omacom/omarchy-mac-installer#228](https://github.com/omacom/omarchy-mac-installer/pull/228) Finish setup text; [#229](https://github.com/omacom/omarchy-mac-installer/pull/229) boot mounts (allanclempe, for #219) | TripleU613; allanclempe | #228 opened from TripleU613's fork; allanclempe opened #229 after the #219 comment | both open, no review yet |
| [#34](https://github.com/betizzel/omarchy-m5/issues/34) `omarchy update` stops on a file conflict | this repo (update-check run 45482512120) | libva-v4l2_request-avd -2 (2026-11-18) ships `aurora_drv_video.so`, as our firmware j714s14-15 did. Firmware j714s16 (a7a463a) drops ours and depends on it; on our J714s pacman -U swapped the owner, 60/60 frames match software decoding, `pacman -Syu --downloadonly` has no conflict. Published as prerelease firmware-j714s16 with the steps; README notice | open until release 10 |
| Local work folders lost | this repo | The work PC's `~/m5` (test plans, the watch queue, built v272-18/j714s15 packages) was deleted for space; builds and packages now live on ush, notes in the repo. The packages rebuild from the recipes here | done |
| [#12](https://github.com/betizzel/omarchy-m5/issues/12#issuecomment-7155855486) J714c status and offer; K114s result for the DCP patches | XY55bqg6iAw8ttP, chrisohearn | J714c (M5 Max 14-inch) runs Omarchy daily on a 27.3 stub; speakers and a Thunderbolt display do not work. Asked for a test report issue and PRs based on v272-19, admitted like the J716s. K114s: linux 0001/0002 (DCP) boot clean; the fw27 panel VRR patch crashes the OLED DCP and is already dropped in v272-19 | report in [#36](https://github.com/betizzel/omarchy-m5/issues/36), PR [#37](https://github.com/betizzel/omarchy-m5/pull/37) |
| v272-20 kernel: idle power (#2190), N1 sleep gating (#3110), centauri fixes (#3120) | aurora-silicon/linux upstream | Re-pinned on main 7a4afed5b4d1, same 11 patches (0006 context-only fix). Booted on our J714s with the owner: Wi-Fi, s2idle, camera, speaker protection, VA-API pass; WFI idle on. CI update-check 45654077437 passed. v272-19 kept as the Limine fallback | published to [omarchy-m5] 2026-11-25 |

## 2026-11-16 to 2026-11-17: #21 to #26

| Item | Who | What happened | State |
| --- | --- | --- | --- |
| [#21](https://github.com/betizzel/omarchy-m5/issues/21) K114s OLED black with Hyprland colour management on | chrisohearn | Root cause found by him: the K114s panel's EDID has zero R/G/B primaries (aurora-silicon/linux #2060), and Hyprland 0.57.2 inverts them to NaN. The J714s runs the sRGB preset and was never affected (checked on the Mac). Hyprland guard [#24](https://github.com/betizzel/omarchy-m5/pull/24) merged and built for aarch64 and x86_64 (headers byte-identical, his 8 cases pass), shipped in release 9 as hyprland-m5 0.57.2-4; his kernel fix (aurora-silicon/linux #2087) lit the panel | closed by him with the result |
| [#22](https://github.com/betizzel/omarchy-m5/issues/22) HDMI dark after a sleep until a reboot | benthepythondev00 | Reproduced on our J714s on v272-16 (link faults 22/24, a replug doesn't help). FatBoy721 found the cause (the fixed-HDMI re-setup on resume ran only on the T6030) and sent the fix as [#26](https://github.com/betizzel/omarchy-m5/pull/26), tested on his J714s. Built here as kernel v272-18 (no fuzz, check() 35 OK, DTBs identical to v272-17) and booted on our J714s unattended; the G9 sleep test with the owner is still to do | #26 merged 2026-11-17, #22 closed with it |
| [#23](https://github.com/betizzel/omarchy-m5/issues/23) J716s test report | rolotrealanis98 | Recorded under "Other M5 boards" in the README | closed |
| [#25](https://github.com/betizzel/omarchy-m5/issues/25) VRR crashes the K114s DCP | chrisohearn | 24 Hz and 48 Hz minimums crash alike. Firmware j714s15 (5acbae7) no longer ships `aurora-m5-vrr.conf`, so no board gets VRR by default; installed and booted on our J714s unattended (`fw27_panel_vrr` N, no failed units) | open until the release with j714s15 |
| update-check after omacom's `aurora-*` package rename | this repo | Release 9's image keeps every J714s package (run 44020883522, 9 packages changed); the workflow's default image moved to release 9 (c4324ef) | done |

## 2026-11-15: #18, Aura 0008: the K114s/K116s 27.2 DCP image beside the J714s pin (chrisohearn)

[#18](https://github.com/betizzel/omarchy-m5/pull/18) from chrisohearn adds
`patches/j714s-27.2/aura/0008`: Jens Axboe's aura #226 pin table carried onto 0005. On 27.2 it also
admits the 26B8125 DCP image `3D6C8857-E6F1-3D2E-9DFF-587028AE0C6E`, the image the K116s runs and that
the K114s's ADT names on `dcp` and all four `dcpext`. With that image, only the internal panel is
handed off. The recipe goes to `m1n1-aurora 1.6.1.aurora24.v272-4`. It was merged as merge commit
5297eae, his commit 7306169 kept, on the owner's call before testing. Merging doesn't reach any Mac,
because releases pin packages by hash. The checks below gate the next release and the J714s boot test.
[Merge note](https://github.com/betizzel/omarchy-m5/pull/18#issuecomment-6903714968),
[results](https://github.com/betizzel/omarchy-m5/pull/18#issuecomment-6904222706).

Checked after merging (work dir `~/m5/work/pr18`, `RESULT.md`):

- **Patches:**
  - 0001-0007 change only their `[PATCH n/7]` → `[PATCH n/8]` subject line.
  - The recipe patch is `cat aura/000*.patch` (sha256 `ee0813e5…`).
  - `git am` of 0001-0008 on 22b71758 gives the recipe's `patch --fuzz=0` tree.
  - 0005's J714s pin `C51FB0C8-…`, its gate and its messages are unchanged.
- **Build:** on ush, the same way as v272-3 (makepkg cross, `makepkg-aarch64.conf`, clang 23.1.3,
  rust 1.89.0).
  - Control: main's v272-3, rebuilt there, is byte-identical in every file to the shipped v272-3 package.
  - v272-4 package: sha256 `4436dcd19b84f3c3baf007e6cff3844838bc9e1375d142668ba86f876f5e5459`,
    2,427,423 bytes. Copy in `~/m5/work/pkgs-m1n1-pr18`.
  - Stage 2 `m1n1.bin`: 3,997,696 → 4,063,232 bytes (+64 KiB), sha256 `3bac9396…7445`.
  - Why +64 KiB: `.rodata` grows by 0xc8 and `.init` by 0x60, and there are still 2667 relocations.
    `.rela.dyn` used to end at exactly 0x100000, so `.data` and `.bss` move up by 0x10000.
  - Stage 1 files keep their sizes but not their content. Updates never enroll Stage 1.
- **Binary:**
  - Of 154 objects (debug info stripped), only `kboot_display_handoff.o` differs. `librust.a` is identical.
  - In it, `t6050_check_adt` gains the table loop, and `t6050_handoff` gains the `ext` test and the
    new log line. Its memset of `t6050` grows from 528 to 536 bytes.
  - One epilogue is outlined into a new outlined function. The rest is layout: offsets +8 and
    renumbered outlined functions.
  - In Stage 2, every old string is unchanged.
- **Tests:**
  - `check()` passes.
  - `run-t8122-display-handoff.sh`: every scenario passes.
  - `run-t6031-unchanged.sh HEAD~1`: PASS (85 G15 and 25 display scenarios identical). It needs
    aarch64, so it ran in `alarm-builder` under qemu.
  - No in-tree test runs the T6050 gate, so the J714s path was checked only by reading the source
    and the disassembly.
- **J714s Stage 2:** with v272-12's device trees, `m1n1/boot-ctxr.bin` goes from 10,101,130 bytes
  (`eb14ead0…`) to 10,166,666 bytes (`12747954…`). That is under 11 MB, and also under
  `bmboot-wdt.sh`'s 10 MiB.

Open: the J714s boot test (install with `pacman -U` of the v272-4 package; the hooks rewrite
`m1n1/boot.bin` and copy it to `m1n1/boot-ctxr.bin`), then the next image. chrisohearn will report
his K114s Stage 2 trial on #18.

**Through a reboot and shipped (2026-11-16).** m1n1-aurora v272-4 has been boot-tested on
TripleU613's J714s since 2026-11-16 with kernel v272-17, firmware j714s14 and hyprland-m5 0.57.2-4.
It went into [release 9](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-9)
(`installer/patches-j714s-r2/0012`). In image 9, `m1n1/boot-ctxr.bin` is 10,242,983 bytes (`26ac14e2…`, with v272-17's device trees). The image's Stage 1 files differ from image 8's and have not been enrolled on a Mac yet (package updates never enroll Stage 1).

## 2026-11-15: #16, one boot guard for every M5 board (chrisohearn)

[#16](https://github.com/betizzel/omarchy-m5/pull/16) from chrisohearn generalises the #11 guard:
`j714s-boot-guard` becomes `m5-boot-guard` (the old name stays as a shim), the board comes from the
device tree's `compatible`, and a K114s gets a Stage 2 check and an ESP free-space hook
(`01-omarchy-m5-esp-space.hook`). It bumps the firmware package to j714s13 with matching sums. Merged
as merge commit 82d914e, his commit 6a49471 kept, on the owner's call before testing: main doesn't
reach any Mac, because images pin packages by manifest hash. The tests below are the gate for the
next release. [Merge note](https://github.com/betizzel/omarchy-m5/pull/16#issuecomment-6900732145).

Tested after merging (work dir `~/m5/work/pr16`):

- Build: `omarchy-aurora-firmware-20261014.j714s13-1-aarch64.pkg.tar.zst`, sha256 `af8a8d00…3bc7`,
  55533 bytes, from 82d914e in `alarm-builder:20261112` on ush (same `fw-build.sh` as j714s12;
  copy in `~/m5/work/pkgs-fw-j714s13`). Against j714s12, the file list loses
  `00-omarchy-j714s-boot-guard.hook` and gains `00-omarchy-m5-boot-guard.hook`,
  `01-omarchy-m5-esp-space.hook` (644) and `m5-boot-guard` (755). `j714s-boot-guard` is the shim, and
  the four files are byte-identical to the recipe. Nothing else changed. `test.sh` isn't packaged
  and makepkg doesn't run it.
- `test.sh` (his tests, normal user, x86 PC): all passed. That is 60 `ok`; the 4 checks against
  stock boot hooks skip because those hooks aren't on the PC. The same check run by hand against the
  J714s's own hooks (read over SSH: 90-mkinitcpio-install in /usr/share and /etc/pacman.d,
  90-mkinitcpio-apple-install, 91-omarchy-mac-boot-initramfs, 95-m1n1-install,
  95-omarchy-mac-dtb-overlays, 96-omarchy-j714s-boot-ctxr, 81-omarchy-mac-limine-deploy) found every
  Path target in the ESP hook.
- The #11 container test (`guard-test16.sh`, the 21 cases above plus a case 0 and four ESP cases),
  in privileged throwaway containers: j714s12 baseline with the J714s `compatible`; j714s13 (installed
  as an upgrade from j714s12) with the J714s's exact `compatible` (`apple,j714s apple,t6050
  apple,arm-platform`, served at `/sys/firmware/devicetree/base`); j714s13 with no readable device
  tree. All three: 0 FAIL, and every case's full pacman output is identical to the baseline. The only
  differences are the renamed 00 hook line and the extra 01 hook line on transactions that pass.
  The upgrade from j714s12 runs the old hook and removes the old hook file.
  ESP cases on the J714s contexts: with a 60 MiB `/boot/efi`, a J714s kernel upgrade and a firmware
  reinstall go through (the 01 hook runs and does nothing), and a generic kernel is still stopped by
  the package guard. With `/boot/efi` not mounted, a J714s kernel rollback goes through. A
  `compatible` of `apple,k114s` as a control: the K114s checks fire (`/boot/efi is not mounted`), so
  the containers really read the device tree.
- On the J714s (release 6 fresh install with j714s12, no reboot): `pacman -U` j714s13 over j714s12
  went through, running the old hook. (a) Reinstalling j714s13 went through, exit 0. The 01 hook
  printed its line ("Checking free space on the EFI partition (K114s)...") and nothing else, and
  `m5-boot-guard esp` run directly exits 0. (b) A fake generic `linux-aurora 7.2.11.aurora16-1` was
  **stopped** ("STOPPED by the J714s boot guard", message as in j714s12), exit 1, "no packages were
  upgraded". Before the install, after it, after (a) and after (b), these were all unchanged:
  `linux-aurora 7.3.0.aurora17.v272-11`, `m1n1-aurora 1.6.1.aurora24.v272-3`,
  `uboot-aurora 2026.07.aurora6.j714s3-1`; sha256 of vmlinuz `0779a659…`, initramfs `b160b621…`,
  `m1n1/boot-ctxr.bin` `bf702326…`, UKI `0f728ed7…`, `limine.conf` `263d2f33…`, `/etc/pacman.conf`
  `4fb09042…`. The rebuilds came out byte-identical. ESP free stayed at 146882560 bytes (140 MiB).
  `pacman -Qk` found 0 missing files, and no unit failed.

The ESP space check can't block a J714s update: `m5-boot-guard esp` returns before any check unless
the `compatible` has `apple,k114s`. Not seen yet: j714s13 through a reboot, and the K114s checks on a
real K114s transaction (his report covers a direct run only).

**Through a reboot and shipped (2026-11-15).** j714s13 with kernel v272-12 booted on that J714s
(44 s, no failed units). Both went into
[release 8](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-8)
(`installer/patches-j714s-r2/0011`), the first J714s build with #13/#15's engine
`d33f2cef00c4`. In the image build the guard did not run (the firmware is installed fresh). In update-check run 43768082534 the 01 ESP hook ran and did nothing, the 00 guard was not triggered, and pacman exited 0. The J714s catalog with the new engine still lists only `apple,j714s` (local `make-release-inputs.py` check and app run 43768084751's sealed catalogs).

## 2026-11-15: #15, the engine's firmware rebuild path picks this device's row (chrisohearn)

[#15](https://github.com/betizzel/omarchy-m5/pull/15) from chrisohearn: `installer/patches-j714s-r2/0010`.
`action_rebuild_vendorfw` now calls `omarchy_firmware.installed_ipsw`, which skips rows restricted
to other device classes, where before it took the first row with the installed version. This
follows up the note on #13: a K114s would have got 26B123. TREE is `764b1ee1`, engine
`v0.9.2-omarchy.20261115.d33f2cef00c4`, plus a row in `installer/README.md`. Merged as merge
commit 37ce4ab with his commit a672454 kept. There was no conflict, because the PR was based on
c1b8137. [Comment](https://github.com/betizzel/omarchy-m5/pull/15#issuecomment-6900028479).

Checked before merging, with the same method as #13 (work dir `~/m5/work/pr15`):

- Tree: 0001-0010 rebuilds to `764b1ee1`. Against `fdd3eb0e` only four files under `Engine/` differ
  (overlay `omarchy_firmware.py` and its test, the runtime patch, `source-lock.json`). Applying 0010
  prints `1 line adds whitespace errors`, a context line of the nested patch, which is harmless.
- Engine: `Engine/prepare-engine.py` run twice reproduced `eac6cf71…`, 17914686 bytes. Against
  `c979ebe82723` only `version.tag`, `omarchy_firmware.py` (the new helper) and the one call in
  `main.py` differ. `IPSW_VERSIONS` and `DEVICES` are identical.
- Rebuild path, old loop vs. helper on the shipped rows (`scripts/rebuild-row-check.py`): for
  `j714sap`, 27.2 still gives 26B123 (`26.2.123.0.0,0`) and 12.3, 12.3.1 and 13.5 are unchanged.
  The rows restricted to other boards (14.8.3, 26.6, 26.6.2) now give "unsupported" where they used
  to give another board's row. A J714s can't reach them: its device minimum is 27.2 and its only
  stub row is 26B123.
- Tests (`test/all`): Engine tooling 77, engine overlay 449 (with `FirmwareRebuildTests` 3/3),
  scripts 306, Packaging 36, all passing.
- App: `make-release-inputs.py` locally against release 7's image, offline and online. Compared
  with main's tree and engine, only `engineVersion`, `engineDigest`, the engine file name and size
  and `downstreamRevision` differ (`trust_root_fingerprint` differs too, only because each run uses
  a throwaway key). The catalog lists `apple,j714s` only and `installer_data.json` is the same.
  `installer/app`, `image-builder/`, `Integration/` and the Recovery sources are unchanged, so the
  default board and the image are too. Unlike #13, there was no CI app run and no test releases.

Engine published for the next J714s build, replacing `c979ebe82723`: release
[`engine-v0.9.2-omarchy.20261115.d33f2cef00c4`](https://github.com/betizzel/omarchy-m5/releases/tag/engine-v0.9.2-omarchy.20261115.d33f2cef00c4),
asset `installer-v0.9.2-omarchy.20261115.d33f2cef00c4.tar.gz`, sha256
`eac6cf71489f993e7b24780a5854f41d15b7dab239db3a1b3064d37fa8adc89b`, 17914686 bytes (downloaded
back and checked). The next build still needs new build inputs (`finish-inputs.py` bundles the
engine). This engine has not run an install, or a firmware rebuild, on hardware yet.

## 2026-11-15: #13, the K114s admitted in developer builds (chrisohearn)

[#13](https://github.com/betizzel/omarchy-m5/pull/13) from chrisohearn: `installer/patches-j714s-r2/0009`
(engine `k114sap` device, the 26B8125 stub row, the board 0x14 gate, `stage1-k114s` Mach-O members,
k* trackpad firmware collection), TREE `fdd3eb0e`, engine `v0.9.2-omarchy.20261115.c979ebe82723`,
`make-release-inputs.py --board` and `CHECK_APP_BOARD`. Merged after release 7 as merge commit
a46d36c (his commit 47dca43 kept); the one conflict, the 0008/0009 rows in `installer/README.md`,
kept both. His README section moved verbatim to [`docs/boards/k114s.md`](boards/k114s.md)
(b2a9a03); the README keeps an "Other M5 boards" entry.

Checked before merging, because the engine pin moves for the J714s too:

- Tree: 0001-0009 rebuilds to `fdd3eb0e` (release 7's set still gives `fe2218e7`).
- Engine: `Engine/prepare-engine.py` run twice reproduced `e220f68f…`, 17914568 bytes (four
  identical repacks). Against release 7's engine only `main.py`, `omarchy_asahi.py` and `version.tag`
  differ: the added `k114sap` device, 26B8125 row (devices `[k114sap]`) and `BOARD_MACHO` row, the
  board gate (equivalent for `j714sap`: chip 0x6050, board 0x08) and the k* multitouch pass. On a
  J714s that pass finds nothing: the J714s identity in the 26B123 manifest has FUD files only under
  `Firmware/`, so `fud_firmware/` holds `Firmware` and `j714s`. The firmware rebuild path picks the
  first 27.2 row, still 26B123.
- Tests (`test/all`): Engine tooling 77, engine overlay 446 (release 7: 441), scripts 306, Packaging
  36, all passing.
- Unchanged between the two trees: `image-builder/` (with `stage1_qualification.py`),
  `Integration/` and the Recovery sources; the engine is not inside the image. So the image,
  its `installer_data.json` (j714sap, `board-macho-ctxr-v1`, 27.2) and its Stage 1 members
  (`esp/aurora/stage1-j714s.{bin,macho}`, `esp/m1n1/boot-ctxr.bin`) would be the same; no image
  was rebuilt.
- App: `make-release-inputs.py` locally, against release 7's image, for both variants. The
  release 7 tree and engine reproduce release 7's published catalogs byte for byte. The PR tree
  differs only in `engineVersion`, `engineDigest`, the engine file name and size and
  `downstreamRevision`. Then a CI run on the merge commit: `installer-app.yml` run 43748023300
  (online, release 7's image, app 2.3.16). The run used a temporary `test-pr13-engine`
  prerelease and published `test-pr13-app`; both releases and the `test-pr13` branch were
  deleted afterwards. Same result in its sealed catalog: `apple,j714s` only, `metadataDigest`
  `0357666f…` and `payloadDigest` `6d10e8b3…` equal to release 7's, and `check-app.sh` passed
  with the default board.

Engine published for the next J714s build: release
[`engine-v0.9.2-omarchy.20261115.c979ebe82723`](https://github.com/betizzel/omarchy-m5/releases/tag/engine-v0.9.2-omarchy.20261115.c979ebe82723),
asset `installer-v0.9.2-omarchy.20261115.c979ebe82723.tar.gz`, sha256
`e220f68f9523ccbf184344b5940f38f4184e9d3582a985a6c404eb04f71e82a9`, 17914568 bytes (downloaded
back and checked). The next build also needs new build inputs: `finish-inputs.py` puts the
engine in the bundle, and `afdde351c894` carries the old one. This engine has not run an install
on a J714s yet.

## 2026-11-15: invitation to send M5 work here

Added [`CONTRIBUTING.md`](../CONTRIBUTING.md), a pull request template and a hardware test report
issue template (commit 213aea2), and a short "Send your M5 work here" paragraph at the top of the
README. Then posted:

| Where | Link |
| --- | --- |
| Pinned issue in this repo | [#12](https://github.com/betizzel/omarchy-m5/issues/12) |
| M5 owners' thread | [omacom/linux-aurora#293 comment](https://github.com/omacom/linux-aurora/issues/293#issuecomment-6898406716) |

@-mentioned in #12 (each checked against this repo or their public M5 work first): rolotrealanis98,
edimoldovan, FatBoy721, Isaac-Duarte, chrisohearn, joshuaswarren, sithglan, erikwb, MarianoMiguel,
kazuhidet, funkzy, MikaVohl, nickyrice04, XY55bqg6iAw8ttP. Thanked by name only, not asked to send
work here: DjDeveloperr, Ryan Murray, Jens Axboe, Diljit Singh (aurora-silicon maintainers and core
contributors) and Satya Benson (satchlj, an aurora-silicon member). The #293 comment mentions nobody.

### #12 text

> This repo builds one **edge** Omarchy image for the 14-inch MacBook Pro with M5 Pro (J714s) today, from the work of many people, with each part credited. If you work on Linux or Omarchy for an M5 Mac, you are welcome to send your work here.
>
> ## What is in it now
>
> [Release 6](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-6) (a prerelease), kernel v272-11, Apple's 27.2 firmware. On one J714s: all 15 CPU cores, GPU, the internal panel at 120 Hz, keyboard and trackpad, Wi-Fi, Bluetooth, sound cards and speakers behind speaker protection, fan control, firewall. HDMI and DisplayPort on the left USB-C port were seen on release 5's kernel. Open: the right USB-C port and the DFU port show no picture, no deep sleep, microphones are very faint, the camera and Neural Engine come up as devices but no picture or workload has been checked. The full table, with whose work each row is, is in the [README](https://github.com/betizzel/omarchy-m5#what-works).
>
> Today (2026-11-15) the first from-scratch install of release 6 passed on that J714s: the installer shrank macOS and installed; kernel v272-11; sound cards, Neural Engine and camera devices, Wi-Fi, Bluetooth and the firewall came up. The speaker switch-over ran before the speaker card appeared at first boot and passed when run by hand; the fix (firmware j714s12) is committed and goes into the next image. External displays have not been re-checked on this install yet.
>
> ## How to send your work
>
> - **Open a pull request here with your own patch, recipe or doc change**, under your own name: `git format-patch` from your branch keeps your `From:` and `Signed-off-by:`. [CONTRIBUTING.md](https://github.com/betizzel/omarchy-m5/blob/main/CONTRIBUTING.md) says which directory holds what.
> - **Keep your upstream pull request** (aurora-silicon/linux, aurora-silicon/aura, omacom). Upstream is the goal; this repo carries a copy until yours merges there, then drops it.
> - **Test reports** are welcome too: [test report template](https://github.com/betizzel/omarchy-m5/issues/new?template=test-report.md). Please say what you saw on the hardware and what you only checked by command.
> - **Other M5 boards** are welcome when their owner tests them. A board gets its own image once an owner of that board has tested it here.
>
> ## People whose work is already in it or who are working on M5 boards
>
> - @rolotrealanis98 (J716s): the 27.2/27.3 GPU InitData and firmware 27 display patches (kernel 0001-0004), panel VRR (0014).
> - @edimoldovan (J714c): front camera tuning and the camera light (kernel 0007-0009, 0011-0013), the J714 sound profiles.
> - @FatBoy721 (J714s): the HDMI port, HDMI hold and HPD forwarding (kernel 0017-0019, Aura 0007), seen on a Samsung Odyssey G9.
> - @Isaac-Duarte (J714s): fan targets (kernel 0024, reproduced here), dock display routing and the DP tunnel fix (0020-0023, 0025-0026; carried, no dock tried here yet).
> - @chrisohearn (K114s): the reports behind release 6's RFCOMM and hyprland-m5 fixes (#8, #9) and behind the boot guard for the kernel pin (#11, committed, not in an image yet), and the K114s installer admission offered in #10.
> - @joshuaswarren: J714c and T6050 work in the kernel base (tiled 5K displays, firmware 27 display modes) and the M5 Max 27.3 GPU build in Aura 0003.
> - @sithglan (K116s): sent the K114/K116 27.2 GPU identity (kernel 0005) and the PMP power domains through s2idle (0028); the Aura chainload copy stub.
> - @erikwb: T6050 USB4 and external display work in the kernel base, which USB-C DisplayPort builds on.
> - @MarianoMiguel: the T6050 die0 range over the ISP watchdog, merged upstream and in the kernel base.
> - @kazuhidet (M4 Air): the busy-card discovery in the firmware package that lets PipeWire find the speakers.
> - @funkzy: an earlier 27.2 display method table (credited in the older `patches/linux-aurora` series); M5 Ultra Mac Studio work upstream.
> - @MikaVohl (J716s): the omarchy-M5-pro repo, watched.
> - @nickyrice04 (M5 Max): the ilinux repo, watched.
> - @XY55bqg6iAw8ttP (J714c): the trackpad reset, SMC sensors and keyboard backlight device tree, open upstream.
>
> If you are missing from this list, or something here is wrong, please say so below.
>
> ## Thanks
>
> The image is built on aurora-silicon and omacom. Thank you to DjDeveloperr, Ryan Murray (RyanTheTide), Jens Axboe, Diljit Singh, Satya Benson and everyone else working there: the kernel, Aura, the M5 device trees, speaker protection and the GPU driver this image uses are theirs.
>
> Generated with [Claude Code](https://claude.com/claude-code)

### #293 comment text

> J714s (14-inch M5 Pro) update: [omarchy-j714s 6](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-6) is out as an edge (prerelease) image, kernel v272-11 on the 27.2 stub.
>
> Today the first from-scratch install of it passed on one J714s: the installer shrank macOS and installed, and on first boot the sound cards, Neural Engine and camera devices, Wi-Fi, Bluetooth and the firewall came up. The speakers needed the speaker switch-over run by hand (it ran before the speaker card appeared; the fix is committed for the next image). External displays have not been re-checked on this install yet.
>
> Anyone who wants to send M5 work there under their own name, or post a test report from their board, is welcome: https://github.com/betizzel/omarchy-m5/issues/12. Upstream pull requests stay the goal; the repo drops its copy of a change once it merges upstream.
>
> Generated with [Claude Code](https://claude.com/claude-code)

## 2026-11-15

| Item | From | What we did | State |
| --- | --- | --- | --- |
| [#11](https://github.com/betizzel/omarchy-m5/issues/11) A channel switch, `omarchy refresh pacman` or `omarchy reinstall` drops the image's `IgnorePkg` pin and downgrades the kernel, m1n1 and U-Boot | chrisohearn | Confirmed against omacom/omarchy v4.5.0 (`omarchy-refresh-pacman` copies the channel template over `/etc/pacman.conf`, then `pacman -Syyuu`). Fix (646d264, refined in a later commit): firmware j714s11 ships a pacman hook outside `pacman.conf` (`00-omarchy-j714s-boot-guard.hook` + `j714s-boot-guard`) that stops any transaction replacing `linux-aurora`, `m1n1-aurora`, `uboot-aurora` or `omarchy-aurora-firmware` with a build that isn't a J714s build, or removing them. Tested in a throwaway container on ush and on the J714s (below). Shipped in firmware j714s12 in [release 7](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-7) | closed after release 7 was published |
| [#10](https://github.com/betizzel/omarchy-m5/issues/10) K114s on release 3, `apple,k114s` installer admission offered | chrisohearn | Said yes to a PR, labelled as tested on his machine only, with the README pointing K114s owners to [his repo](https://github.com/chrisohearn/omarchy-m5p-oled). The trackpad fix he found (aurora-silicon/linux #1568, open draft for the K114c) isn't needed on the J714s, whose trackpad already works, and isn't in our series | PR [#13](https://github.com/betizzel/omarchy-m5/pull/13) merged (see above) |
| [#9](https://github.com/betizzel/omarchy-m5/issues/9) Kernel config: ufw `hl`/`rt` matches, RFCOMM, `pkcs8_key_parser` | chrisohearn | ufw matches since kernel v272-7 (release 5), RFCOMM and PKCS8 since v272-9; both modules load on v272-11 on the J714s | closed after [release 6](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-6) (v272-11) was published |
| [#8](https://github.com/betizzel/omarchy-m5/issues/8) hyprland-m5 0.57.2-2 moves `CMonitor` members, the stock titlebars plugin aborts Hyprland | chrisohearn | Fixed in hyprland-m5 0.57.2-3 (41d8d77, his fix 1). Crash reproduced on -2 and gone on -3 on the J714s ([upstream tracker](upstream.md)) | closed after [release 6](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-6) (hyprland-m5 0.57.2-3) was published |
| [#7](https://github.com/betizzel/omarchy-m5/pull/7) J714s HDMI on 27.3 (PR) | FatBoy721 | All three commits carried into `patches/j714s-27.2` (kernel 0017-0019, Aura 0007). HDMI seen on an Odyssey G9 with v272-7. The 27.3 directory is history | closed, not merged (carried) |
| [#6](https://github.com/betizzel/omarchy-m5/issues/6) 27.3 Aura chain test report (nvme-adopt, Touch ID on a second J714s) | FatBoy721 | Both findings recorded in [`status-and-history.md`](status-and-history.md) ("Reports from other owners on the 27.3 line") | closed (27.3 line replaced by 27.2) |

### #11: the boot guard and its test

**Why a hook.** `omarchy-refresh-pacman` overwrites `/etc/pacman.conf`, so nothing kept in that file
survives. Omarchy's `pre-refresh-pacman` user hook doesn't stop anything: `omarchy-hook` prints
"Hook failed" and carries on. An ALPM hook in `/usr/share/libalpm/hooks` runs for every
transaction, whoever wrote `pacman.conf`, and `AbortOnFail` stops a `PreTransaction` hook's
transaction before anything changes.

**How it tells a J714s build.** ALPM gives a hook the package names only. The script finds the
incoming version the way pacman did: from a package file or URL on pacman's command line
(`pacman -U`; a relative path is read from the directory pacman was started in, or by its file name), or else from the first
repository that lists the name (`-S`, `-Su`, `-Syyuu`, `repo/name`). J714s builds carry `v272`,
`up273` or `j714s` in their version; the channel's builds don't. A removal, or a version it
can't find, is refused. It judges the build, not the direction, so a newer generic build is
stopped too. `/etc/omarchy-j714s/allow-boot-package-change` allows one transaction on purpose
(the hook deletes the file when it uses it). When it refuses and `pacman.conf` has no `IgnorePkg`
but `pacman.conf.bak` does, it saves that backup as `/etc/pacman.conf.j714s-pinned` and tells the
user to copy it back. The refresh rewrites `.bak` on every run, so after a second run (the channel
switch's own error text says to rerun) `.bak` no longer has the pin.

**One guard for every board (#12).** From firmware j714s13 the guard is `m5-boot-guard`, run by
`00-omarchy-m5-boot-guard.hook` and `01-omarchy-m5-esp-space.hook`. It reads the board from the
device tree's `compatible`: `apple,k114s` is a K114s; anything else, or an unreadable device tree,
is judged as before. Compared side by side with j714s12's script in scratch roots on 21
scenarios, including (generic, M5, up273 and j714s builds, a mixed set, an unknown version, -R/-Rns/--remove, the
one-time override, a lost or saved pin, a package not installed, -U with URL/relative/absolute
files, repo/name, empty stdin, the j714s13 firmware): identical exit codes, stdout, stderr and
files. Only pacman's own output differs (a renamed hook line and one more no-op hook line).

A K114s gets two more checks. Before a boot package changes, `m1n1/boot-ctxr.bin` must carry an
`apple,k114s` device tree and the image's Stage 2 helper must know the K114s (the stock one copies
`boot.bin` over it). Before a transaction touches the files and packages a boot-image rebuild
reads, `/boot/efi` must be mounted and have 100 MiB free (a rebuild writes an 80 MB image there).
`/etc/omarchy-k114s/allow-low-esp` skips the space check only, never the mount check.

The override file is per board (`/etc/omarchy-<board>/allow-boot-package-change`).
`j714s-boot-guard` stays as a shim, and j714s12 upgrades with no step. Test:
`installer/recipes/omarchy-aurora-firmware/test.sh` (scratch root, fake pacman, no root). Written by
chrisohearn from the K114s guards in omarchy-m5p-oled.

**Test, 2026-11-15, on ush.** Firmware j714s11 was built from this recipe in `alarm-builder:20261112`
(Arch Linux ARM under qemu-user; package sha256 `8e33fed0...2a7022`) and installed in a
throwaway container with fake packages: J714s builds with the image's versions, and a local
"edge" repository holding the generic builds with #11's versions (`linux-aurora 7.2.11.aurora16-1`,
`m1n1-aurora 1.6.1.aurora23-2`, `uboot-aurora 2026.07.aurora6-1`,
`omarchy-aurora-firmware 20261014-7`). 21 cases, all as expected:

| Case | Result |
| --- | --- |
| Pin in place, `pacman -Syyuu` | IgnorePkg holds, the guard isn't triggered, an unrelated package upgrades |
| Pin removed as the refresh does it (backup, template copy), then `pacman -Syyuu`; the same with `OMARCHY_UPDATE_PACMAN=1`; `pacman -Suu` | **stopped**, all four packages listed, nothing changed |
| `pacman -U` of the generic kernel (absolute path, relative path, relative path with no `PWD` in pacman's environment as after `sudo`) or the generic firmware package | **stopped** |
| A newer generic kernel (`7.4.0.aurora18-1`) in the channel, plain `pacman -Syu` | **stopped** |
| `pacman -S edge/uboot-aurora`; `pacman -Rdd uboot-aurora` | **stopped** |
| `pacman -U` J714s v272-11 to v272-12 while the channel offers the generic build; rollback to v272-10 from a relative path; v272-12 from a relative path with no `PWD`; v272-11 from a `file://` URL | goes through |
| Override file, then `pacman -U` of the generic m1n1 | goes through once, file removed; the next generic `-U` is stopped again |
| Back to the J714s m1n1 over the generic one | goes through |
| A second refresh (`.bak` is now the template too), `pacman -Syyuu` | **stopped**; the message points to `/etc/pacman.conf.j714s-pinned`, saved at the first refusal |
| Pin restored from that copy as the message says, `pacman -Syyuu` | goes through, IgnorePkg holds |

A probe `PreTransaction` hook sorted after the guard (`50-`) never ran when the guard stopped a
transaction, and ran when it let one through: pacman stops at the failed `AbortOnFail` hook, so
later pre-transaction hooks don't act on a transaction that won't happen. `sudo` doesn't run
under qemu-user in that container, so Omarchy's `sudo env ... pacman` was run as root with the
same environment.

**Limits.** A libalpm front end other than pacman (pamac) gives no command line to read, so a
`-U` through it falls back to the repository version and may be refused (fail closed). If the
image builder upgrades these packages inside a target root after this firmware package is
installed, the hook runs there too. It doesn't: the builder installs the firmware package in the
same fresh `pacman -S` as the kernel, m1n1 and U-Boot (no upgrade, and the hook isn't on disk yet),
and release 7's image (run 43743352382) and update-check (run 43745245431) logs show the hook never ran.

**On the J714s, 2026-11-15 (release 7).** Firmware j714s12 (`4486b6c5…`, 52467 bytes, from
101a6e6: j714s11's guard plus the speaker switch-over waiting for the speaker card) was installed
with `pacman -U` over j714s10 on TripleU613's J714s, running release 6 from its from-scratch
install, without a reboot. The same steps were rehearsed first in a throwaway container on ush.

| Case | Result |
| --- | --- |
| `pacman -U` j714s12 over j714s10 | goes through (the hook isn't on disk until this transaction ends) |
| `pacman -U` j714s12 again (reinstall) | goes through; "Checking that the J714s boot packages stay J714s builds..." runs first |
| Override file absent; `pacman -U --noconfirm` of a fake generic `linux-aurora 7.2.11.aurora16-1` (one empty file) | **stopped** by the guard, exit 1, "no packages were upgraded" |

Before and after the refusal: `linux-aurora 7.3.0.aurora17.v272-11`, `m1n1-aurora
1.6.1.aurora24.v272-3`, `uboot-aurora 2026.07.aurora6.j714s3-1`; sha256 of `/boot/vmlinuz-linux-aurora`
`0779a659…`, the initramfs `b160b621…`, the UKI `0f728ed7…`, `limine.conf` `263d2f33…`,
`m1n1/boot-ctxr.bin` `bf702326…` and `/etc/pacman.conf` `4fb09042…`, all unchanged (also across the
j714s12 install, whose initramfs rebuild came out byte-identical); `pacman -Qk` found no missing files.
`systemctl cat aurora-speaker-upgrade` shows the new `ExecStartPre`. The speaker wait has not been
through a boot yet.
