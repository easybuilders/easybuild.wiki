(back to [[Conference calls]])

Notes on the **168th** EasyBuild conference call, Wednesday March 3rd 2021 (16:00 UTC)

#### Attendees

Alphabetical list of attendees (14):

* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (University of Birmingham, UK)
* Fotis Georgatos (SDSC, Switzerland)
* Victor Holanda (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Terje Kvernes (University of Oslo, Norway)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Robert Mijakovic (LuxProvide)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Compute Canada)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Åke Sandgren (Umeå University, Sweden)
* Davide Vanzo (Microsoft HPC)

#### Agenda

* update on recent developments
* quick update on evaluation of BLIS for '`foss`' toolchain
* revamp of EasyBuild documentation
* Q&A

### Recent developments

* **EasyBuild v4.3.3 was released last week (Tue Feb 23rd)** `\o/`
  * detailed release notes via https://docs.easybuild.io/en/latest/Release_notes.html
  * new project for next release: https://github.com/orgs/easybuilders/projects/12
    * to maintainers: **add issues/PRs you consider important there!**
* `master` branch was renamed to `main` (which seems to become the standard on GitHub)
  * see for example https://github.com/easybuilders/easybuild-framework/pull/3589
  * `master` branch is still there in easyconfigs repo, to avoid breakage in `eb --check-github` w.r.t. token validation
    * but maybe that's only relevant in the *forked* repos?
* recent changes
    * **framework**
      * *bug fixes*
        * fix UTF-8 encoding errors when running EasyBuild with Python 3.0.x-3.6.x ([PR #3565](https://github.com/easybuilders/easybuild-framework/pull/3565))
        * symlink 'lib' to 'lib64' if it doesn't exist ([PR #3580](https://github.com/easybuilders/easybuild-framework/pull/3580))
          * mostly relevant for SLES (which favors `lib64`)
        * include `%(mpi_cmd_prefix)s` and `%(cuda_*)s` templates in output of `--avail-easyconfig-templates` ([PR #3586](https://github.com/easybuilders/easybuild-framework/pull/3586))
          * relevant for auto-generated documentation on templates, see https://docs.easybuild.io/en/latest/version-specific/easyconfig_templates.html
        * fix `$BLAS_LIB_MT` for OpenBLAS, ensure `-lpthread` is included ([PR #3584](https://github.com/easybuilders/easybuild-framework/pull/3584)) **(((not included yet in EB v4.3.3)))**
        * avoid raised exception when getting output from interactive command in `run_cmd_qa` ([PR #3599](https://github.com/easybuilders/easybuild-framework/pull/3599)) **(((not included yet in EB v4.3.3)))**
      * *enhancements*
        * add support for using customized HTTP headers in `download_file` ([PR #2472](https://github.com/easybuilders/easybuild-framework/pull/3472))
        * allow use of alternate envvar(s) to `$HOME` for user modules ([PR #3558](https://github.com/easybuilders/easybuild-framework/pull/3558))
        * add support for intel-compiler compiler toolchain (>= 2021.x versions, oneAPI) ([PR #3581](https://github.com/easybuilders/easybuild-framework/pull/3581))
          * only for "classic" Intel C/C++/Fortran compiler (`icc`, `icpc`, `ifort`)
          * TODO: oneAPI compilers (`icx`, `icpx`, `ifx`, `dpcpp`)
        * advise PR labels in `--review-pr` and add support for `--add-pr-labels` ([PR #3177](https://github.com/easybuilders/easybuild-framework/pull/3177))
        * add support for filtering dependencies by using `False` as version ([PR #3506](https://github.com/easybuilders/easybuild-framework/pull/3506) + [PR #3600](https://github.com/easybuilders/easybuild-framework/pull/3600) <= **to review/merge**)  **(((not included yet in EB v4.3.3)))**
          * use case: dependencies that are not supported on Arm64 or POWER:
            ```python
            dependencies = [("not_on_power", {'arch=*': '1.2.3', 'arch=POWER': False})]
            ```
        * add "Citing" section to module files ([PR #3596](https://github.com/easybuilders/easybuild-framework/pull/3596)) **(((not included yet in EB v4.3.3)))**
          * controlled via new `citing` easyconfig parameter
      * *changes*
        * *(none)*
    * **easyblocks**
      * *bug fixes*
        * make sure the installation of `libiberty.a` in the binutils easyblock goes into a populated directory ([PR #2308](https://github.com/easybuilders/easybuild-easyblocks/pull/2308))
        * fix for building GCC with `--sysroot` on `ppc64le` ([PR #2315](https://github.com/easybuilders/easybuild-easyblocks/pull/2315))
        * fix Boost sanity check on `aarch64` ([PR #2341](https://github.com/easybuilders/easybuild-easyblocks/pull/2341))
        * filter out user packages in LAMMPS easyblock if corresponding dependency isn't included + only set `-DUSER-INTEL` on `x86_64` systems ([PR #2254](https://github.com/easybuilders/easybuild-easyblocks/pull/2254))
        * read MATLAB configuration file in binary mode to avoid UTF-8 encoding errors when using Python 3.6 ([PR #2340](https://github.com/easybuilders/easybuild-easyblocks/pull/2340))
      * *enhancements*
        * new generic easyblock for Intel oneAPI compilers ([PR #2305](https://github.com/easybuilders/easybuild-easyblocks/pull/2305))
          * using `intel-compilers` as software name, including `icc`/`icpc`/`ifort` (classic compilers) + `icx`/`icpx`/`ifx`/`dpcpp` (oneAPI compilers)
        * update impi easyblock for impi 2021.x (oneAPI) ([PR #2313](https://github.com/easybuilders/easybuild-easyblocks/pull/2313))
        * add sanity check commands to GCC (including LTO support) ([PR #2322](https://github.com/easybuilders/easybuild-easyblocks/pull/2322))
        * run motorBike tutorial case as sanity check for recent (community) OpenFOAM versions ([PR #2201](https://github.com/easybuilders/easybuild-easyblocks/pull/2201)) + add `foamMonitor` to sanity checks of OpenFOAM ([PR #2256](https://github.com/easybuilders/easybuild-easyblocks/pull/2256))
        * update PETSc easyblock to take into account that ScaLAPACK installation may not have header files + fix building in parallel ([PR #2348](https://github.com/easybuilders/easybuild-easyblocks/pull/2348)) **(((not included yet in EB v4.3.3)))**
        * update CP2K easyblock w.r.t. running regtest for CP2K v8.1 ([PR #2350](https://github.com/easybuilders/easybuild-easyblocks/pull/2350)) **(((not included yet in EB v4.3.3)))**
        * make OpenCV easyblock aware of protobuf, libwebp and OpenEXR dependencies provided via EasyBuild ([PR #2346](https://github.com/easybuilders/easybuild-easyblocks/pull/2346))
      * *support for new software*
        * `intel-compilers` ([PR #2305](https://github.com/easybuilders/easybuild-easyblocks/pull/2305))
      * *changes*
        * misleading `--accept-eula` configuration option and a wildcard proposal ([issue #3595](https://github.com/easybuilders/easybuild-framework/issues/3595))
          * `--accept-eula` suggests boolean, should be `--accept-eula-for`...
          * + add support for using regular expression patterns rather than only hard strings (`--accept-eula-for='.*'`)
    * **easyconfigs**
      * **over 100** merged easyconfig PRs since last conf call!
      * *bug fixes*
        * fix lack of optimisation for `SHAPEIT4` ([PR #12206](https://github.com/easybuilders/easybuild-easyconfigs/pull/12206), [PR #12207](https://github.com/easybuilders/easybuild-easyconfigs/pull/12207))
        * fix source URL for libspatialite ([PR #12213](https://github.com/easybuilders/easybuild-easyconfigs/pull/12213))
      * *enhancements*
        * verify checksum of all patch files in easyconfigs test suite ([PR #12221](https://github.com/easybuilders/easybuild-easyconfigs/pull/12221))
      * *new software*
        * `intel-compilers` v2020.1 ([PR #11982](https://github.com/easybuilders/easybuild-easyconfigs/pull/11982)) + impi v2021.1 ([PR #12026](https://github.com/easybuilders/easybuild-easyconfigs/pull/12026))
      * *software updates*
        * PyTorch 1.7.1 with `fosscuda/2020b` ([PR #12003](https://github.com/easybuilders/easybuild-easyconfigs/pull/12003))
      * *changes*
        * bump JasPer version to latest 2.0.24 for 2020b generation of easyconfigs + remove easyconfigs for ancient JasPer 2.0.1.4 with GCCcore/10.2.0 ([PR #12277](https://github.com/easybuilders/easybuild-easyconfigs/pull/12277))
* to merge/fix/tackle soon
    * **framework**
      * *bug fixes*
        * using `-fno-math-errno` by default is causing numerical errors ([issue #3598](https://github.com/easybuilders/easybuild-framework/issues/3598))
          * introduced in EasyBuild v3.6.0, see [PR #2388](https://github.com/easybuilders/easybuild-framework/pull/2388)
        * performance improvements for easyconfig parsing ([PR #3555](https://github.com/easybuilders/easybuild-framework/pull/3555))
        * avoid `module use` in Lmod if possible to allow faster execution ([PR #3557](https://github.com/easybuilders/easybuild-framework/pull/3557))
      * *enhancements*
        * add support for using fallback '`arch=*`' key in dependency version specified as arch->version mapping ([PR #3600](https://github.com/easybuilders/easybuild-framework/pull/3600))
          * + add test for using `False` as version in `dependencies` to filter stuff
        * support additional features in easystack files
    * **easyblocks**
      * *bug fixes*
        * correctly determine path to active binutils in TensorFlow easyblock ([PR #2218](https://github.com/easybuilders/easybuild-easyblocks/pull/2218)) *[EESSI, RPATH]*
        * fix taking into account `--sysroot` when installing/using CMake *[EESSI]* ([PR #2247](https://github.com/easybuilders/easybuild-easyblocks/pull/2247) or [PR #2248](https://github.com/easybuilders/easybuild-easyblocks/pull/2248), latter is best option?)
        * treat files/directories of unpacked sources equally in `PackedBinary` generic easyblock ([PR #2306](https://github.com/easybuilders/easybuild-easyblocks/pull/2306))
        * RPackages: Change to using `R_LIBS_SITE` when installing RPackages ([PR #2326](https://github.com/easybuilders/easybuild-easyblocks/pull/2326))/pull/2325))
        * set `$NINJAFLAGS` to make sure Ninja doesn't use all visible cores when building Qt5 ([PR #2338](https://github.com/easybuilders/easybuild-easyblocks/pull/2338))
          * we should probably set `$NINJAFLAGS` more generally (in framework), to ensure we cover other software that uses `ninja` under the hood?
      * *enhancements*
        * enhance OpenBLAS easyblock to make it aware of `optarch` ([PR #1946](https://github.com/easybuilders/easybuild-easyblocks/pull/1946))
          * (still) needs review + testing...
        * enhance test and install step of `CMakePythonPackage` easyblock ([PR #2318](https://github.com/easybuilders/easybuild-easyblocks/pull/2318 ))
        * add support for including PTX code in PyTorch ([PR #2328](https://github.com/easybuilders/easybuild-easyblocks/pull/2328))
        * enhance CUDA support in CP2K easyblock (WIP) ([PR #2349](https://github.com/easybuilders/easybuild-easyblocks/pull/2349))
          * needs more work to control which GPU features CP2K is being built with...
      * *changes*
        * *(nothing)*
      * *new software*
        * add custom easyblock for:
          * `NCCL` (built from source) ([PR #2337](https://github.com/easybuilders/easybuild-easyblocks/pull/2337))
    * **easyconfigs**
      * *bug fixes*
        * *(nothing major?)*        
      * *enhancements*
        * *(nothing major?)*
      * *new software*
        * *(nothing major?)*
      * *software updates*
        * *(nothing major?)*# 

### Quick update on evaluation of BLIS for '`foss`' toolchain

* weekly update meetings on Thu at 14:15 CET
* see notes at https://github.com/easybuilders/easybuild/wiki/BLIS-evaluation
* collecting scripts & test results in https://github.com/easybuilders/blis-eval
* currently:
  * BLIS-based toolchains:
    * `gobff/2020.11` (BLIS version of `foss/2020a`)
    * `gobff/2020b` (BLIS version of `foss/2020b`)
    * `iibff/2020b` (BLIS version of `intel/2020b`)
  * checking different BLAS testing suites
    * [standard BLAS test suite](https://github.com/easybuilders/blis-eval/tree/main/ake/blas-correctness-test)
    * [BLAS-Tester](https://github.com/easybuilders/blis-eval/tree/main/blas-tester)
    * `make check` vs `make test` for BLIS...
  * performance tests
    * [low-level benchmarks with `dgemm`](https://github.com/easybuilders/blis-eval/tree/main/low-level/dgemm)
    * [BLIS benchmarks for BLAS level 3 functions](https://github.com/flame/blis/tree/master/test/3)
  * app testing
    * CP2K (WIP)
    * [numpy](https://github.com/easybuilders/blis-eval/tree/main/apps/python)
  * Mikael: any experiences with CMake-based builds?
    * Sebastian has an example where it just worked
    * Is CMake's standard FindBLAS aware of it?
    * BLIS MT lib was renamed in AMD fork and not auto-detected?

### Revamp of EasyBuild documentation

* https://docs.easybuild.io
* current status
  * hosted on readthedocs.io
  * `.rst` format (rendered by Sphinx)
  * some stuff is missing:
    - using a custom module naming schemes
    - writing easyconfig for (bundles of) Python package(s)
  * some pages in dire need of a refresh/update
    - `pip install` should be highlighted as recommended way of installing
* EasyBuild tutorial (https://easybuilders.github.io/easybuild-tutorial) not integrated in current documentation
* `mkdocs` is a way better tool
  * easier to work on documentation locally, trivial to get (live) preview of changes
  * also supported by readthedocs.io
  * `.md` (Markdown) format, so requires "porting" of `.rst` documentation
* working group to revamp docs + port to `mkdocs`?
* set up a starting point with a couple of pages + auto-ported `.rst` to `.md` (with `pandoc`)
* involve people who are quite new to EasyBuild to help out with this

### Q&A

* Mikael: updates on merging of `foss` and `fosscuda` toolchains?
  * can we "hot swap" in a UCX with CUDA support?
  * make it configurable in EasyBuild which UCX is picked up (with or without CUDA)?
    * add support to configure EasyBuild to it knows it's installing software for a GPU system?
  * Åke: or just rebuild UCX (on GPU systems) once we have a compatible CUDA available?
    * that's perhaps a bit painful to do in production...
  * Bart: UCX has good plugin support
    * we could also install the GPU-specific part of UCX as a separate module, which sets the right `$UCX_*` environment variables?
  * let's make sure we merge `foss` and `fosscuda` for the 2021a common toolchains...