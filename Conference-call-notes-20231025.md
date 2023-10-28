(back to [[Conference calls]])

Notes on the **232nd** EasyBuild conference call, Wednesday 25 Oct 2023 (15:00 UTC)

#### Attendees

List of attendees (7):

* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen, Belgium + LUMI User Support Team)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Alexandre Strube (JSC, Geermany)

#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* latest EasyBuild release: 4.8.1 (11 Sept 2023)
  * ETA for next EasyBuild release: end of Oct'23
      * Kenneth is working on preparing release as we speak...
  * ETA for EasyBuild 5.0 release: by the end of 2023 (?)
      * started doing short sprint meetings, each Monday at 10:00 CEST to set next 5 goals to tackle that week
* easyconfigs merge sprint
    * done Mon 23 Oct'23
    * started at ~792 open easyconfig PRs
    * ended with ~720 open easyconfig PRs
    * there may be another easyconfigs merge sprint this year (early Dec?)
* recent changes
    * **docs** *(merged PRs)*
		*  document policy on supported toolchain generations (PRs [#200](https://github.com/easybuilders/easybuild-docs/pull/200) + [#216](https://github.com/easybuilders/easybuild-docs/pull/216))
			*  see https://docs.easybuild.io/policies/toolchains
        * bump EasyBuild version in docs ([PR #216](https://github.com/easybuilders/easybuild-docs/pull/218))
			* how can we avoid making this mistake again?
		* fix all typos to make test suite happy ([PR #214](https://github.com/easybuilders/easybuild-docs/pull/214))
			* see also [framework PR #4352](https://github.com/easybuilders/easybuild-framework/pull/4352)
		* review of "Tracing progress" ([PR #205](https://github.com/easybuilders/easybuild-docs/pull/205)) and "Wrapping dependencies" ([PR #217](https://github.com/easybuilders/easybuild-docs/pull/217)) pages
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * improve error reporting for failing shell commands (and EasyBuild crashes) ([PR #4351](https://github.com/easybuilders/easybuild-framework/pull/4351))
        * use 5.0.x branch for easyblocks + easyconfigs in CI workflows (for now) ([PR #4358](https://github.com/easybuilders/easybuild-framework/pull/4358))
  	    * take into account that `VERBOSE_VERSION` imported from `easybuild.easyblocks` is now a string value ([PR #4357](https://github.com/easybuilders/easybuild-framework/pull/4357))
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
 		* don't blindly overwrite `-Dccflags` + honour `preconfigopts` in Perl easyblock ([PR #3010](https://github.com/easybuilders/easybuild-easyblocks/pull/3010))
        *  fix `CMAKE_PREFIX_PATH` in imkl easyblock ([PR #3021](https://github.com/easybuilders/easybuild-easyblocks/pull/3021))
      * *updates*
        * ...
      * *changes*
        * ...
      * new easyblocks
        * ... 
      * *EasyBuild 5.0* (to `5.0.x` branch)
        *  use `LooseVersion` from `easybuild.tools` in all easyblocks ([PR #3018](https://github.com/easybuilders/easybuild-easyblocks/pull/3018))
        * don't auto-enable use of `-DSCOTCH_PTHREAD` when using MPI library other than Intel MPI in SCOTCH easyblock ([PR #3019](https://github.com/easybuilders/easybuild-easyblocks/pull/3019))
    * **easyconfigs** *(merged PRs)*
      * ***over 100** easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * make sure Python dependency included for ESPResSo is actually used by specifying `-DPYTHON_EXECUTABLE` ([PR #18963](https://github.com/easybuilders/easybuild-easyconfigs/pull/18963))
        * `CMakeMake` should be setting `-DPython_EXECUTABLE` & co (in EasyBuild 5.0)?
        *  only add tbb as dependency in recent LAMMPS easyconfigs when installing on x86_64 ([PR #19000](https://github.com/easybuilders/easybuild-easyconfigs/pull/19000))
        *  detect the correct Python for vcflib ([PR #19001](https://github.com/easybuilders/easybuild-easyconfigs/pull/19001))
        *  fix invalid pointer access in UCX 1.11-1.14 ([PR #19023](https://github.com/easybuilders/easybuild-easyconfigs/pull/19023))
        *  disable threadedmpi in recent SCOTCH easyconfigs using gompi toolchain ([PR #19024](https://github.com/easybuilders/easybuild-easyconfigs/pull/19024))
        *  fix pybind11 incompatibility with some CUDA versions and add Catch2 dependency for tests ([PR #19047](https://github.com/easybuilders/easybuild-easyconfigs/pull/19047))
        *   add missing GSL dependency for casacore 3.4.0 ([PR #19042](https://github.com/easybuilders/easybuild-easyconfigs/pull/19042))
      * *enhancements*
        *  add patch for LIBSVM 3.30 to pass $CFLAGS + $LDFLAGS and run tests ([PR #18454](https://github.com/easybuilders/easybuild-easyconfigs/pull/18454))
        * add patch to improve CUDA 11 compatibility of `GCCcore/12.2.0` + `GCCcore/12.3.0` ([PR #18854](https://github.com/easybuilders/easybuild-easyconfigs/pull/18854))
        *  don't disable building of third and fourth derivates in libxc 6.1.0 ([PR #18467](https://github.com/easybuilders/easybuild-easyconfigs/pull/18467))
        *  add patches to build Qt5 5.15.10 with Python 3 instead of Python 2.7 ([PR #19045](https://github.com/easybuilders/easybuild-easyconfigs/pull/19045))
      * *(noteworthy) new software*
        * ...
      * *noteworthy software updates*
        * Mesa w/ `GCCcore/13.2.0` ([PR #19057](https://github.com/easybuilders/easybuild-easyconfigs/pull/19057))
        * X11 w/ `GCCcore/13.2.0` ([PR #19056](https://github.com/easybuilders/easybuild-easyconfigs/pull/19056))
        * Rust w/ `GCCcore/13.2.0` ([PR #19052](https://github.com/easybuilders/easybuild-easyconfigs/pull/19052))
        * Perl-bundle-CPAN w/ `GCCcore/13.2.0` ([PR #19037](https://github.com/easybuilders/easybuild-easyconfigs/pull/19037))
        * PyTorch-bundle 1.13.1 w/ `foss/2022a` ([PR #19015](https://github.com/easybuilders/easybuild-easyconfigs/pull/19015))
      * changes
        * move ASE from `foss/2023a` to `gfbf/2023a` ([PR #19040](https://github.com/easybuilders/easybuild-easyconfigs/pull/19040))
        * rename ACT to Artemis (PR #18382](https://github.com/easybuilders/easybuild-easyconfigs/pull/18382))
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * scripts to archive easyconfigs ([PR #18934](https://github.com/easybuilders/easybuild-easyconfigs/pull/18934))
          * remove old archived easyconfigs (EasyBuild 4.x archive) ([PR #18982](https://github.com/easybuilders/easybuild-easyconfigs/pull/18982))
          * remove executable flag from easyconfigs ([PR #19059](https://github.com/easybuilders/easybuild-easyconfigs/pull/19059))
          * Unit tests: use more recent easyconfigs in checks for `--search` ([PR #18995](https://github.com/easybuilders/easybuild-easyconfigs/pull/18995))
          * archive easyconfigs using a deprecated toolchain (PRs [#18984](https://github.com/easybuilders/easybuild-easyconfigs/pull/18984), [#18989](https://github.com/easybuilders/easybuild-easyconfigs/pull/18989), [#18990](https://github.com/easybuilders/easybuild-easyconfigs/pull/18990), [#18991](https://github.com/easybuilders/easybuild-easyconfigs/pull/18991), [#18992](https://github.com/easybuilders/easybuild-easyconfigs/pull/18992), [#18993](https://github.com/easybuilders/easybuild-easyconfigs/pull/18993), [#19002](https://github.com/easybuilders/easybuild-easyconfigs/pull/19002), [#19004](https://github.com/easybuilders/easybuild-easyconfigs/pull/19004), [#19005](https://github.com/easybuilders/easybuild-easyconfigs/pull/19005), [#19008](https://github.com/easybuilders/easybuild-easyconfigs/pull/19008), [#19013](https://github.com/easybuilders/easybuild-easyconfigs/pull/19013))
* work-in-progress
    * **docs** *(open PRs + issues)*
        * project board to perform yearly review cycle of all documentation pages: https://github.com/orgs/easybuilders/projects/17/views/1
        * ...
    * **framework** *(open PRs + issues)*
      * *reported bugs / bug fixes*
        * add optimal optimization flags for Intel compilers on AMD CPUs ([issue #3793](https://github.com/easybuilders/easybuild-framework/issues/3793))
            * for AMD Genoa, we don't want to use `-mavx2` since then we won't get AVX-512 instructions
      * *enhancements*
        *  add `sysroot` template value ([PR #4359](https://github.com/easybuilders/easybuild-framework/pull/4359))
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
          *  change `run_shell_cmd` to always store command output in temporary file(s) + pass `RunShellCmdResult` instance to `RunShellCmdError` ([PR #4356](https://github.com/easybuilders/easybuild-framework/pull/4356))
			  *  needs work to fix broken tests
		  * see also [EasyBuild 5.0 sync meeting notes](https://hackmd.io/tZtz6vMmRfGL6N9Rf__OEA?view)
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
            * see also [easyconfigs PR #18789](https://github.com/easybuilders/easybuild-easyconfigs/pull/18789)
        * fix `--sanity-check-only` and `--module-only` for UCX plugins ([PR #3007](https://github.com/easybuilders/easybuild-easyblocks/pull/3007))
            * nice example of how to make easyblocks compatible with `--sanity-check-only` and `--module-only`
        *  fix the blas/lapack name passed to meson when building scipy with MKL ([PR #3024](https://github.com/easybuilders/easybuild-easyblocks/pull/3024))
      * enhancements
        * ...
      * *updates*
        * update WRF easyblock to correctly determine `wrf_subdir` for version >= 4.5.1 ([PR #2997](https://github.com/easybuilders/easybuild-easyblocks/pull/2997))
            * see also [easyconfigs PR #18741](https://github.com/easybuilders/easybuild-easyconfigs/pull/18741)
		* update sanity check in wxPython easyblock for version 4.2.0 ([PR #3023](https://github.com/easybuilders/easybuild-easyblocks/pull/3023))
      * new easyblocks
        * new custom easyblocks for Spparks and Stitch ([PR #2948](https://github.com/easybuilders/easybuild-easyblocks/pull/2948))
        * add generic `CargoPythonBundle` easyblock ([PR #2964](https://github.com/easybuilders/easybuild-easyblocks/pull/2964))
        * add new easyblock for HPCC and adapt HPL easyblock ([PR #3009](https://github.com/easybuilders/easybuild-easyblocks/pull/3009))
        *  new easyblock for PALM ([PR #3020](https://github.com/easybuilders/easybuild-easyblocks/pull/3020))
      * *changes*
        * Install only SuiteSparse libraries with make install ([PR #3004](https://github.com/easybuilders/easybuild-easyblocks/pull/3004))
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * enable `download_dep_fail`, `use_pip`, `sanity_pip_check` by default in `PythonPackage` easyblock ([PR #3022](https://github.com/easybuilders/easybuild-easyblocks/pull/3022))
    * **easyconfigs** *(open PRs + issues)*
      * bug fixes/reports
        * remove duplicated PYTHONPATH module entries ([PR #13385](https://github.com/easybuilders/easybuild-easyconfigs/pull/13385))
      * enhancements
        * also run easyconfigs test suite with Python 3.11 ([PR #18009](https://github.com/easybuilders/easybuild-easyconfigs/pull/18009))
        * requires rename of CVS easyconfigs (see [PR #18985](https://github.com/easybuilders/easybuild-easyconfigs/pull/18985))
		* add test for duplicate PYTHONPATH in modextrapaths ([PR #19061](https://github.com/easybuilders/easybuild-easyconfigs/pull/19061))
      * *new software*
        * ...
      * *noteworthy software updates*
        * PETSc 3.19.4 w/ `foss/2023a` ([PR #18608](https://github.com/easybuilders/easybuild-easyconfigs/pull/18608))
        * PyTorch v1.13.1 w/ `foss/2022b` + CUDA 11.7.0 ([PR #18853](https://github.com/easybuilders/easybuild-easyconfigs/pull/18853))
        * PyTorch v1.13.1 w/ `foss/2022b` + CUDA 12.0.0 ([PR #18806](https://github.com/easybuilders/easybuild-easyconfigs/pull/18806))
        * PyTorch v2.0.1 w/ `foss/2022a` ([PR #19066](https://github.com/easybuilders/easybuild-easyconfigs/pull/19066)) and `foss/2022b` ([PR #19067](https://github.com/easybuilders/easybuild-easyconfigs/pull/19067))
      * changes
        * rename CVS to ConcurrentVersionsSystem ([PR #18985](https://github.com/easybuilders/easybuild-easyconfigs/pull/18985))
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * ...

### 2023b update of common toolchains

* `2023b` toolchains should be included in EasyBuild 4.9.0 release
    * probably not yet next release (4.8.2, ETA end Oct'23)
    * candidate toolchains are merged, ready for more extensive testing of "big" apps
* most significant change is jump to GCC 13.x
* `foss/2023.09` ([PR #18886](https://github.com/easybuilders/easybuild-easyconfigs/pull/18886)) - candidate for `foss/2023b`
    * GCC 13.2.0 + binutils 2.40
       * binutils 2.41 came out July 31st, probably not worth the trouble updating that. It has some fixes for gprofng being able to deal with some DWARF 5 debugging constructs used by newer GCC, but otherwise 2.40 should suffice.
    * OpenMPI 4.1.6 (+ UCX 1.15.0, PMIx 4.2.6, libfabric 1.19.0)
    * FlexiBLAS 3.3.1 (+ OpenBLAS 0.3.24)
    * FFTW 3.3.10
    * ScaLAPACK 2.1.0
* `intel/2023.07` ([PR #18439](https://github.com/easybuilders/easybuild-easyconfigs/pull/18439)) - candidate for `intel/2023b`
    * GCC 13.2.0 + binutils 2.40
    * intel-compilers 2023.2.1
    * impi 2021.10.0
    * imkl 2023.2.0
* testing
    * OSU-Micro-Benchmarks (already done?)
    * SciPy-bundle (numpy, scipy)
    * GROMACS (C++)
    * OpenFOAM (C++)
        * requires ParaView, Qt5, etc.
        * should we keep building on top of ParaView (only needed for paraFoam utility)?
            * installing paraFoam stand-alone is a PITA
            * paraFoam isn't actually used when running OpenFOAM simulations
    * CP2K (Fortran)
    * check if Qt6 can be used

### Q&A

* Jörg: brotli: [PR#18288](https://github.com/easybuilders/easybuild-easyconfigs/pull/18288) and
  [PR#19070](https://github.com/easybuilders/easybuild-easyconfigs/pull/19070). This is an optional
  compression library that can be used by GnuTLS. In #19070 this is now explicitly disabled instead
  of accidentally picked up from the OS library, if available.
* Jörg: wxPython for foss/2022a: easyblock [PR#3023](https://github.com/easybuilders/easybuild-easyblocks/pull/3023), which fixes a failed
  sanity check for wxPython 4.2.1:
  ```
  Sanity check failed: no file found at 'UNKNOWN/wx/libwx_baseu-3.1.so' in /sw-eb/software/wxPython/4.2.1-foss-2022a
  ```
  * Mysteriously the easyconfig passed all the tests in [PR#18427](https://github.com/easybuilders/easybuild-easyconfigs/pull/18427).
    We should find out why.
    * edit (Kenneth): updated wxPython easyblock is only needed for wxPython 4.2.0+ if wxWidgets is a dependency for wxPython