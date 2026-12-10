AnyKernel3 for Xiaomi REDMI Turbo 4 Pro / POCO F7 (SM8735 onyx)
================================================================

Scripts: upstream osm0sis/AnyKernel3 @ 41f04bd (2026-10-27)
Binaries: aarch64 builds

Scripts were refreshed from upstream 020dfec to 41f04bd on 2026-12-07
(ak3-core.sh, update-binary, updater-script). The seven binaries are still
the aarch64 set brought over from kernel_xiaomi_sm8735 (android15-6.6 @
6.6.82); all seven were verified to report "ARM aarch64". anykernel.sh stays
device-specific (see Device setup below).

--------------------------------------------------------------------------
ARCHITECTURE: DO NOT "update" tools/ from upstream master
--------------------------------------------------------------------------

Upstream's repository ships **ARM (32-bit)** builds only. From its README:

  "The AK3 repo includes current ARM builds of magiskboot, magiskpolicy,
   lptools_static, httools_static, fec, snapshotupdater_static and busybox by
   default to keep the basic package small. Builds for other architectures and
   optional binaries (see below) are available from the latest Magisk zip, or
   my latest AIK-mobile and FlashIt packages"

Running `git pull` / copying tools/ from upstream master therefore replaces the
aarch64 binaries with 32-bit ARM ones. That happened once and broke flashing:

  * SM8735 is an ARMv9.2-A SoC (Cortex-X4 + Cortex-A720 all-big-core) and does not
    execute AArch32 code (EL0 AArch32 dropped in hardware), so every
    binary in tools/ fails with "exec format error".
  * The failure is not subtle under KernelSU managers. BakaSU's built-in AK3
    flasher (userspace/ksud/src/anykernel3.rs) injects

        cp -f '<BIN>/mkbootfs' "$AKHOME/tools/mkbootfs" || exit 1;

    at the "chmod -R 755 tools bin;" marker in update-binary. Because that
    marker sits after "$bb " in setup_bb(), the injection expands to

        $bb cp -f ... || exit 1;

    with $bb = tools/busybox. A 32-bit busybox cannot exec, the `|| exit 1`
    fires, and the install aborts immediately.

--------------------------------------------------------------------------
What to update and what not to
--------------------------------------------------------------------------

Safe to take from upstream master:
  - tools/ak3-core.sh
  - META-INF/com/google/android/update-binary
  - META-INF/com/google/android/updater-script

Never take from upstream master:
  - anykernel.sh -- device setup and the slot-aware init_boot path live in ours

Must NOT be taken from upstream master (arch must stay aarch64):
  - tools/busybox, tools/magiskboot, tools/magiskpolicy,
    tools/fec, tools/httools_static, tools/lptools_static,
    tools/snapshotupdater_static

To refresh those, take the aarch64 builds from a Magisk release or from
osm0sis's AIK-mobile / FlashIt packages, then verify with:

    file tools/*

Every ELF should report "ARM aarch64". Note that upstream's arch detection in
setup_bb() only looks for tools/x86 and tools/arm, so the aarch64 binaries must
live directly in tools/ -- there is no tools/arm64 fallback.

Compatibility check: upstream 41f04bd switched AVB signing to
`magiskboot sign-avb1`, which our aarch64 magiskboot does not implement, and
dropped the ChromeOS `touch chromeos` marker (the futility path itself
remains in ak3-core.sh, gated on `$BIN/futility` plus a `$BIN/chromeos`
directory being present). Our package carries no `avb/`,
`chromeos/` or `futility`, so those paths are dormant and current flashing is
unaffected. Before ever bundling AVB/ChromeOS keys, upgrade the binaries to an
aarch64 Magisk build that supports those subcommands.

--------------------------------------------------------------------------
Device setup
--------------------------------------------------------------------------

anykernel.sh keeps do.devicecheck=0 for a device-agnostic GKI Image, and picks
the install path by whether the device has an init_boot partition:

    init_boot present -> split_boot + flash_boot   (kernel half only)
    otherwise         -> dump_boot  + write_boot

kernel.string is a fallback; build-onyx.yml overwrites it at package time with
the real release string.

The init_boot test is deliberately slot-aware: it checks four by-name paths
(with and without `$SLOT`, under both by-name parents) with `-e`, because
upstream's template is generic and has no equivalent "init_boot exists -> flash
only the kernel half" branch (its auto-split also needs vendor_kernel_boot plus
dtb/vendor_ramdisk, which this package does not carry). Hardcoding `_a` or
testing only `-L` made slot-b and plain-node devices fall into dump_boot and
abort on "No ramdisk found to unpack".
