# hisense-a9-kernel

Mainline Linux support for the Hisense A9 (HLTE556N, SM6115), as a patch series
on top of upstream **Linux v7.2.10** (one snapshot; no private history).

* `scripts/mainline/kernel/`: patch series, configs, bring-up build and initramfs.
* `scripts/mainline/`: external modules and their build dependencies, including
  USB compatibility, battery R131, audio, camera, fingerprint, frontlight and DRM.
* `scripts/mainline/kernel/rc1/`: retained R93 configuration and source lineage.
* `scripts/mainline/kernel/rc1g/`: clean Image/module/DT rebuild and offline swap
  recipe with pinned toolchain and two-run comparison; see its README for status.
* `docs/los24-corresponding-source.md`: exact shipped-artifact evidence, patch
  ordering and unresolved corresponding-source requirements. Read before building.

The generic build script is a bring-up recipe; it is not an authenticated full
rebuild of the retained-object R93 kernel. Do not distribute that binary on the
strength of this export until the documented closure gaps are resolved.

**LineageOS 24 RC2:** the kernel (`Image.gz`) and the 103 modules shipped with
RC2 are built from this tree by `scripts/mainline/kernel/rc2/build.py` (the RC1-G
clean source plus the files of `rc2/overlay/` and `rc2/kernel.config`; recipe and
build command in `scripts/mainline/kernel/rc2/README.md`), at tag `los24-rc2`. The kit's `kernel/build-result.json` names the
commit. The kernel inside the RC2 `recovery.img` is Hisense's own stock 4.19.157
binary, not built here, and is not covered by this repository.

Firmware (GPU, Venus, ADSP, Wi-Fi, Bluetooth) and the E Ink waveform are not
included; extract them from your own phone. Licence: GPL-2.0-only (COPYING).
