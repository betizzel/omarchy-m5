# PipeWire with alarm-aurora's speaker patches

Arch Linux ARM's `extra/pipewire` recipe (archlinuxarm/PKGBUILDs 08b2e14d, 1:1.6.12-1) with
aurora-silicon/alarm-aurora `packages/pipewire` patches 1000-1016 (1000-1015 at 31db547914, 1016 at ed6d74c) and its
`pipewire-speaker-graph=3` provide on `pipewire-audio`, unchanged. alarm-aurora carries them on
1.6.11-2.6; all 17 apply to 1.6.12. pkgrel 1.6 sorts above ALARM's 1.6.12-1.

speakerguardd-v2 1.0.0alpha.2 (`../speakerguardd-v2-upstream`) depends on
`pipewire-speaker-graph>=3`, which only this build provides.

Ran on our J714s 2026-12-11 and 2026-12-12 (kernels v272-28 and v272-29, pkgrel 1.5) and 2026-12-19
(v272-31, pkgrel 1.6): sgv2's protected graph
and voicing sink, speaker playback, the microphone.

## Maintenance

[omarchy-m5] sits above ALARM's repositories, so with the repository on, `omarchy update` takes
every PipeWire split from us. ALARM's next PipeWire is hidden until we rebuild it here: port
ALARM's new recipe, keep alarm-aurora's patches and provide, raise to `<ALARM pkgrel>.5`, and
publish every split together (the splits depend on each other's exact version). `watch.sh` watches
`archlinuxarm/PKGBUILDs` `extra/pipewire` and alarm-aurora for this.

Build: in the arm64 container on ush, `makepkg` as a user, with the recipe's makedepends.
