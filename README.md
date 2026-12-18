# G770F Kernel — KernelSU Next + SUSFS (Updated)

A custom kernel for the **Samsung Galaxy S10 Lite (SM-G770F)**, based on
[Erumyuna's original kernel source][erumyuna-xda] and updated with a
newer **KernelSU Next** and **SUSFS**.

Linux **4.14.190**, defconfig `r5q_eur_open_defconfig`.

[erumyuna-xda]: https://xdaforums.com/t/kernel-integrated-kernel-with-kernelsu-next-and-susfs.4732591/

## What's changed from the original

The base kernel, device support, and overall structure are Erumyuna's
work. This repo upgrades the root/hiding stack on top of it:

| | Original | This repo |
|---|---|---|
| KernelSU Next | 12490 | **33225** (`sidex15/KernelSU-Next`, `legacy-susfs-v2` branch) |
| SUSFS | v1.5.5 | **v2.1.0** |

To do this, the old KernelSU Next hooks and SUSFS v1.5.5 code were
removed, the new SUSFS v2.1.0 patch was applied and adapted to this
kernel's layout, and the new fork's hooks were wired in across
`fs/exec.c`, `fs/open.c`, `fs/read_write.c`, `fs/stat.c`, and
`drivers/input/input.c`.

A SELinux rule-injection deadlock in the new KernelSU Next fork (it
would hang the kernel on boot whenever Zygisk added its own SELinux
rules) was found and fixed; see `patches/`.

## Sources

- [Samsung Open Source](https://opensource.samsung.com/main) — stock kernel source reference
- [KernelSU-Next (legacy-susfs-v2)](https://github.com/sidex15/KernelSU-Next) — root/kernel integration
- [SUSFS4KSU](https://gitlab.com/simonpunk/susfs4ksu/-/tree/kernel-4.14) — original SUSFS, used to identify and remove the old v1.5.5 code
- [SUSFS v2.1.0 patch + hook script (NonGKI_Kernel_Build_2nd)](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) — the actual SUSFS 2.1.0 patch applied in this repo
- [AnyKernel3](https://github.com/osm0sis/AnyKernel3) — flashable zip template
- Compiled with Clang `clang-r383902b` (Google's prebuilt, used as a substitute for Qualcomm's Clang 10) and GCC 4.9 ([LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9](https://github.com/LineageOS/android_prebuilts_gcc_linux-x86_aarch64_aarch64-linux-android-4.9))

## Installing

Flashable builds (TWRP zip, `boot.img`, Odin `.tar.md5`) are published
on the [Releases][releases] page, and in the [XDA thread][xda-thread].

[releases]: https://github.com/MEZHH/G770F-Kernel-KSUN-SUSFS/releases
[xda-thread]: #

After flashing, install the matching **KernelSU Next manager v3.4.0**
(not a newer version — the manager and kernel versions must match).

## Building from source

```
./build_kernel.sh
```

Requires the GCC 4.9 and Clang 10/11 toolchains for `arm64` (not
included in this repo; see `build_kernel.sh` for the expected paths).

KernelSU-Next is included as a submodule pinned to the
`legacy-susfs-v2` branch. After cloning:

```
git submodule update --init --recursive
```

Then apply the SELinux deadlock fix on top:

```
cd KernelSU-Next
git apply ../patches/0001-fix-selinux-setuid-deadlock.patch
```

## Known issues

- KernelSU Next manager versions newer than v3.4.0 (e.g. v3.4.2) will
  report a version mismatch, since this kernel is built against the
  33225 driver code. A manager update alone will not fix this; the
  kernel would need to be rebuilt against newer KernelSU Next source.

## Credits

- **Erumyuna** — original kernel source and groundwork for this
  device ([XDA thread][erumyuna-xda]).
- **sidex15** — `KernelSU-Next` `legacy-susfs-v2` fork.
- **simonpunk** — original SUSFS.
- **Claude (Anthropic)** — helped build, debug, and package this
  update.

## License

GPL-2.0, as inherited from the Linux kernel and the original source.
See `COPYING`.
