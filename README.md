# kernel-presend-check

Build-test a Linux kernel patch series before sending it, over the kind of
configurations the 0-day kernel test robot uses, so that build failures show
up on your side instead of in a robot reply on the mailing list.

From the top of a kernel tree, on the branch to check:

```
kernel-presend-check -b <base>
```

It looks at the commits `<base>..HEAD`, finds the directories they touch and
the Kconfig symbols that build them (`obj-$(CONFIG_X)` in the directory and
parent Makefiles), and builds only those directories, with `W=1`, in:

- `allmodconfig` for every architecture with a compiler available:
  x86_64, i386, arm64, arm, s390, alpha
- `allmodconfig` built with clang, on x86
- a minimal configuration: `allnoconfig` plus `COMPILE_TEST`, the touched
  drivers and their `depends on` dependencies. Most optional subsystems are
  off there, including the ones other options select, like `CONFIG_PM`
- `allmodconfig` with each of a list of optional subsystems disabled, one at
  a time (`PM`, `PM_SLEEP`, `PM_DEVFREQ`, `OF`, `COMMON_CLK`, `REGULATOR`,
  `RESET_CONTROLLER`, `DEBUG_FS`, `THERMAL`, `ACPI` by default). An option
  that other options select can't be disabled this way: that build is
  skipped and the minimal one covers it
- random configurations, with `COMPILE_TEST` and the touched drivers forced
  on

Warnings are reported when they hit lines the series changed, so warnings
already in the tree don't hide new ones. Build errors are always reported.
It also runs `checkpatch.pl --strict` on the series, and sparse on the
gcc `allmodconfig` builds when sparse is installed and recent enough for
the tree (the kernel's `scripts/checker-valid.sh` decides). Distribution
packages are often too old: build it from
https://git.kernel.org/pub/scm/devel/sparse/sparse.git and put it in
`PATH`.

The build output of each configuration is shown as it runs, indented
under its name, and saved in `<output>/<configuration>.log`. `-q` keeps
it in the logs only.

The exit status is 0 when every build passes with no warning on changed
lines, 1 otherwise, 2 on usage errors.

## Options

```
  -b BASE     base of the series (default: @{upstream}, else HEAD~1)
  -o DIR      output directory for builds and logs
              (default: ../kpc-out-<branch>)
  -j N        parallel make jobs (default: nproc)
  -r N        number of random configurations (default: 10, 0 to skip)
  -O LIST     comma-separated options to disable one at a time
  -a LIST     comma-separated architectures among: x86_64,i386,arm64,arm,
              s390,alpha
  -s          skip the clang builds
  -k          keep going: do not stop at the first failing build
  -q          quiet: keep the build output in the logs only
  -V          print the version
```

## Compilers

- x86_64 and i386 use the host gcc. x86_64 also needs the libelf headers
  (objtool).
- arm64, arm, s390 and alpha use the first `aarch64-*-gcc`, `arm-*-gcc`,
  `s390x-*-gcc` and `alpha-*-gcc` found in `PATH` (on Debian:
  `gcc-aarch64-linux-gnu`, `gcc-arm-linux-gnueabihf`,
  `gcc-s390x-linux-gnu`, `gcc-alpha-linux-gnu`). On Debian the cross gcc
  packages conflict with `gcc-multilib`; to keep it, use the prebuilt
  compilers from https://cdn.kernel.org/pub/tools/crosstool/ instead:
  unpack them anywhere and add their `bin` directories to
  `KPC_TOOLCHAIN_PATH`. Set `KPC_TOOLCHAIN_PATH` to a colon-separated list of directories
  to search first.
- clang is used for the x86 clang build when installed. It is looked up in
  `PATH` before `KPC_TOOLCHAIN_PATH` is added, so that another clang in a
  toolchain directory is not picked up; set `KPC_CLANG` to choose one.
- Without the openssl headers, module signing is disabled in the
  configurations, since `scripts/sign-file` can't be built.

The 0-day robot builds many more architectures. The minimal configuration
catches most of what they find, since those reports usually come from
options being off rather than from the architecture itself. To
reproduce a robot report exactly, use its `reproduce` script and
`kbuild/make.cross` from https://github.com/intel/lkp-tests.

## Example

```
$ cd linux
$ KPC_TOOLCHAIN_PATH=/opt/toolchains/bin kernel-presend-check -b drm-misc/drm-misc-next -k
...
FAIL  i386-allnoconfig-min (build error, see ../kpc-out-fix/i386-allnoconfig-min.log)
  drivers/gpu/drm/panfrost/panfrost_devfreq.c:92:42: error: 'struct dev_pm_info' has no member named 'runtime_status'
  off in i386-allnoconfig-min: PM PM_SLEEP OF COMMON_CLK ...
SKIP  i386-allmodconfig-no-PM (CONFIG_PM selected by other options, see the minimal build)
...
RESULT: FAIL
```

## Wrapper for the Benetti Engineering build machine

`kernel-presend-check-beng` runs `kernel-presend-check` with that
machine's toolchains in `KPC_TOOLCHAIN_PATH`, and takes the same options:

- sparse in `/data/br-runtime-tests/tools/sparse/bin` (`KPC_SPARSE_BIN`)
- kernel.org gcc 16.2.0 for alpha and s390 in
  `/data/br-runtime-tests/crosstool/gcc-16.2.0-nolibc` (`KPC_CROSSTOOL`)
- arm and arm64 gcc from a Buildroot host directory,
  `/data/br-runtime-tests/px30-drv/panfrost/host/bin` (`KPC_ARM_BIN`)

`KPC_TOOLS` changes the `/data/br-runtime-tests` prefix of all three.
A directory that is missing is left out with a warning. Copy it as a
starting point for another machine.

## License

GPL-2.0-or-later
