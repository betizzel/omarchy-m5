# What's new

Newest first. The full work notes are in [work/](work/).

**2026-12-23, through `omarchy update`:** **GPU drivers come from Omarchy's own repository again.** Our copy of
`mesa-aurora` and `vulkan-aurora` asked for `libdisplay-info.so.3`, which Omarchy edge no longer has, so Vulkan stopped
loading and Hyprland did not start ([#46](https://github.com/betizzel/omarchy-m5/issues/46), found by merlinkraemer).
`[omarchy-m5]` no longer serves them; omacom's build drives the M5 Pro GPU and adds `opencl-aurora`. No need to run
`bash enable` again. If the desktop doesn't start, log in on a console (Ctrl+Alt+F3) and run
`sudo pacman -S omarchy/mesa-aurora omarchy/vulkan-aurora`.

**2026-12-19, through `omarchy update`:** **Release 13: upstream's current kernel, Aura and speaker stack.**
- **Kernel v272-31**: upstream's rtb-1 head e5ad5200 (the commit alarm-aurora pins as linux-aurora 71), 8 patches
  left. New from upstream: sleep work (USB and power-domain state kept across sleep, #1699; the audio block power-gates
  when idle, #6533; media blocks hold the SoC floor only while busy, #5659), the boot flash's nvram partition
  described read-only (#6548, DjDeveloperr), and the panel size and corner radius in the device tree (#6121).
- **Aura aurora27** (b21.3 at a50b4a4c): the M5 GPU handoff now comes from the firmware's own memory map instead of a
  table of known builds (#874, Ryan Murray), so both of our Aura patches are gone. Nothing of ours is left on Aura.
- **Speakers**: upstream's speakerguardd-v2 35 and aurora-speaker-upgrade 0.50 (pin 2285f4a4), and PipeWire 1.6.12
  with alarm-aurora's new patch 1016 (keeps the speaker graph in step when the driving device changes).
- **omarchy-mac-boot 20261213** (omacom) is no longer pinned by `bash enable`. The disk unlock prompt now takes as
  many tries as you need (`tries=0`), and the boot picks up the display and vendor firmware earlier.
- **Smaller boot file**: the kernel package now installs only the M5 device trees, so `boot-ctxr.bin` is 6.6 MB
  instead of 10.8 MB and stays clear of the loader's 11 MB limit.

On our J714s with release 13: unlock prompt, speakers protected and playing, camera with LED, lid sleep and wake,
Wi-Fi, no failed units. **M5 Max (J714c) owners:** v272-31 brings upstream's J714c SD reader, USB-C displays and
its own sound card with the headphone jack, so our J714c jack patch is gone. If you held `linux-aurora` back with
`IgnorePkg` for those, you can remove it now. DisplayPort audio is still missing. Run `bash enable` once more for the
omarchy-mac-boot update; everything else arrives through `omarchy update`.

**2026-12-12, through `omarchy update`:** **Release 12: everyone's current work in one update.**
- **Kernel v272-30**: current upstream (main b45f1673, the commit alarm-aurora pins as linux-aurora 59), 9 patches
  left. New from upstream: the low-power microphone ring (#5137, Ryan Murray), HDMI crossbar routes restored after
  s2idle (#5667, vlad), and the J714s camera now uses its green LED as the indicator (#5169).
- **Aura aurora26** (b20 at faaeed17): the HDMI port's fixed route next to the internal display (#674, Alex
  Castellano) and the 26B123 G17S GPU build upstream (#668, Rolando Trevino), which replaces one of our patches.
- **Mesa b55088aa4ee**: omacom's current edge build; glmark2 and the Vulkan checks equal to a6853 on the M5 Pro.
- **Speakers**: upstream's speakerguardd-v2 26 and aurora-speaker-upgrade 0.42 (pin c7c47c81).
- **omarchy-mac 0.2.13** (omacom) is no longer pinned by `bash enable`: faster disk writeback (mq-deadline scheduler,
  smaller dirty limits) and the Touch ID re-arm helper. omarchy-mac-boot stays pinned.

On our J714s with release 12: speakers protected and playing, microphone, Touch ID, camera with LED, GPU (OpenGL and
Vulkan), no failed units. Lid sleep was not exercised in this test (the lid is set to stay awake on the charger).
**M5 Max (J714c) owners:** v272-30 uses upstream's J714c description (its own G17C GPU and HDMI, tested by Andrea
Ciceri and Ryan Murray, #5632-#5634). It has no SD reader, DisplayPort audio or USB-C displays yet; the headphone
jack is still ours. If you need those, add `linux-aurora` to `IgnorePkg` before updating and tell us in an issue. Run `bash enable` once more if you
want the omarchy-mac update; everything else arrives through `omarchy update`.

**2026-12-12, through `omarchy update`:** **Kernel v272-29 and a new speaker stack.** v272-29 is current upstream
(main adfbed8fafe0, 11 patches). It needs the new **speakerguardd-v2 1.0.0alpha.2**: upstream's kernel now refuses a
speaker grant after anything else changes the speaker routing, and the old self-check did exactly that, so on v272-29
it fails and the speakers stay at the kernel's safe floor. Our repo now serves upstream's current speakerguardd-v2 and
aurora-speaker-upgrade, plus PipeWire 1.6.12 with Aurora's speaker patches, which the new speakerguardd needs. On our
J714s on v272-29: speakers protected and playing, microphone, Touch ID, camera, Wi-Fi, lid sleep. **Run `bash enable`
once more, then `omarchy update`** ([Get updates](../README.md#get-updates)): the older script keeps the speaker
packages pinned, so without it the speakers stay silent on v272-29 until you do.

**2026-12-10, through `omarchy update`:** **`omarchy update` works again.** Since upstream's `hyprgraphics 0.8.0`
(2026-12-07) the update stopped with "breaks dependency 'libhyprgraphics.so=6-64' required by hyprland-m5"
([#43](https://github.com/betizzel/omarchy-m5/issues/43)); nothing was changed. **hyprland-m5 0.57.2-6** is
rebuilt for it on upstream's Hyprland 0.57.2-17 with its four newer patches (allanclempe,
[#44](https://github.com/betizzel/omarchy-m5/pull/44)). **Firmware j714s16-6** gives Omarchy 4.6's new login screen
(greetd) the M5 display settings, which it did not get from the session's environment generator (allanclempe,
[#45](https://github.com/betizzel/omarchy-m5/pull/45)). Installed on our J714s with Omarchy 4.6.1: no failed units.
**Omarchy 4.6** is no longer held back: run `bash enable` once more, then `omarchy update`
([Get updates](../README.md#get-updates)). 4.6 replaces the SDDM login screen with greetd; on our J714s it came up
on the internal display and logged in.

**2026-12-04:** **Image 11 installs that never ran `bash enable` can't update.** The image pins our firmware package
at j714s16-4 until the repo is turned on, so since upstream's `alsa-ucm-conf-aurora 10.aurora4` (2026-12-02) `omarchy
update` stops with "conflicting files" on the J714 UCM profiles. Run `bash enable`, then `omarchy update` ([Get
updates](../README.md#get-updates)); checked on image 11 in update-check run 47393323413: 92 packages, firmware
j714s16-5, kernel v272-28, Aura aurora25, Mesa a6853addcd0. update-check now runs every day against the newest image
with the repo turned on, so a clash like this one or [#40](https://github.com/betizzel/omarchy-m5/issues/40) shows
there first.

**2026-12-02, through `omarchy update`:** **`omarchy update` works again.** Upstream's `alsa-ucm-conf-aurora
10.aurora4` and `avd-fw 0.2.aurora4` now ship the J714 audio profiles and the video decoder's v5-t2 firmware that our
`omarchy-aurora-firmware` carried, and two owners of one file stop the whole update ("conflicting files"). Firmware
j714s16-5 drops ours and depends on theirs; upstream's J714 speaker profile is byte for byte the one we shipped, with the
speakerguardd v2 condition. Also out: **kernel v272-28** (current upstream, 16 patches; USB UAS and uinput from tully-8888's
report), **Aura aurora25** (the boot loader, on current upstream: the **system level cache** is on for the first time,
Aura #549, and the GPU operating points come from the ADT, Aura #534; 3 patches left of 11) and **Mesa a6853addcd0**
(Chromium's slow GL fixed, aurora-silicon/mesa #1300). Booted on our J714s: no failed units, cache on 16 planes, GPU
operating points filled, desktop on the GPU, Wi-Fi, speakers with speakerguardd v2, camera, Touch ID, s2idle sleep and wake.

**2026-11-29, through `omarchy update`:** **kernel v272-27** and **aurora-sep 1.17-3**. Speaker protection now reads
each amplifier's own sense signal through PipeWire restarts (Erik Bourget's aurora-silicon/linux #3084, backported in
[#35](https://github.com/betizzel/omarchy-m5/pull/35)); before it, a restart could leave the protection modelling the
wrong speakers. The left-front port gets back the pin our HDMI patch had reserved (found by XY55bqg6iAw8ttP on the
J714c, [#39](https://github.com/betizzel/omarchy-m5/issues/39)). The camera turns on upstream's on-display indicator.
Deep sleep is off on the 15-core M5 Pro until its wake is fixed (aurora-silicon/linux #3419). aurora-sep 1.17-3
refuses to load the Touch ID driver until the owner opts in (#39); turned on `[omarchy-m5]` before today? Run
`bash enable` once more ([how](../tools/update-source/README.md)). Booted on our J714s: 15 CPUs, no failed units,
Wi-Fi, Touch ID, camera, and the speaker sense test passes.

**The image: [omarchy-j714s 11](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-11)** (prerelease,
2026-11-27, not yet installed from scratch on hardware): kernel v272-23, Mesa/Vulkan e705eca833f (the desktop on the
GPU), hyprland-m5 0.57.2-5, firmware j714s16-4 (microphones, Wi-Fi power save, s2idle default), auto-brightness. Every
package was booted and tested on our J714s through `omarchy update`. Image run 46047199618, app run 46049804181 (the
first attempt hung on the macOS runner after the Recovery template built; the re-run passed). A second J714s owner was
asked to install it ([#12](https://github.com/betizzel/omarchy-m5/issues/12)).

**2026-11-27, also through `omarchy update`:** **real GPU acceleration.** Every earlier release drew the desktop on the
CPU (the pinned Mesa had no M5 Pro support); Mesa/Vulkan `e705eca833f` from the omacom edge channel runs OpenGL 4.6 and
Vulkan 1.4 on the M5 Pro's GPU (glmark2 3003 against 89 in software) and Hyprland renders on it. **Microphones** about
17 dB louder (Isaac-Duarte's asahi-audio #45), **Wi-Fi power save** on (erikwb's measurement), and **kernel v272-23**
with the M5 Pro deep sleep driver (opt-in for now; lid sleep stays s2idle) in firmware j714s16-4.

**Release 11 (2026-11-26), through `omarchy update` with [`[omarchy-m5]`](../tools/update-source/README.md) on:** kernel
v272-21 on aurora-silicon/linux main `7f00dc6bc52c` (98 merged upstream PRs since v272-20: M5 GPU submission and recovery
work, T6050 AOP ring per endpoint, N1 6 GHz networks, Thunderbolt NHI credits, deep-sleep wake fix and more; credits in
[docs/work/release-11.md](work/release-11.md)), plus auto-brightness from the light sensor (joshuaswarren's
`omarchy-brightness-auto` with `wluma`, off until `omarchy brightness auto on`). Booted on our J714s: Wi-Fi, Bluetooth,
120 Hz panel, camera, sound cards, Touch ID and s2idle pass.

**The image: [omarchy-j714s 10](https://github.com/betizzel/omarchy-m5/releases/tag/omarchy-j714s-10)** (prerelease, 2026-11-24): kernel
v272-19 on a newer aurora-silicon/linux (M5 Pro sleep work, DisplayPort and Wi-Fi fixes; 11 own patches, was 26),
firmware j714s16 (`omarchy update` works again, #34; VRR off by default, #25), Wi-Fi on WPA/WPA2 mixed routers (#30)
and a new developer signer. The camera's green light stays off on v272-19 (#33).

**Release 10's installer ran on hardware (2026-11-25):** a from-scratch install on our J714s (macOS shrunk to 160 GB, 769 GB for
Omarchy) booted, including release 10's new Stage 1. If you keep a fallback kernel, set `LIMIT_USAGE_PERCENT=50` in
`/etc/limine-snapper-sync.conf` first: otherwise the 500 MB ESP fills up and the next kernel update can't write its boot image
([details](work/release-10.md#release-10-installed-on-hardware-2026-11-25)).

[Back to the README](../README.md)
