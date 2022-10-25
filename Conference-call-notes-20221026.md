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
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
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
        * `NameError: name 'Group' is not defined` (because Rich version installed is too old) ([PR #4045](https://github.com/easybuilders/easybuild-framework/issues/4045))
        * fix trying to generate RPATH wrappers for Clang ([PR #4088](https://github.com/easybuilders/easybuild-framework/pull/4088))
      * *enhancements*
        * add support for easystack file that contains easyconfig filenames + implement parsing of configuration options ([PR #4021](https://github.com/easybuilders/easybuild-framework/pull/4021))
        * adding support for the use of `--from-pr` _and other options) in easystack files  ([WIP PR #4057](https://github.com/easybuilders/easybuild-framework/pull/4057))
        * add support for `--sources-url` to fetch sources from additional URLs ([PR #4079](https://github.com/easybuilders/easybuild-framework/pull/4079))
        * we should set `$CUDAARCHS` environment variable (plus additional `cuda_cc_` template) ([issue #4086](https://github.com/easybuilders/easybuild-framework/issues/4086))
      * *changes*
        * replaced distutils `LooseVersion` with packaging.version.parse ([PR #4074](https://github.com/easybuilders/easybuild-framework/pull/4074))
          * alternative to [PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794) which "vendors" `LooseVersion` into EasyBuild (and avoids introducing a dependency on a Python package outside of the Python standard library)
          * this change should only be done for EasyBuild v5.0 (in a dedicated `5.x` branch)?
    * **easyblocks**
      * bug reports/fixes
        * fix installing of Clang with RPATH linking [WIP] ([PR #2799](https://github.com/easybuilders/easybuild-easyblocks/pull/2799))
      * enhancements
        * add support for CP2K QM/MM in GROMACS easyblock ([PR #2750](https://github.com/easybuilders/easybuild-easyblocks/pull/2750))
        * enhance psmpi easyblock to activate CUDA support when it is a dependency + make check for static libs in MPICH easyblock optional ([PR #2787](https://github.com/easybuilders/easybuild-easyblocks/pull/2787))
      * *updates*
        * update GAMESS-US easyblock for newer versions ([PR #2791](https://github.com/easybuilders/easybuild-easyblocks/pull/2791))
        * update PETSc easyblock for newer versions ([PR #2796](https://github.com/easybuilders/easybuild-easyblocks/pull/2796))
      * new software
        * add easyblock for CUDA compatibility libraries ([PR #2764](https://github.com/easybuilders/easybuild-easyblocks/pull/2764))
      * *changes*
        * make the check for `mpirun` optional in OpenMPI easyblock ([PR #2788](https://github.com/easybuilders/easybuild-easyblocks/pull/2788))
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