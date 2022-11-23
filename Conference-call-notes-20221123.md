(back to [[Conference calls]])

Notes on the **210th** EasyBuild conference call, Wednesday 923 November 2022 (16:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent)


* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Ade Fewings (Supercomputing Wales, UK)
* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen & LUST)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Jurij Pečar (EMBL, Germany)
* Jörg Saßmannshausen (Imperial College London, UK)
* Thomas Hayward-Schneider (Max Planck Institute for Plasma Physics, Germany)
* Minas Trattou (Cyprus Institute)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* update on porting of EasyBuild docs to MarkDown
* 2022b common toolchain
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.6.2 (21 Oct 2022)
  * ETA next release (EasyBuild v4.6.3?): by end of Nov?
* recent changes
    * **framework**
      * *bug fixes*
        * add explicit return when no checksums match those specified in a tuple ([PR #4112](https://github.com/easybuilders/easybuild-framework/pull/4112))
      * *enhancements*
        * add support for checksums specified in external `checksums.json` file ([PR #3749](https://github.com/easybuilders/easybuild-framework/pull/3749))
        * take into account custom configuration options specified in easystack file ([PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
      * *changes*
        * drop support for easystack files using '`software`' top-level key ([PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
    * **easyblocks**
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *~XXX easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * `sanity_check_rpath` should not check for `libcuda.so.1` ([PR #4095](https://github.com/easybuilders/easybuild-framework/issues/4095))
        * fix build options that should have empty list as default value ([PR #4108](https://github.com/easybuilders/easybuild-framework/pull/4108))
        * catch easyconfig parsing failure so we can generate and post a test report ([PR #4109](https://github.com/easybuilders/easybuild-framework/pull/4109))
      * *enhancements*
        * add `easybuild.tools.LooseVersion` (since `distutils` is deprecated in Python 3.10) ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
        * add support for AOCC compiler + AMD FFTW library and definitions for amd, aocc, aompi toolchains ([PR #4058](https://github.com/easybuilders/easybuild-framework/pull/4058))
        * add Arch Linux compatibility for OS dependency resolution ([PR #4116](https://github.com/easybuilders/easybuild-framework/pull/4116))
        * add support for `--filter-rpath-sanity-libs` to skip RPATH sanity check for designated libraries ([PR #4119](https://github.com/easybuilders/easybuild-framework/pull/4119))
        * add `sanity_check_load_module` method to `EasyBlock` to provide control over when module is loaded during sanity check step ([PR #4125](https://github.com/easybuilders/easybuild-framework/pull/4125))
        * verify that the compilers supposed to be used actually work ([issue #4124](https://github.com/easybuilders/easybuild-framework/issues/4124))
      * *changes*
        * also run unit tests with Python 3.11 (WIP) ([PR #4092](https://github.com/easybuilders/easybuild-framework/pull/4092))
    * **easyblocks**
      * bug reports/fixes
        * use `gfortran` for `-g77` option when installing NVHPC ([PR #2819](https://github.com/easybuilders/easybuild-easyblocks/pull/2819))
        * remove `-openmp` build option for MRtrix v3.x ([PR #2822](https://github.com/easybuilders/easybuild-easyblocks/pull/2822))
      * enhancements
        * add extra option for disabling LAPACK in ESMF ([PR #2821](https://github.com/easybuilders/easybuild-easyblocks/pull/2821))
      * *updates*
        * ...
      * new software
        * add generic `JuliaPackage` easyblock ([PR #2816](https://github.com/easybuilders/easybuild-easyblocks/pull/2816))
          * used for:
            * `IJulia` ([PR #16494](https://github.com/easybuilders/easybuild-easyconfigs/pull/16494))
            * `MultilevelEstimators` ([PR #15630](https://github.com/easybuilders/easybuild-easyconfigs/pull/15630))
      * *changes*
        * ...
    * **easyconfigs**
      * **still over 700 open easyconfig PRs...**
      * bug fixes/reports
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
        * PyTorch v1.12.1 ([PR #16453](https://github.com/easybuilders/easybuild-easyconfigs/pull/16453))
      * changes
        * ...

### Update on porting of EasyBuild docs to MarkDown

* See https://github.com/easybuilders/easybuild-docs (preview @ https://easybuilders.github.io/easybuild-docs)
* WIP [framework PR #4117](https://github.com/easybuilders/easybuild-framework/pull/4117) to add support for `--output-format=md` (used for auto-generated documentation)
* still need to find a good way to handle the API documentatin

### 2022b common toolchains

* proposal for `foss/2022b`
  * see [`foss/2022.10`](https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/f/foss/foss-2022.10.eb)
  * GCC 12.2.0 + binutils 2.39 *(current latest)*
  * UCX 1.13.1 + libfabric 1.16.1 + OpenMPI v4.1.4 *(current latest)* - same as in `foss/2022a`
  * OpenBLAS 0.3.21 + FlexiBLAS 3.2.1 *(current latest)*
  * FFTW 3.3.10 *(current latest)* - same as in `foss/2022a`
  * ScaLAPACK 2.2.0 *(current latest)* - same as in `foss/2022a`
* proposal for `intel/2022b`:
  * see [`intel/2022.11`](https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/i/intel/intel-2022.11.eb)
  * upstream docs: https://software.intel.com/content/www/us/en/develop/articles/oneapi-standalone-components.html
  * base: GCC 12.2.0 + binutils 2.39 *(current latest)*
  * Intel C/C++/Fortran compilers 2022.2.1 (classic + oneAPI) *(current latest)*
  * Intel MPI 2021.7.1 *(current latest)*
  * Intel MKL 2022.2.1 *(current latest)*
  * we should enable the use of oneAPI C/C++ compilers by default for this Intel compilers versions
    * this will require separate toolchain options to enable C/C++ oneAPI compilers and Fortran oneAPI compilers
* key software
  * Perl 5.36.0 (done, see [PR #16204](https://github.com/easybuilders/easybuild-easyconfigs/pull/16204))
  * Python 3.10.8 (done, see [PR #16632](https://github.com/easybuilders/easybuild-easyconfigs/pull/16632))

### Q&A

* ...