(back to [[Conference calls]])

Notes on the **189th** EasyBuild conference call, Wednesday 19 Jan 2022 (16:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)



* Simon Branford (Univ. of Birmingham, UK)
* Miguel Dias Costa (Univ. of Singapore)
* Terje Kvernes (University of Oslo, Norway)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Lars Viklund (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Alexandre Strube (Jülich Supercomputer Centre, Germany)

#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.5.1 (13 Dec 2021)
  * ETA next release: in the coming days (most likely 24 Jan 2022)
* recent changes
    * **framework**
      * *bug fixes*
        * ...
      * *enhancements*
        * add support for update_build_options + enhance update_build_options to return original value ([PR #3923](https://github.com/easybuilders/easybuild-framework/pull/3923))
        * fix compatibility with Python 3.10 ([PR #3926](https://github.com/easybuilders/easybuild-framework/pull/3926))
          * a significant effort will be needed to stop relying on `distutils` modules (`LooseVersion`, ...), which is deprecated in Python 3.10 and will be removed in Python 3.12; see https://www.python.org/dev/peps/pep-0632/
        * enhance get_cpu_architecture and get_cpu_family to be aware of RISC-V ([PR #3931](https://github.com/easybuilders/easybuild-framework/pull/3931))
        * make intelfftw toolchain component aware of GCCcore ([PR #3929](https://github.com/easybuilders/easybuild-framework/pull/3929))
        * also take `/etc/os-release` into account in `get_os_name` and `get_os_version` ([PR #3930](https://github.com/easybuilders/easybuild-framework/pull/3930))
          * fixes OS name/version in output of `eb --show-system-info` for Gentoo, openSUSE Leap, etc.
      * *changes*
        * deprecate use of patch files that don't have a filename ending with `.patch` ([PR #3920](https://github.com/easybuilders/easybuild-framework/pull/3920))
    * **easyblocks**
      * *bug fixes*
        * fix quotes in definition of default platform macro and enhance sanity check in GATE easyblock ([PR #2645](https://github.com/easybuilders/easybuild-easyblocks/pull/2645))
        * avoid excessively long shebang line in compile script for WRF ([PR #2648](https://github.com/easybuilders/easybuild-easyblocks/pull/2648))
        * fix checking of Intel Fortran compiler version in CP2K easyblock for recent toolchains ([PR #2651](https://github.com/easybuilders/easybuild-easyblocks/pull/2651))
      * *enhancements*
        * convert version numbers to stricly numerical in Siesta easyblock ([PR #2553](https://github.com/easybuilders/easybuild-easyblocks/pull/2553))
        * update Libint easyblock for LibInt v2.7.0 which requires configuring via CMake ([PR #2650](https://github.com/easybuilders/easybuild-easyblocks/pull/2650))
        * add sanity check command for Bazel ([PR #2653](https://github.com/easybuilders/easybuild-easyblocks/pull/2653))
        * add support for enabling sanity checks for specific components in the `Bundle` easyblock ([PR #2649](https://github.com/easybuilders/easybuild-easyblocks/pull/2649))
        * add util subdirectory to $PATH for WPS ([PR #2658](https://github.com/easybuilders/easybuild-easyblocks/pull/2658))
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * **~XXX** easyconfig PRs merged since last conf call!
      * *bug fixes*
        * fix checksum and versions of annovar v20191024 ([PR #14579](https://github.com/easybuilders/easybuild-easyconfigs/pull/14579))
      * *enhancements*
        * bundle LAPACKE with FlexiBLAS 3.0.4 ([PR #14591](https://github.com/easybuilders/easybuild-easyconfigs/pull/14591))
          * required for EIGENSOFT (see [PR #14592](https://github.com/easybuilders/easybuild-easyconfigs/pull/14592))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * Bazel 3.7.2 w/ `GCCcore/11.2.0` ([PR #14654](https://github.com/easybuilders/easybuild-easyconfigs/pull/14654) + [PR #14734](https://github.com/easybuilders/easybuild-easyconfigs/pull/14734))
      * changes
        * ...
    * **framework**
      * *reported bugs / bug fixes*
        * enhance RPATH wrappers to avoid duplicate/useless entries ([issue #3534](https://github.com/easybuilders/easybuild-framework/issues/3534))
        * CI test '`test_toy_lock_cleanup_signals`' occassionally fails ([issue #3924](https://github.com/easybuilders/easybuild-framework/issues/3924))
      * *enhancements*
        * extend option `--hidden` to keep correct module name (not prefixing with dot) ([issue #3922](https://github.com/easybuilders/easybuild-framework/issues/3922))
        * extend framework to enable modules to ship RPATH wrappers ([issue #3918](https://github.com/easybuilders/easybuild-framework/issues/3918))
        * support for searching for extensions (`--search-ext`?) ([issue #3901](https://github.com/easybuilders/easybuild-framework/issues/3901))
      * *changes*
        * ...
    * **easyblocks**
      * bug fixes
        * *(nothing major)*
      * enhancements
        * install and load RPATH wrappers in GCCcore module **(WIP)** ([PR #2638](https://github.com/easybuilders/easybuild-easyblocks/pull/2638))
          * current implementation is a proof-of-concept, several changes in framework required to be implemented cleanly (see [issue #3918](https://github.com/easybuilders/easybuild-framework/issues/3918))
        * update Mathematica easyblock for version 13 ([PR #2652](https://github.com/easybuilders/easybuild-easyblocks/pull/2652))
        * update NAMD easyblock to allow non-system csh ([PR #2654](https://github.com/easybuilders/easybuild-easyblocks/pull/2654))
        * set CUDA target architecture(s) for GROMACS based on `cuda_cc_semicolon_sep` template value ([PR #2655](https://github.com/easybuilders/easybuild-easyblocks/pull/2655))
        * enhance CUDA easyblock to create version independent pkgconfig files ([PR #2656](https://github.com/easybuilders/easybuild-easyblocks/pull/2656))
      * *changes*
        *  set cairo as default bitmaptype for `R` in `etc/Rprofile.site` ([PR #2647](https://github.com/easybuilders/easybuild-easyblocks/issues/2647))
    * **easyconfigs**
      * bug fixes
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * AlphaFold v2.1.1 with `foss/2021a` ([PR #14500](https://github.com/easybuilders/easybuild-easyconfigs/pull/14500))
        * ...
      * changes
        * ...

### Q&A

* ...