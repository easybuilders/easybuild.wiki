(back to [[Conference calls]])

Notes on the **206th** EasyBuild conference call, Wednesday 28 September 2022 (15:00 UTC)

#### Attendees

List of attendees (14):

* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Kurt Lust (UAntwerpen & LUST)
* Thomas Hayward-Schneider (Max Planck Institute for Plasma Physics, Germany)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sebastien Moretti (SIB, Switzerland)
* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Alan O'Cais (CECAM)
* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Caspar van Leeuwen (SURFsara, Netherlands)
* Davide Vanzo (Microsoft Azure)
* Alexander Grund (TU Dresden, Germany)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* how to communicate that some software packages have been replaced going forward (pkg-config, GTK+, ...)
* NVHPC toolchains
* FFmpeg and GLEW dep conflicts
* backwards-incompatible changes being considered for EasyBuild v5.0
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.6.1 (12 Sept 2022)
  * ETA next release (EasyBuild v4.6.2?): by end of Oct?
* progress on problems with older Intel MPI versions on RHEL 8.6 (see [issue #15651](https://github.com/easybuilders/easybuild-easyconfigs/issues/15651))
   * Should be fixed with updating to `kernel-4.18.0-372.26.1.el8_6.x86_64.rpm`
* recent changes
    * **framework**
      * *bug fixes*
        * Checksum checking [PR #4076](https://github.com/easybuilders/easybuild-framework/pull/4076)
        * Various fixes to scripts
        * ensure we call `EasyBlock.patch_step` for `postinstallpatches` ([PR #4063](https://github.com/easybuilders/easybuild-framework/pull/4063))
        * fix leaked stty handle ([PR #4066](https://github.com/easybuilders/easybuild-framework/pull/4066))
        * fix type-checking of patches to allow dict values ([PR #4070](https://github.com/easybuilders/easybuild-framework/pull/4070))
      * *enhancements*
        * run `python` in the same process as `eb` wrapper script by using `exec` ([PR #4048](https://github.com/easybuilders/easybuild-framework/pull/4048)
        * update CI workflows to use Ubuntu 20.04 (since Ubuntu 18.04 is deprecated) ([PR #4064](https://github.com/easybuilders/easybuild-framework/pull/4064))
          * breaks container tests because `yum` can no longer be installed easily in Ubuntu 20.04 via `apt`...
      * *changes*
        * ...
    * **easyblocks**
      * *bug fixes*
        * Fix non-cuda builds of SuiteSparse [PR #2790](https://github.com/easybuilders/easybuild-easyblocks/pull/2790)
        * don't enable building of `ld.gold` when installing binutils on a RISC-V system + don't configure GCC to use gold as default linker on a RISC-V system ([PR #2780](https://github.com/easybuilders/easybuild-easyblocks/pull/2780))
        * add and fix patches for PyTorch 1.9.0 on POWER ([PR #15919](https://github.com/easybuilders/easybuild-easyconfigs/pull/15919))
        * use versioned syms in system level ncurses ([PR #16064](https://github.com/easybuilders/easybuild-easyconfigs/pull/16064))
        * fix checksum for Stacks v2.62 (due to silent re-release without version bump) ([PR #16134](https://github.com/easybuilders/easybuild-easyconfigs/pull/16134))
        * fix libsanitzer for glibc 2.36 to build GCCcore 11.3.0 ([PR #16145](https://github.com/easybuilders/easybuild-easyconfigs/pull/16145))
        * ...
      * *enhancements*
        * use `det_cmake_version` function to determine `CMake` version in `CMakeMake` generic easyblock ([PR 2772](https://github.com/easybuilders/easybuild-easyblocks/pull/2772))
      * *updates*
        * Add python support to ESM [PR R2789](https://github.com/easybuilders/easybuild-easyblocks/pull/2789)
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *Probably a whole bunch of merge easyconfigs since last conf call*
      * *bug fixes*
        * add libffi and elfutils as dependency for Clang v11.0.1 + v12.0.1 ([PR #15935](https://github.com/easybuilders/easybuild-easyconfigs/pull/15935))
          * should also be fixed for other Clang easyconfigs
        * remove modextrapaths to add top-level install directory to $PATH for InterProScan v5.55-88.0 (now done by default by Binary easyblock) ([PR #16167](https://github.com/easybuilders/easybuild-easyconfigs/pull/16167))
        * fix top level Makefile for AmberTools 20/21 ([PR #16150](https://github.com/easybuilders/easybuild-easyconfigs/pull/16150), [PR #16151](https://github.com/easybuilders/easybuild-easyconfigs/pull/16151), [PR #16152](https://github.com/easybuilders/easybuild-easyconfigs/pull/16152))
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * simplify AlphaFold foss/2021a easyconfigs by using a fleshed out patched OpenMM dependency ([PR #15981](https://github.com/easybuilders/easybuild-easyconfigs/pull/15981))
        * use OpenJDK for Java 8 ([PR #16062](https://github.com/easybuilders/easybuild-easyconfigs/pull/16062))
        * drop HDF5 from 1.13.1 to 1.12.2 ([PR #16153](https://github.com/easybuilders/easybuild-easyconfigs/pull/16153))
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * issues with -xHOST/-march=native on AMD [issue #3793](https://github.com/easybuilders/easybuild-framework/issues/3793)
      * *enhancements*
        * add support for easystack file that contains easyconfig filenames + implement parsing of configuration options ([PR #4021](https://github.com/easybuilders/easybuild-framework/pull/4021))
        * adding support for the use of `--from-pr` _and other options) in easystack files  ([WIP PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
      * *changes*
        * print potential errors after running a command only once ([PR #4065](https://github.com/easybuilders/easybuild-framework/pull/4065))
        * fix `run_cmd` error handling ([PR #4067](https://github.com/easybuilders/easybuild-framework/pull/4067))
    * **easyblocks**
      * bug reports/fixes
        * ...
      * enhancements
        * ...
      * *updates*
        * ...
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * **close to 700 open easyconfig PRs...**
      * bug fixes
        * fix OpenBLAS 0.3.15 patch to correctly set the CPU core type for Tiger Lake ([PR #15845](https://github.com/easybuilders/easybuild-easyconfigs/pull/15845))
        * make sure that InterProScan installation directory is writable before creating symlink to data in InterProScan_data easyconfig ([PR #16169](https://github.com/easybuilders/easybuild-easyconfigs/pull/16169))
        * versioned syms for ncurses non-SYSTEM level [PR #16270](https://github.com/easybuilders/easybuild-easyconfigs/pull/16270)
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
      * changes
        * inconsistent use of versionsuffix for Java ([issue #16038](https://github.com/easybuilders/easybuild-easyconfigs/issues/16038))

### Should we start requiring use of SYSTEM instead of "True" in system level deps?

* SYSTEM variable has been usable for some time, just the CI tests that were not happy with it. Should we now start enforcing it?

### How to communicate that some software packages have been replaced going forward (pkg-config, GTK+, ...)

* make easyconfigs test suite complain in PRs
* also add comment in easyconfigs?
* README in easyconfigs directory for that software
* also in documentation? (and refer to that from everywhere)
* other cases: util-linux, texinfo (makeinfo), numpy/scipy/pandas now in SciPy-bundle, ...
* Add info into `--check-contrib`?
* PR's are welcome to get this started.

### NVHPC toolchains

* cfr. https://github.com/easybuilders/easybuild-easyconfigs/issues/16066
* Add CUDA as versionsuffix to NVHPC easyconfigs, to make it clear which CUDA is being used
* drop `nvompic` in favor of `nvompi` + `CUDA` (similar to recent `foss` + CUDA)
* should current `NVHPC` be renamed (to `nv-compilers`) so we can use `nvhpc` as toolchain name for a *full* toolchain?
* or use `nvoff` as full toolchain name?
  * `nv` for NVHPC, `o` for `OpenMPI`, `ff` for FlexiBLAS + FFTW
* should `NVHPC` that is used in a toolchain be named `nv-compilers`, while also keeping `NVHPC` modules stand-alone?
* Bart has worked on getting all the remaining toolchain stuff built. Libtool was a pain. Work is in progress.

### Backwards-incompatible changes being considered for EasyBuild v5.0

* see https://hackmd.io/y62KL_v4SwGfOmKtUxHxVQ

### Q&A

* Jörg wanted feedback on progress on https://github.com/easybuilders/easybuild-easyblocks/pull/2791 and got some.