(back to [[Conference calls]])

Notes on the **214th** EasyBuild conference call, Wednesday 18 January 2023 (16:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent)
* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Alain van Hoof (TU Eindhoven, Netherlands)
* Alexander Grund (TU Dresden, Germany)
* Kurt Lust (UAntwerpen & LUST)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Jurij Pečar (EMBL, Germany) 
* Jörg Saßmannshausen (Imperial College London, UK)
* Åke Sandgren (Umeå University, Sweden)
* Lars Viklund (Umeå University, Sweden)

#### Agenda

* overview of recent developments + outlook to next EasyBuild release
* update on porting of EasyBuild docs to MarkDown
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.0 (9 Jan 2023)
	  * includes foss/2022b + intel/2022b common toolchains
	  * support for running on top of Python 2 is deprecated (prints a big fat warning)
	  * distutils.version.LooseVersion is vendored in easybuild.tools.LooseVersion
	  * enhancements/changes in experimental support for easystack files
	  * gfbf as subtoolchain of foss + nvofbf toolchain
	  * auto-enable use of oneAPI C/C++ compilers for intel-compilers >= 2022.2.0
	  * JuliaPackage + JuliaBundle generic easyblocks
	  * PythonPackage easyblock is now compatible with `--sanity-check-only`
	  * framework/easyblocks unit tests are run with Python 3.11
	  * support for 107 new software + tons of updated software versions
  * ETA next release (EasyBuild v4.7.1): mid Feb
* recent changes
    * **framework**
      * *bug fixes*
        * add VERSION to easybuild.easyblocks namespace in test sandbox ([PR #4171](https://github.com/easybuilders/easybuild-framework/pull/4171))
        * also apply filter to asyncprocess test subsuite ([PR #4172](https://github.com/easybuilders/easybuild-framework/pull/4172))
        * don't use deprecated SafeConfigParser when running with Python 3.x ([PR #4173](https://github.com/easybuilders/easybuild-framework/pull/4173))
        * filter out deprecation warnings for platform.dist in get_os_version and platform.linux_distribution in get_os_name ([PR #4175](https://github.com/easybuilders/easybuild-framework/pull/4175))
        * update CI workflows to run 'apt-get update' if installation of packages via 'apt-get install' failed, likely due to stale apt cache ([PR #4176](https://github.com/easybuilders/easybuild-framework/pull/4176))
      * *enhancements*
        * add support for using `--output-format=md` (MarkDown) ([PR #4117](https://github.com/easybuilders/easybuild-framework/pull/4117), [PR #4168](https://github.com/easybuilders/easybuild-framework/pull/4168))
        * add Ubuntu friendly package naming scheme `EasyBuildDebFriendlyPNS` ([PR #4115](https://github.com/easybuilders/easybuild-framework/pull/4115))
        * accept single source as dict and single checksum in check_checksums_for ([PR #4180](https://github.com/easybuilders/easybuild-framework/pull/4180))
      * *changes*
        * only give read permissions in GitHub Actions workflows ([PR #4182](https://github.com/easybuilders/easybuild-framework/pull/4182))
        * remove Travis CI configuration file ([PR #4174](https://github.com/easybuilders/easybuild-framework/pull/4174))
      * *docs*
        * ...
    * **easyblocks**
      * *bug fixes*
        * do not use -g77 option when installing NVHPC 22.9+ ([PR #2819](https://github.com/easybuilders/easybuild-easyblocks/pull/2819))
      * *enhancements*
        * ...
      * *updates*
        * update MesonNinja easyblock for Meson >=0.64.0 ([PR #2861](https://github.com/easybuilders/easybuild-easyblocks/pull/2861))
      * *changes*
        * only give read permissions in GitHub Actions workflows ([PR #2863](https://github.com/easybuilders/easybuild-easyblocks/pull/2863))
      * new software
        * ...
    * **easyconfigs**
      * *~75 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * fix postinstallcmds and clarify download instructions for netMHC-4.0a ([PR #9739](https://github.com/easybuilders/easybuild-easyconfigs/pull/9739))
        * fix postinstallcmds and clarify download instructions for netMHCpan-4.0a ([PR #9740](https://github.com/easybuilders/easybuild-easyconfigs/pull/9740))
        * fix OpenBLAS 0.3.15 patch to correctly set the CPU core type for Tiger Lake ([PR #15845](https://github.com/easybuilders/easybuild-easyconfigs/pull/15845))
        * add alternative checksum for UCX 1.13.1 after source tarball was changed in-place (without actual code changes) ([PR #17077](https://github.com/easybuilders/easybuild-easyconfigs/pull/17077))
        * explictely download qe-gipaw source tarball from qe-gipaw GitHub repository in QuantumESPRESSO 7.1 easyconfigs ([PR #17129](https://github.com/easybuilders/easybuild-easyconfigs/pull/17129))
        * add patch for GCCcore 11.1.0 + 11.2.0 to fix AVX2 bug ([PR #17135](https://github.com/easybuilders/easybuild-easyconfigs/pull/17135))
        * fix source URL for p7zip v17.x, moved to p7zip-project repo ([#17144](https://github.com/easybuilders/easybuild-easyconfigs/pull/17144))
      * *enhancements*
        * added extensions to R 4.2.1 ([PR #17125](https://github.com/easybuilders/easybuild-easyconfigs/pull/17125)) and R-bundle-Bioconductor 3.15 ([PR #17126](https://github.com/easybuilders/easybuild-easyconfigs/pull/17126))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * UCX-ROCm ([PR #17033](https://github.com/easybuilders/easybuild-easyconfigs/pull/17033))
        * `nvofbf/2022.07` toolchain, incl. NVHPC v22.7, FFTW v3.3.10, FlexiBLAS 3.0.4, OpenBLAS v0.3.20, ... ([PR #16724](https://github.com/easybuilders/easybuild-easyconfigs/pull/16724))
      * *noteworthy software updates*
        * ReFrame v4.0.1 ([PR #17116](https://github.com/easybuilders/easybuild-easyconfigs/pull/17116))
        * numba v0.56.4 ([PR #16814](https://github.com/easybuilders/easybuild-easyconfigs/pull/16814) + [PR #17148](https://github.com/easybuilders/easybuild-easyconfigs/pull/17148))
      * changes
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to sysconfig.py in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * improve error when checksum dict has no entry for a file ([PR #4150](https://github.com/easybuilders/easybuild-framework/pull/4150))
        * fix to_checksums with None values in dicts and recursion ([PR #4159](https://github.com/easybuilders/easybuild-framework/pull/4159))
        * fix the checksum type check ([PR #4164](https://github.com/easybuilders/easybuild-framework/pull/4164))
        * fix use of locate in check_os_dependency ([PR #4166](https://github.com/easybuilders/easybuild-framework/pull/4166))
        * use better test assertions by replacing use of assertFalse/assertTrue ([PR #4170](https://github.com/easybuilders/easybuild-framework/pull/4170))
      * *enhancements*
        * allow to directly import `EasyConfig` constants from the module ([PR #4144](https://github.com/easybuilders/easybuild-framework/pull/4144))
        * enhance documentation of checksums easyconfig parameter ([docs PR #853](https://github.com/easybuilders/easybuild/pull/853))
      * *changes*
        * ...
    * **easyblocks**
      * bug reports/fixes
        * fix finding of failed tests in output of PyTorch test step ([PR #2859](https://github.com/easybuilders/easybuild-easyblocks/pull/2859))
        * imkl easyblock is not compatible with --sanity-check-only for imkl-FFTW ([issue #2860](https://github.com/easybuilders/easybuild-easyblocks/issues/2860))
      * enhancements
        * allow use of `test_cmd` without `runtest` for `ConfigureMake` ([PR #2837](https://github.com/easybuilders/easybuild-easyblocks/pull/2837))
        * enhance `CMakeMake` easyblock to run `ctest` command if `runtest` is `True` ([PR #2838](https://github.com/easybuilders/easybuild-easyblocks/pull/2838))
        * make NAMD easyblock aware of (pre)testopts ([PR #2856](https://github.com/easybuilders/easybuild-easyblocks/pull/2856))
      * *updates*
        * update `scipy` easyblock for scipy >= 1.9 to correctly configure BLAS/LAPACK library to use via Meson (~[WIP PR #2848](https://github.com/easybuilders/easybuild-easyblocks/pull/2848)~ [PR #2862](https://github.com/easybuilders/easybuild-easyblocks/pull/2862))
        * fix TensorFlow easyblock for new versions of Bazel & TensorFlow ([PR #2854](https://github.com/easybuilders/easybuild-easyblocks/pull/2854))
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * **still close to 800 open easyconfig PRs...**
      * bug fixes/reports
        * `Qt5/5.15.5-GCCcore-11.3.0` fails to build on Ubuntu 22.04 ([issue #17059](https://github.com/easybuilders/easybuild-easyconfigs/issues/17059))
        * fix patch for TensorFlow 2.5+ on ARM ([PR #17101](https://github.com/easybuilders/easybuild-easyconfigs/pull/17101))
        * add patch to make ncbi-vdb 3.0.0 compatible with HDF5 1.12.2 ([PR #17140](https://github.com/easybuilders/easybuild-easyconfigs/pull/17140))
        * further relax Jax linalg_test test tolerance ([PR #17095](https://github.com/easybuilders/easybuild-easyconfigs/pull/17095))
      * enhancements
        * add sanity check command to OpenMolcas v22.10 ([PR #17128](https://github.com/easybuilders/easybuild-easyconfigs/pull/17128))
        * add Set::Object extension to Perl 5.32.1 ([PR #17151](https://github.com/easybuilders/easybuild-easyconfigs/pull/17151))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * Finder ([PR #16910](https://github.com/easybuilders/easybuild-easyconfigs/pull/16910))
      * *noteworthy software updates*
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * TensorFlow 2.9.1 ([PR #16008](https://github.com/easybuilders/easybuild-easyconfigs/pull/16008))
        * `SciPy-bundle` v2022.11 with `foss/2022.10` ([PR #16912](https://github.com/easybuilders/easybuild-easyconfigs/pull/16912))
          * WIP because requires update to `scipy` easyblock (see ~[easyblock PR #2848](https://github.com/easybuilders/easybuild-easyblocks/pull/2848)~ [easyblock PR #2862](https://github.com/easybuilders/easybuild-easyblocks/pull/2862))
        * `WRF` v4.4.1 with `foss/2022.10` ([PR #16835](https://github.com/easybuilders/easybuild-easyconfigs/pull/16835))
          * should be updated to `foss/2022b`
          * requires netCDF ([PR #16834](https://github.com/easybuilders/easybuild-easyconfigs/pull/16834))
        * PySCF 2.1.1 ([PR #16862](https://github.com/easybuilders/easybuild-easyconfigs/pull/16862))
            * archetype example of a non-trivial version update...
        * `iomkl/2021b` ([PR #17147](https://github.com/easybuilders/easybuild-easyconfigs/pull/17147))
        * HDF5 1.14.0 ([PR #17093](https://github.com/easybuilders/easybuild-easyconfigs/pull/17093) + [PR #17107](https://github.com/easybuilders/easybuild-easyconfigs/pull/17107) vs [PR #16834](https://github.com/easybuilders/easybuild-easyconfigs/pull/16834))
            * stick to HDF5 1.12.x for 2022b generation, or use latest HDF5 1.14.0?
            * HDF5 supports building in "compatibility mode" for software that is not compatible yet with HDF5 1.14.x
      * changes
        * ...

### Update on porting of EasyBuild docs to MarkDown

* See https://github.com/easybuilders/easybuild-docs
	* preview @ https://docsmd.easybuild.io
		* note: temporary URL, will no longer exist when we switch https://docs.easybuild.io to new docs
* status
  * porting effort complete \o/
  * auto-generated documentation + API are now in place
  * landing page and meny have been fleshed out
  * ready to go?
  * TODO:
	  * fix remaining MarkDown linting issues
	  * make "mkdocs build --strict" pass
		  * requires fix in mkdocs-redirects plugin
		  	* now complains about redirecting HTML URLs, without good reason, see [issue #51](https://github.com/mkdocs/mkdocs-redirects/issues/51)
* ETA for switching https://docs.easybuild.io to new documentation: this week (?)

### Q&A

* ...