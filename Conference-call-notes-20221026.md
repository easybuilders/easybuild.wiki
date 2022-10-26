(back to [[Conference calls]])

Notes on the **208th** EasyBuild conference call, Wednesday 26 October 2022 (15:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent)


* Simon Branford (Univ. of Birmingham, UK)
* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen & LUST)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Jurij Pečar (EMBL, Germany)
* Jörg Saßmannshausen (Imperial College London, UK)
* Åke Sandgren (Umeå University, Sweden)
* Caspar van Leeuwen (SURF, Netherlands)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* impact of vectorizer fixes for GCC + OpenBLAS
* call for help: porting EasyBuild docs to MarkDown
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.6.2 (21 Oct 2022)
  * ETA next release (EasyBuild v4.6.3?): by end of Nov?
* recent changes
    * **framework**
      * *bug fixes*
        * fix trying to generate RPATH wrappers for Clang ([PR #4088](https://github.com/easybuilders/easybuild-framework/pull/4088))
        * first look for patch in alt_location when it is specified ([PR #4093](https://github.com/easybuilders/easybuild-framework/pull/4093))
      * *enhancements*
        * add support for easystack file that contains easyconfig filenames + implement parsing of configuration options ([PR #4021](https://github.com/easybuilders/easybuild-framework/pull/4021))
      * *changes*
        * use SYSTEM template constant in dependencies instead of True in framework tests ([PR #4094](https://github.com/easybuilders/easybuild-framework/pull/4094))
    * **easyblocks**
      * *bug fixes*
        * correctly count errors/failures in PyTorch test summary ([PR #2803](https://github.com/easybuilders/easybuild-easyblocks/pull/2803))
          * fix for incorrect regex used in [PR #2794](https://github.com/easybuilders/easybuild-easyblocks/pull/2794)
        * use `python -m pip` instead of `pip` in `PythonPackage` easyblock ([PR #2807](https://github.com/easybuilders/easybuild-easyblocks/pull/2807))
        * enhance `EasyBuildMeta` easyblock: auto-enable installing with `pip` + fix `setup.py` of easyconfigs package so installation with setuptools >= 61.0 works ([PR #2805](https://github.com/easybuilders/easybuild-easyblocks/pull/2805))
      * *enhancements*
        *  enhance TensorFlow easyblock to take into account provided OpenSSL dependency ([PR #2575](https://github.com/easybuilders/easybuild-easyblocks/pull/2575))
        * enhance OpenBLAS easyblock to support running LAPACK test suite + checking how many tests fail ([PR #2801](https://github.com/easybuilders/easybuild-easyblocks/pull/2801))
        * accept both None and empty value for optarch to let OpenCV detect host CPU ([PR #2804](https://github.com/easybuilders/easybuild-easyblocks/pull/2804))
        * make numexpr easyblock aware of toolchain with GCC + imkl ([PR #2810](https://github.com/easybuilders/easybuild-easyblocks/pull/2810))
        * add sanity check commands for netCDF ([PR #2811](https://github.com/easybuilders/easybuild-easyblocks/pull/2811))
      * *updates*
        * ...
      * *changes*
        * ...
      * new software
        * custom easyblock for CUDA compatibility libraries ([PR #2764](https://github.com/easybuilders/easybuild-easyblocks/pull/2764))
        * custom easyblock for mamba ([PR #2808](https://github.com/easybuilders/easybuild-easyblocks/pull/2808))
    * **easyconfigs**
      * *~80 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * add patches for Ambertools 21 to Amber 20.11 to work with new Amber easyblock ([PR #16343](https://github.com/easybuilders/easybuild-easyconfigs/pull/16343))
        * fix using provided Qhull and freetype dependencies for matplotlib 3.5.2 by creating `mplsetup.cfg` rather than `setup.cfg` ([PR #16396](https://github.com/easybuilders/easybuild-easyconfigs/pull/16396))
        * add patch to GCC 11.x + 12.x to fix vectorizer bug ([PR #16411](https://github.com/easybuilders/easybuild-easyconfigs/pull/16411))
        * fix checksum for GULP 6.1 ([PR #16423](https://github.com/easybuilders/easybuild-easyconfigs/pull/16423))
          * Jörg reached out to GULP developer w.r.t. in-place updates of GULP source tarballs
          * developer understood the problem, and has switched to semantic versioning (v6.1.0, v6.1.1, etc.)
        * add patch to detect available cores and remove unneeded deps for Unicycler 0.5.0 ([PR #16407](https://github.com/easybuilders/easybuild-easyconfigs/pull/16407))
        * add bzip2 and libxml2 as dependencies for netCDF 4.9.0 ([PR #16450](https://github.com/easybuilders/easybuild-easyconfigs/pull/16450))
      * *enhancements*
        * enable running of LAPACK tests for recent OpenBLAS easyconfigs + add patch to fix failing LAPACK tests due to use of -ftree-vectorize ([PR #16406](https://github.com/easybuilders/easybuild-easyconfigs/pull/16406))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * AMAPVox ([PR #16438](https://github.com/easybuilders/easybuild-easyconfigs/pull/16438))
        * CDBtools ([PR #16436](https://github.com/easybuilders/easybuild-easyconfigs/pull/16436))
        * CUDAcompat ([PR #15892](https://github.com/easybuilders/easybuild-easyconfigs/pull/15892))
        * Mamba ([PR #16432](https://github.com/easybuilders/easybuild-easyconfigs/pull/16432))
        * PyMOL ([PR #16394](https://github.com/easybuilders/easybuild-easyconfigs/pull/16394))
        * TELEMAC-MASCARET ([PR #16274](https://github.com/easybuilders/easybuild-easyconfigs/pull/16274))
      * *noteworthy software updates*
        * `intel/2022.09` ([PR #16435](https://github.com/easybuilders/easybuild-easyconfigs/pull/16435))
           * on top of `GCCcore/12.2.0`, candidate for `intel/2022b`
      * changes
        * deprecate use of True in favour of SYSTEM for system-toolchain dependencies in easyconfigs using a recent toolchain version (>2019b) ([PR #16384](https://github.com/easybuilders/easybuild-easyconfigs/pull/16384))
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * also use `EasyConfig` instances cache in `process_easyconfig` when `build_specs` is empty dict ([PR #4107](https://github.com/easybuilders/easybuild-framework/pull/4107))
        * fix build options that should have empty list as default value ([PR #4108](https://github.com/easybuilders/easybuild-framework/pull/4108))
        * catch easyconfig parsing failure so we can generate and post a test report ([PR #4109](https://github.com/easybuilders/easybuild-framework/pull/4109))
        * add explicit return when no checksums match those specified in a tuple ([PR #4112](https://github.com/easybuilders/easybuild-framework/pull/4112))
      * *enhancements*
        * add `easybuild.tools.LooseVersion` (since `distutils` is deprecated in Python 3.10) ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
        * take into account custom configuration options specified in easystack file + drop support for easystack files using 'software' top-level key ([PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
          * docs update ([PR #832](https://github.com/easybuilders/easybuild/pull/832))
        * implementation of `--try-dependency` and `--try-builddependency` ([PR #4097](https://github.com/easybuilders/easybuild-framework/pull/4097))
      * *changes*
        * ...
    * **easyblocks**
      * bug reports/fixes
        * fix installing of Clang with RPATH linking ([PR #2799](https://github.com/easybuilders/easybuild-easyblocks/pull/2799))
        * create `$XDG_CACHE_HOME` for PyTorch tests ([PR #2806](https://github.com/easybuilders/easybuild-easyblocks/pull/2806))
        * using `SystemCompiler` easyblock for wrapper around system GCC fails if an Intel license is not defined ([issue #2815](https://github.com/easybuilders/easybuild-easyblocks/issues/2815))
      * enhancements
        * add support for CP2K QM/MM in GROMACS easyblock ([PR #2750](https://github.com/easybuilders/easybuild-easyblocks/pull/2750))
      * *updates*
        * update PETSc easyblock for newer versions ([PR #2796](https://github.com/easybuilders/easybuild-easyblocks/pull/2796))
        * update Xmipp easyblock: versions >= 3.20.07 use noAsk option to configure ([PR #2809](https://github.com/easybuilders/easybuild-easyblocks/pull/2809))
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * **still over 700 open easyconfig PRs...**
      * bug fixes/reports
        * LAPACK tests are failing with OpenBLAS-0.3.20 and GCC-11.3.0 ([issue #16380](https://github.com/easybuilders/easybuild-easyconfigs/issues/16380))
          * OpenBLAS easyblock should be enhanced so the test step fails if any serious problems are found
          * `OpenBLAS-0.3.20-GCCcore-11.3.0.eb` should be changed to *disable* use of `-ftree-vectorize`
          * are more changes required short-term?
          * should we stop trying to control the compiler options used for OpenBLAS?
            * even that would not be enough, see auto-enabling of vectorization by GCC 12 (https://www.phoronix.com/news/GCC-12-Auto-Vec-O2)
          * we should also revist the ignored scipy failing tests (cfr. [issue #2237](https://github.com/easybuilders/easybuild-easyblocks/issues/2237))
        * FlexiBLAS cause core dump (simple test example) ([issue #16387](https://github.com/easybuilders/easybuild-easyconfigs/issues/16387))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
        * PyTorch v1.12.1 ([PR #16453](https://github.com/easybuilders/easybuild-easyconfigs/pull/16453))
      * changes
        * ...

### Impact of vectorizer fixes for GCC + OpenBLAS

* all details in [issue #16380](https://github.com/easybuilders/easybuild-easyconfigs/issues/16380)
* relevant PRs:
  * OpenBLAS easyblock: [PR #2801](https://github.com/easybuilders/easybuild-easyblocks/pull/2801)
  * GCC 11.x + 12.x easyconfigs: [PR #16411](https://github.com/easybuilders/easybuild-easyconfigs/pull/16411)
  * OpenBLAS easyconfigs: [PR #16406](https://github.com/easybuilders/easybuild-easyconfigs/pull/16406)


### Call for help: porting EasyBuild docs to MarkDown

* See https://github.com/easybuilders/easybuild-docs

### Q&A

* ...