(back to [[Conference calls]])

Notes on the **214th** EasyBuild conference call, Wednesday 18 January 2023 (16:00 UTC)

#### Attendees

List of attendees (12):

* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Jasper Grimm (University of York, UK)
* Alexander Grund (TU Dresden, Germany)
* Kenneth Hoste (HPC-UGent)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen & LUST)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jurij Pečar (EMBL, Germany) 
* Jörg Saßmannshausen (Imperial College London, UK)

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
            * very difficult to check whether software installations built with GCCcore/11.2.0 are affected by this
            * reinstalling software built on top rebuilt compiler may be neccessary, although it only affects software using a particular instruction - could affect BLAS, OpenMPI, etc.
        * fix source URL for p7zip v17.x, moved to p7zip-project repo ([#17144](https://github.com/easybuilders/easybuild-easyconfigs/pull/17144))
      * *enhancements*
        * added extensions to R 4.2.1 ([PR #17125](https://github.com/easybuilders/easybuild-easyconfigs/pull/17125)) and R-bundle-Bioconductor 3.15 ([PR #17126](https://github.com/easybuilders/easybuild-easyconfigs/pull/17126))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * UCX-ROCm ([PR #17033](https://github.com/easybuilders/easybuild-easyconfigs/pull/17033))
        * `nvofbf/2022.07` toolchain, incl. NVHPC v22.7, FFTW v3.3.10, FlexiBLAS 3.0.4, OpenBLAS v0.3.20, ... ([PR #16724](https://github.com/easybuilders/easybuild-easyconfigs/pull/16724))
            * use case is mostly VASP
            * still some issues with BLIS (which doesn't seem to support getting built with NVHPC currently), not included as a FlexiBLAS backend in this toolchain, can be fixed if there's a need
            * can't use gfortran in this toolchain, because FlexiBLAS gets built with Intel ABI (calling conventions)
      * *noteworthy software updates*
        * ReFrame v4.0.1 ([PR #17116](https://github.com/easybuilders/easybuild-easyconfigs/pull/17116))
        * numba v0.56.4 ([PR #16814](https://github.com/easybuilders/easybuild-easyconfigs/pull/16814) + [PR #17148](https://github.com/easybuilders/easybuild-easyconfigs/pull/17148))
            * do we really need a numba easyconfig with CUDA included?
      * changes
        * ...
* work in progress
    * **framework**
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to sysconfig.py in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * improve error when checksum dict has no entry for a file ([PR #4150](https://github.com/easybuilders/easybuild-framework/pull/4150))
        * fix to_checksums with None values in dicts and recursion ([PR #4159](https://github.com/easybuilders/easybuild-framework/pull/4159))
        * fix the checksum type check ([PR #4164](https://github.com/easybuilders/easybuild-framework/pull/4164))
            * see also [docs PR #853](https://github.com/easybuilders/easybuild/pull/853)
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
            * Alexander has been pushing back lots of fixes to PyTorch, see https://github.com/pytorch/pytorch/issues/created_by/Flamefire + https://github.com/pytorch/pytorch/pulls/Flamefire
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

* Mikael: iomkl vs iofbf (+ iifbf?)
    * MKL or FlexiBLAS for BLAS/LAPACK
    * iofbf would imply losing compatibility with intel w.r.t. subtoolchains (compiler+BLAS/LAPACK only)
    * build systems need to be aware of FlexiBLAS
    * ComputeCanada has been using iofbf (but toolchains are not exposed to end users)
        * FlexiBLAS defaults to BLIS on AMD systems, MKL on Intel systems
        * in-house framework patch to link to -lflexiblas-intel when using Intel compilers
    * should we consider using FlexiBLAS also in intel toolchain, with MKL as default backend?
        * could be problematic for software that uses symbols from other parts of MKL (outside of BLAS/LAPACK)
    * another aspect is 64-bit integer support
        * FlexiBLAS does have support for this (but we may not be using it currently)
    * would support for listing multiple toolchains in a single easyconfig help?
        * we would still need to test with all these toolchains
        * we currently don't run tests with using different FlexiBLAS backend (like BLIS)
* Mikael: anyone have experience/in-depth knowledge with EGL?
    * JSC has some experts there, we should check if they're open to give an EasyBuild Tech Talk on this topic?
    * VirtuaGL implemented support for EGL, big help for rendering on headless nodes
    * supports leveraging GPUs for using rendering buffer without having a screen
    * hardware vs software rendering
    * see also Mikael's repo @ https://github.com/Micket/gears
* Which CUDA to use for 2022b?
    * CUDA 12.x is the first one to support H100 (?)
    * some trouble emerged with UCC and CUDA 12.0.0
* Mikael: reluctant to port over CuPy patch to newer versions
    * see https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/c/CuPy/CuPy-8.5.0_sanitycheck_fix.patch
    * CuPy easyconfig copies libcuda stubs in postinstallcmds, and patches cupy/__init__.py to remove those stubs and edit itself - yikes!
        * see https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/c/CuPy/CuPy-8.5.0-fosscuda-2020b.eb
    * do we need a way to easily detect whether or not libcuda is provided by the OS?
        * some (boolean) constant set by framework (`OS_LIBCUDA_FOUND`, `GPU_AVAILABLE`, ...)
          ```python
          if OS_LIBCUDA:
              # run tests...
          ```
        * examples for CuPy easyconfig:
          ```python
          # skip import test for cupy if OS doesn't have libcuda.so
          if not OS_LIBCUDA:
              modulename = False
          sanity_check_commands = ["LD_PRELOAD=$EBROOTCUDA/lib/stubs/libcuda.so python -c 'import cupy'"]
          if not GPU_AVAILABLE:
              print_warning = "not running tests, no GPU available"
              ...
          ```