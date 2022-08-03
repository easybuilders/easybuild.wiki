(back to [[Conference calls]])

Notes on the **203rd** EasyBuild conference call, Wednesday 3 August 2022 (15:00 UTC)

#### Attendees

Alphabetical list of attendees (11):

* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Terje Kvernes (University of Oslo, Norway)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Sebastien Moretti (SIB, Switzerland)
* Alexandre Strube (Jülich Supercomputing Centre, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Davide Vanzo (Microsoft Azure)
* Caspar Van Leeuwen (SURFsara, Netherlands)


#### Agenda

* overview of recent developments + outlook to next release
* Q&A

### Recent developments

* https://sources.easybuild.io was down for a while
  * from 23 July'22 until 2 Aug'22
  * fallout:
    * no more automatic fallback source URL for failing downloads in EasyBuild
    * framework test suite broken, since some tests rely on sources.easybuild.io to be available
  * caused by migration of VM by fosshost support team (was planned since Dec'21, but kept being postponed)
  * VM had to be reconfigured after migration due to change in IP, could only be done by Kenneth (who was on summer vacation)
  * maybe better to move sources.easybuild.io to small VM in AWS or Azure, where it can easily be managed by other EB maintainers?
    * could leverage sponsored credits for EESSI project for this?
* release timeline
  * latest release: EasyBuild v4.6.0 (8 July 2022)
  * ETA next release (EasyBuild v4.6.1?): end of Aug'22
* recent changes
    * **framework**
      * *bug fixes*
        * fix code style issues reported by recent flake8 linter ([PR #4049](https://github.com/easybuilders/easybuild-framework/pull/4049))
      * *enhancements*
        * add `findPythonDeps.py` script to find dependencies of Python packages ([PR #3839](https://github.com/easybuilders/easybuild-framework/pull/3839))
      * *changes*
        * ...
    * **easyblocks**
      * *bug fixes*
        * update PyTorch easyblock to configure without breakpad support on POWER ([PR #2763](https://github.com/easybuilders/easybuild-easyblocks/pull/2763))
      * *enhancements*
        * reduce the number of command line options for 'cmake' command in CMakeMake generic easyblock ([PR #2514](https://github.com/easybuilders/easybuild-easyblocks/pull/2514))
        * improve PLUMED detection in GROMACS easyblock ([PR #2749](https://github.com/easybuilders/easybuild-easyblocks/pull/2749))
      * *updates*
        * update LAMMPS easyblock for LAMMPS/23Jun22 ([PR #2213](https://github.com/easybuilders/easybuild-easyblocks/pull/2213))
        * update libQGLViewer easyblock to take into account changes in the shared library names depending on Qt versions they are compiled with ([PR #2730](https://github.com/easybuilders/easybuild-easyblocks/pull/2730))
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *~50 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * add patch for BLIS to fix auto-detection of POWER ([PR #15826](https://github.com/easybuilders/easybuild-easyconfigs/pull/15826))
        * add libffi and elfutils as dependency for Clang v11.0.1 + v12.0.1 ([PR #](https://github.com/easybuilders/easybuild-easyconfigs/pull/15935))
        * exclude Binary, PackedBinary and JAR easyblocks from binutils build requirements in easyconfigs test suite ([PR #15932](https://github.com/easybuilders/easybuild-easyconfigs/pull/15932))
      * *enhancements*
        * add extra symlinks and sanity checks for libtinfo ([PR #15903](https://github.com/easybuilders/easybuild-easyconfigs/pull/15903))
        * add alternate download URL for Voro++ ([PR #15898](https://github.com/easybuilders/easybuild-easyconfigs/pull/15898))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * LAMMPS v23Jun2022 ([PR #15876](https://github.com/easybuilders/easybuild-easyconfigs/pull/15876) + ([PR #15877](https://github.com/easybuilders/easybuild-easyconfigs/pull/15877))
      * changes
        * ...
    * **framework**
      * *reported bugs / bug fixes*
        * `--sanity-check-only` runs commands in installation dir ([issue #4044](https://github.com/easybuilders/easybuild-framework/issues/4044))
        * handling of failing `ldd` also required in `sanity_check_rpath` ([PR #4047](https://github.com/easybuilders/easybuild-framework/issues/4047))
          * fixed with: add `get_linked_libs_raw` function, and use it from both `check_linked_shared_libs` and `sanity_check_rpath` ([PR #4051](https://github.com/easybuilders/easybuild-framework/pull/4051))
      * *enhancements*
        * add support for easystack file that contains easyconfig filenames + implement parsing of configuration options ([PR #4021](https://github.com/easybuilders/easybuild-framework/pull/4021))
        * add `easybuild.tools.LooseVersion` (since `distutils` is deprecated in Python 3.10) ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
          * see also [issue #3963](https://github.com/easybuilders/easybuild-framework/issues/3963) on stop relying on distutils (will no longer be available in Python 3.12)
        * adding support for the use of `--from-pr` in EasyStack files ([issue #4050](https://github.com/easybuilders/easybuild-framework/issues/4050))
      * *changes*
        * deprecate failure to resolve a template value ([PR #3285](https://github.com/easybuilders/easybuild-framework/pull/3285))
        * run `python` in the same process as `eb` command ([PR #4048](https://github.com/easybuilders/easybuild-framework/pull/4048))
        * add default moduleclass for AI/ML software? ([`easybuild` issue #815](https://github.com/easybuilders/easybuild/issues/815))
    * **easyblocks**
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
        * `PythonPackage` is not compatible with `--sanity-check-only` ([issue #2745](https://github.com/easybuilders/easybuild-easyblocks/issues/2745))
      * enhancements
        * enhance TensorFlow easyblock to take into account provided OpenSSL dependency ([PR #2575](https://github.com/easybuilders/easybuild-easyblocks/pull/2575))
        * support CP2K QM/MM in GROMACS easyblock ([PR #2750](https://github.com/easybuilders/easybuild-easyblocks/pull/2750))
        * make `$LD_LIBRARY_PATH` detection more robust for LAMMPS ([PR #2765](https://github.com/easybuilders/easybuild-easyblocks/pull/2765))
      * *updates*
        * update OpenFOAM easyblock to support OpenFOAM 10 + clean up variant/version checks ([PR #2766](https://github.com/easybuilders/easybuild-easyblocks/pull/2766))
      * new software
        * add easyblock for CUDA compatibility libraries ([PR #2764](https://github.com/easybuilders/easybuild-easyblocks/pull/2764))
      * *changes*
        * ...
    * **easyconfigs**
      * **close to 700 open easyconfig PRs...**
      * bug fixes
        * fix set-alias statements for MaxQuant v2.0.3.0 ([PR #15743](https://github.com/easybuilders/easybuild-easyconfigs/pull/15743))
        * fix OpenBLAS 0.3.15 patch to correctly set the CPU core type for Tiger Lake ([PR #15845](https://github.com/easybuilders/easybuild-easyconfigs/pull/15845))
        * add CVE patch for XZ 5.2.5 + attempt to fix symbol patch for all OSs ([PR #15856](https://github.com/easybuilders/easybuild-easyconfigs/pull/15856))
        * add patch for AlphaFold v2.2.2 to fix NaN problem with jax 0.3.9 ([PR #15874](https://github.com/easybuilders/easybuild-easyconfigs/pull/15874))
        * exclude (flaky) fault_tolerance_test and fix non-x86 build for TensorFlow 2.7.1 ([PR #15882](https://github.com/easybuilders/easybuild-easyconfigs/pull/15882))
        * add patches to fix PyTorch 1.10.0 build on POWER ([PR #15904](https://github.com/easybuilders/easybuild-easyconfigs/pull/15904))
        * fix patch for PyTorch 1.9.0 on POWER ([PR #15919](https://github.com/easybuilders/easybuild-easyconfigs/pull/15919))
      * enhancements
        * support offline installation of Rust (see also [issue #13548](https://github.com/easybuilders/easybuild-easyconfigs/issues/13548))
        * speed up OpenMPI 4.1.4 configure ([PR #15957](https://github.com/easybuilders/easybuild-easyconfigs/pull/15957))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * OpenFOAM v2206 ([PR #15938](https://github.com/easybuilders/easybuild-easyconfigs/pull/15938))
        * PyTorch v1.12.0 ([PR #15924](https://github.com/easybuilders/easybuild-easyconfigs/pull/15924))
          * maybe a patch could be added for https://github.com/pytorch/pytorch/pull/81691
      * changes
        * suggestion: always use `PythonBundle` instead of `PythonPackage` ([issue #15639](https://github.com/easybuilders/easybuild-easyconfigs/issues/15639))

### Q&A

* Jörg: LAMMPS PR is blocked by yaff still requiring HDF5 1.10, cfr. [PR #15869](https://github.com/easybuilders/easybuild-easyconfigs/pull/15869)
  * worth checking whether yaff can be ported easily to HDF5 1.12 (and reaching out to the developers)?
* Mikael: use of SYSTEM in `dependencies` in [PR #15900](https://github.com/easybuilders/easybuild-easyconfigs/pull/15900), see also [issue #15901](https://github.com/easybuilders/easybuild-easyconfigs/issues/15901)
  * is a change in framework needed to avoid having to implement the workaround in the easyconfigs test suite?
* Is the new Slack policy (90-day retention of messages) going to be a problem for us?
  * Is academic pricing (or special pricing for FOSS) worth looking into?
  * Should we consider alternatives?
    * Matrix (via Element.io)?
    * Mattermost (self-hosted)
    * Discord
    * IRC (back to the stone age)
* Terje: question regarding Mesa drivers being built
  * DRI drivers are not being built? Would be useful for workstations using the Mesa installation
  * Is there a reason to not build them?
    * Bart: may be too close to the hardware => belongs in the OS?
  * Bart: workaround could be to use OS DRI drivers via an `export` command