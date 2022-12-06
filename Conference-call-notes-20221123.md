(back to [[Conference calls]])

Notes on the **210th** EasyBuild conference call, Wednesday 23 November 2022 (16:00 UTC)

#### Attendees

List of attendees (19):

* Sebastian Achilles (J ülich Supercomputing Centre, Germany)
* Maxime Boissonneault (Digital Research Alliance of Canada)
* Simon Branford (Univ. of Birmingham, UK)
* Jordi Camps (CNAG-CRG, Spain)
* John Dey (Fred Hutch, Seattle, US)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Em Dragowsky (Case Western Reserve University, Ohio, US)
* Fotis Georgatos (EPFL, Switzerland)
* Jasper Grimm (University of York, UK)
* Thomas Hayward-Schneider (Max Planck Institute for Plasma Physics, Germany)
* Kenneth Hoste (HPC-UGent)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Sebastien Moretti (SIB, Switzerland)
* Alan O'Cais (CECAM, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Umashankar Sivakumar (AMD)
* Caspar van Leeuwen (SURF, Netherlands)
* Lars Viklund (Umeå University, Sweden)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* update on porting of EasyBuild docs to MarkDown
* 2022b common toolchain
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.6.2 (21 Oct 2022)
  * ETA next release (EasyBuild v4.7.0): by mid Dec'22
* recent changes
    * **framework**
      * *bug fixes*
        * fix build options that should have empty list as default value ([PR #4108](https://github.com/easybuilders/easybuild-framework/pull/4108))
        * catch easyconfig parsing failure so we can generate and post a test report ([PR #4109](https://github.com/easybuilders/easybuild-framework/pull/4109))
        * add explicit `return` when no checksums match those specified in a tuple ([PR #4112](https://github.com/easybuilders/easybuild-framework/pull/4112))
      * *enhancements*
        * add support for checksums specified in external `checksums.json` file ([PR #3749](https://github.com/easybuilders/easybuild-framework/pull/3749))
          * should we adopt the use of this in the central easyconfigs repo?
          * complications:
             * dealing with merge conflicts in easyconfig PRs...
             * `--new-pr` and/or `--merge-pr` would need to be made a bit more intelligent
             * Bart: there's some analogy with Gentoo manifest files here
          * `--new-pr` should also have support for including a `checksums.json` into a PR
        * take into account custom configuration options specified in easystack file ([PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
      * *changes*
        * drop support for easystack files using '`software`' top-level key ([PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
    * **easyblocks**
      * *bug fixes*
        * ...
      * *enhancements*
        * add extra option in ESMF easyblock for disabling LAPACK ([PR #2821](https://github.com/easybuilders/easybuild-easyblocks/pull/2821))
      * *updates*
        * update Clang easyblock to add support for new directory structure in Clang versions >= 14 ([PR #2800](https://github.com/easybuilders/easybuild-easyblocks/pull/2800))
        * update Xmipp easyblock to handle effects of CUDA at SYSTEM level and newer CUDA version requirements for stdc++ ([PR #](https://github.com/easybuilders/easybuild-easyblocks/pull/2831))
      * *changes*
        * ...
      * new software
        * add generic `JuliaPackage` easyblock ([PR #2816](https://github.com/easybuilders/easybuild-easyblocks/pull/2816))
          * used for:
            * `IJulia` ([PR #16494](https://github.com/easybuilders/easybuild-easyconfigs/pull/16494))
            * `MultilevelEstimators` ([PR #15630](https://github.com/easybuilders/easybuild-easyconfigs/pull/15630))
          * from-source Julia build is still to be done...
            * cfr. Bart's old [PR #11522](https://github.com/easybuilders/easybuild-easyconfigs/pull/11522)
    * **easyconfigs**
      * *~100 easyconfig PRs were merged since last conf call*
        * [26 PRs merged PRs related to BioHackathon](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc+label%3ABioHack2022)
          * target was to get specific pipeline to work: https://github.com/easybuilders/easybuild-easyconfigs/pull/16613/files
      * *bug fixes*
        * define `$GTKDOCIZE` as `'echo'` before generating configure script for recent HarfBuzz versions ([PR #16570](https://github.com/easybuilders/easybuild-easyconfigs/pull/16570))
        * use '`cpan.metacpan.org`' rather than '`www.cpan.org`' in extension source_urls for recent Perl easyconfigs ([PR #16611](https://github.com/easybuilders/easybuild-easyconfigs/pull/16611))
        * avoid that zlib + htslib are downloaded and built during installation of MetaBAT ([PR #16624](https://github.com/easybuilders/easybuild-easyconfigs/pull/16624))
        * add patch to fix installation of MetaBAT 2.15 on non-x86_64 systems ([PR #16633](https://github.com/easybuilders/easybuild-easyconfigs/pull/16633))
        * add missing pyWannier90 dependency for mcu + enhance sanity check ([PR #16667](https://github.com/easybuilders/easybuild-easyconfigs/pull/16667))
        * fix checksum for dlllogger extension in OpenFold v1.0.0 ([PR #16694](https://github.com/easybuilders/easybuild-easyconfigs/pull/16694))
        * stick to older PyQt-builder in easyconfig for PyQt5 5.15.5, so that 'pip check' passes ([PR #16703](https://github.com/easybuilders/easybuild-easyconfigs/pull/16703))
        * build `nodejs` with OpenSSL and ICU provided as proper dependencies ([PR #16529](https://github.com/easybuilders/easybuild-easyconfigs/pull/16529))
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * OmegaFold ([PR #16698](https://github.com/easybuilders/easybuild-easyconfigs/pull/16698))
      * *noteworthy software updates*
        * ...
      * changes
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * `sanity_check_rpath` should not check for `libcuda.so.1` ([PR #4095](https://github.com/easybuilders/easybuild-framework/issues/4095))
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
        * create `$XDG_CACHE_HOME` for PyTorch tests ([PR #2806](https://github.com/easybuilders/easybuild-easyblocks/pull/2806))
        * load module early during PythonPackage's sanity check step via sanity_check_load_module ([PR #2828](https://github.com/easybuilders/easybuild-easyblocks/pull/2828))
          * to fix `--sanity-check-only` not working for software installed with `PythonPackage` (see [issue #2745](https://github.com/easybuilders/easybuild-easyblocks/issues/2745))
        * tweak version regex in OpenSSL easyblock for compatiblity with Arch Linux ([PR #2829](https://github.com/easybuilders/easybuild-easyblocks/pull/2829))
      * enhancements
        * refusing to build binutils when the system version is newer ([issue #2817](https://github.com/easybuilders/easybuild-easyblocks/issues/2817))
      * *updates*
        * update version of `config.guess` used by `ConfigureMake` ([issue #2826](https://github.com/easybuilders/easybuild-easyblocks/issues/2826))
        * update LLVM easyblock to put '`cmake`' symlink in place so separate CMake modules requires for LLVM 15+ can be found ([PR #2832](https://github.com/easybuilders/easybuild-easyblocks/pull/2832))
      * new software
        * add generic `JuliaBundle` easyblock ([PR #2830](https://github.com/easybuilders/easybuild-easyblocks/pull/2830))
      * *changes*
        * ...
    * **easyconfigs**
      * **still over 700 open easyconfig PRs...**
      * bug fixes/reports
        * fix source_urls for colossalai ([PR #16693](https://github.com/easybuilders/easybuild-easyconfigs/pull/16693))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
        * PyTorch v1.12.1 ([PR #16453](https://github.com/easybuilders/easybuild-easyconfigs/pull/16453))
      * changes
        *  switch IJulia and MultilevelEstimators to JuliaBundle easyblock ([PR #16665](https://github.com/easybuilders/easybuild-easyconfigs/pull/16665))
        * rename hyperopt to Hyperopt ([PR #16697](https://github.com/easybuilders/easybuild-easyconfigs/pull/16697))

### Update on porting of EasyBuild docs to MarkDown

* See https://github.com/easybuilders/easybuild-docs (preview @ https://easybuilders.github.io/easybuild-docs)
* status
  * pages that should be porting are mostly done
  * almost boils down to auto-generated pages + API part
* WIP [framework PR #4117](https://github.com/easybuilders/easybuild-framework/pull/4117) to add support for `--output-format=md` (used for auto-generated documentation)
* still need to find a good way to handle the API documentation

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
  * X11 v20221110 (done, see [PR #16664](https://github.com/easybuilders/easybuild-easyconfigs/pull/16664))

### Q&A

* Mikael: working on framework PR for NVHPC-based full toolchain (incl. FlexiBLAS + OpenMPI)