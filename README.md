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
  x86_64, i386, arm64, arm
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
`allmodconfig` builds when sparse is installed.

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
  -a LIST     comma-separated architectures among: x86_64,i386,arm64,arm
  -s          skip the clang builds
  -k          keep going: do not stop at the first failing build
  -V          print the version
```

## Compilers

- x86_64 and i386 use the host gcc. x86_64 also needs the libelf headers
  (objtool).
- arm64 and arm use the first `aarch64-*-gcc` and `arm-*-gcc` found in
  `PATH`. Set `KPC_TOOLCHAIN_PATH` to a colon-separated list of directories
  to search first.
- clang is used for the x86 clang build when installed. It is looked up in
  `PATH` before `KPC_TOOLCHAIN_PATH` is added, so that another clang in a
  toolchain directory is not picked up; set `KPC_CLANG` to choose one.
- Without the openssl headers, module signing is disabled in the
  configurations, since `scripts/sign-file` can't be built.

The 0-day robot also builds architectures like s390 and alpha. The minimal
configuration catches most of what they find, since those reports usually
come from options being off rather than from the architecture itself. To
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

## License

GPL-2.0-or-later
