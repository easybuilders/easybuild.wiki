(back to [[Conference calls]])

Notes on the **279th** EasyBuild conference call, Wednesday 24 Sept 2025 (15:00 UTC / 17:00 CEST)

#### Attendees

List of attendees (15):

* Xavier Besseron (LuxProvide, Luxembourg)
* Simon Branford (Univ. of Birmingham, UK)
* Jorge Delgado Guerrero (University of Luxembourg)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Alexander Grund (ZIH, Dresden, Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Emik Lin (Univ. of Hong Kong)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sébastien Moretti (SIB, Switzerland)
* Bart Oldeman (McGill, CQ, Digital Research Alliance Canada)
* Jan Reuter (JSC, Germany)
* Jörg Saßmannshausen (Imperial College London, UK)
* Cintia Willemyns (Vrije Universiteit Brussel, Belgium)



#### Agenda

* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.1.1 (6 July 2025)
* next (stable) EasyBuild release: EasyBuid v5.1.2 *(ETA: ASAP)*
    * [framework milestone](https://github.com/easybuilders/easybuild-framework/milestone/111)
    * [easyblocks milestone](https://github.com/easybuilders/easybuild-easyblocks/milestone/100)
    * [easyconfigs milestone](https://github.com/easybuilders/easybuild-easyconfigs/milestone/104)
    * TODO:
        * figure out broken `test_github_from_pr_x` in framework test suite
        * update release notes (WIP)
        * regression testing (WIP)
    * **release of EasyBuild v5.1.2 currently scheduled for Fri 26 Sept'25**
* hopefully relatively quick release of EasyBuild v5.2.0 afterwards
    * incl. support for LLVM-based toolchain, NVHPC toolchain, etc.
    * ETA end Oct'25 (?)

#### News

* Early announcement: **11th EasyBuild User Meeting (EUM'26)** will take place Tue-Thu 21-23 April 2026 in Guimarães (Portugal), home of Deucalion EuroHPC system, co-organised with MACC (EuroHPC Hosting Entity)
    * https://easybuild.io/eum26 will be created soon to make it official

#### Merge sprints

- future easyconfigs merge sprints planned:
    - Mon 13 Oct 2025
    - Mon 15 Dec 2025
    - Mon 16 Feb 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months

#### Merged PRs

*(changed made in PRs marked with `*` are included latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  * ...

* **framework** *(merged PRs)*
  * *bug fixes*
    - keep `ModuleTool.mod_paths` in sync with `$MODULEPATH` in `ModuleTool.load()` ([PR #4991](https://github.com/easybuilders/easybuild-framework/pull/4991))
    - fix failure to resolve templates in `tests` easyconfig parameter ([PR #4994](https://github.com/easybuilders/easybuild-framework/pull/4994))
    - update regex used in `Lmod.get_setenv_value_from_modulefile` ([PR #4998](https://github.com/easybuilders/easybuild-framework/pull/4998))
        - to fix compatibility with Lmod 8.7.60+ because of change in output of `module show` for module files in Tcl syntax (see also [Lmod issue #792](https://github.com/TACC/Lmod/issues/792))
  * *enhancements*
    - ...
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - accept arguments for `sanity_check_step` in HPL easyblock ([PR #3904](https://github.com/easybuilders/easybuild-easyblocks/pull/3904))
    - Load module in `Bundle` easyblock instead of components ([PR #3905](https://github.com/easybuilders/easybuild-easyblocks/pull/3905))
    - Make HPL easyblock intel-aware + allow running the `xhpl` benchmark as a test ([PR #3917](https://github.com/easybuilders/easybuild-easyblocks/pull/3917))
    - resolve templates in `CmdCp` easyblock ([PR #3918](https://github.com/easybuilders/easybuild-easyblocks/pull/3918))
    - update WPS easyblock to patch CPP to replace the use of hardcoded `/usr/bin/cpp` ([PR #3919](https://github.com/easybuilders/easybuild-easyblocks/pull/3919))
    - fix `FATAL ERROR` regex to not match printf lines in OpenBLAS easyblock ([PR #3923](https://github.com/easybuilders/easybuild-easyblocks/pull/3923))
    - fix unresolved templates in `modextravars`/`modextrapaths` of `Bundle` components ([PR #3940](https://github.com/easybuilders/easybuild-easyblocks/pull/3940))
  * *enhancements*
    - enhance `Bundle` easyblock to show status of component installation ([PR #3783](https://github.com/easybuilders/easybuild-easyblocks/pull/3783))
    - set required Python environment variables when installing `lammps` Python package ([PR #3915](https://github.com/easybuilders/easybuild-easyblocks/pull/3915))
  * *updates*
    - update jaxlib easyblock for jax/jaxlib v0.6.2 and v0.7.0 ([PR #3852](https://github.com/easybuilders/easybuild-easyblocks/pull/3852))
  * *changes*
    - change buildenv easyblock: use `python3` as default path to Python executable in RPATH wrapper scripts ([PR #3910](https://github.com/easybuilders/easybuild-easyblocks/pull/3910))
    - limit parallelism of OpenBLAS tests with `parallel` property ([PR #3936](https://github.com/easybuilders/easybuild-easyblocks/pull/3936))
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI*
    - ...

* **easyconfigs** *(merged PRs)*

  * ***~100** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - add patch to re-enable -rpath-link for builds with Meson 1.8.2 ([PR #23375](https://github.com/easybuilders/easybuild-easyconfigs/pull/23375))
    - add explicit `libxml2` and `libffi` dependencies to LLVM 11.x/12.x/14.x ([PR #23603](https://github.com/easybuilders/easybuild-easyconfigs/pull/23603))
    - fix patch for torchtext to use system libraries, to fix linking of RE2 in both PyTorch-bundle and torchtext ([PR #23823](https://github.com/easybuilders/easybuild-easyconfigs/pull/23823))
    - add Simple-DFTD3 as dependency for CREST to avoid it being downloaded during the build ([PR #23831](https://github.com/easybuilders/easybuild-easyconfigs/pull/23831))
    - use `%%(source)s` in STREAM easyconfigs ([PR #23841](https://github.com/easybuilders/easybuild-easyconfigs/pull/23841))
    - fix typo in `%(version)s` template in easyconfig for AlphaFold v2.3.2 w/ CUDA 12.1.1 ([PR #23850](https://github.com/easybuilders/easybuild-easyconfigs/pull/23850))
    - move Biopython down to `gfbf` toolchain level ([PR #23870](https://github.com/easybuilders/easybuild-easyconfigs/pull/23870))
    - fix meson options for matplotlib 3.9+ ([PR #23872](https://github.com/easybuilders/easybuild-easyconfigs/pull/23872))
    - add patch for Boost 1.85.0 to fix UB on flat_map/multimap containers ([PR #23890](https://github.com/easybuilders/easybuild-easyconfigs/pull/23890))
    - add missing ICU dependency to Xerces-C++ ([PR #23896](https://github.com/easybuilders/easybuild-easyconfigs/pull/23896))
    - consistently apply patch for recent OpenMPI versions to fix compatibility with recent GPFS versions (PRs [#23908](https://github.com/easybuilders/easybuild-easyconfigs/pull/23908), [#23911](https://github.com/easybuilders/easybuild-easyconfigs/pull/23911))
    - add patch to LLVM 20.1.8 to better support CUDA 13 and Blackwell GPUs ([PR #23940](https://github.com/easybuilders/easybuild-easyconfigs/pull/23940))
    - add patch to fix failing tests for `Net::SSLeay` 1.92 and `IO::Socket::SSL` 2.083 in Perl-bundle-CPAN easyconfigs ([PR #23967](https://github.com/easybuilders/easybuild-easyconfigs/pull/23967))
        - required on RHEL 9.6 due to OpenSSL 3.2.x
    - add missing zlib + zstd dependencies for Clang 18.1.8 ([PR #23983](https://github.com/easybuilders/easybuild-easyconfigs/pull/23983))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    * jax v0.7.0 w/ `gfbf/2025a` ([PR #23530](https://github.com/easybuilders/easybuild-easyconfigs/pull/23530))
    * LLVM 20.1.7 ([PR #23144](https://github.com/easybuilders/easybuild-easyconfigs/pull/23144))
    * numba v0.62.0 w/ `foss/2025a` ([PR #23918](https://github.com/easybuilders/easybuild-easyconfigs/pull/23918)) and `foss/2025b` ([PR #23599](https://github.com/easybuilders/easybuild-easyconfigs/pull/23599))
        * incl. test suite
        * using vanilla LLVM as dependency
    * QuantumESPRESSO 7.5 ([PR #23799](https://github.com/easybuilders/easybuild-easyconfigs/pull/23799))
    * SciPy-bundle v2025.07 w/ `iimkl/2025b` ([PR #23826](https://github.com/easybuilders/easybuild-easyconfigs/pull/23826))
  * *cleanup*
    - ...
  * *changes*
    - ...

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * add blog post about reproducible tarballs ([blog PR #9](https://github.com/easybuilders/easybuild-blog/pull/9))
  * add FlexiBLAS blog post ([blog WIP PR #13](https://github.com/easybuilders/easybuild-blog/pull/13))
  * Added documentation for entrypoints ([docs WIP PR #331](https://github.com/easybuilders/easybuild-docs/pull/331))
  * Environment Modules description improvements ([docs PR #342](https://github.com/easybuilders/easybuild-docs/pull/342))

* **framework** *(open PRs + issues)*
  * *bugs*
    - Make sure cached easyconfigs don't get modifed ([PR #4818](https://github.com/easybuilders/easybuild-framework/pull/4818))
    - RPATH wrappers may be ignored if `/tmp` is mounted with `/noexec` ([issue #4910](https://github.com/easybuilders/easybuild-framework/issues/4910))
  * *enhancements*
    - implementing a new LLVM based toolchain ([PR #4914](https://github.com/easybuilders/easybuild-framework/pull/4914))
        - related PRs:
            - Changes to easyblocks needed to work with the new LLVM toolchain ([easyblocks PR #3759](https://github.com/easybuilders/easybuild-easyblocks/pull/3759))
            - Add LLVM toolchain support for Boost ([easyblocks PR #3855](https://github.com/easybuilders/easybuild-easyblocks/pull/3855))
    - proposed changes to make EasyBuild plugin-able through entrypoints ([PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918))
    - make NVHPC a full toolchain with nvidia-compilers, NVHPCX and NVBLAS ([PR #4927](https://github.com/easybuilders/easybuild-framework/pull/4927))
    - `click` CLI wrapper around normal CLI ([PR #4961](https://github.com/easybuilders/easybuild-framework/pull/4961))
    - Allow generation of oversubscription flags through `mpi_cmd_for` ([PR #4995](https://github.com/easybuilders/easybuild-framework/pull/4995))
        - see also [easyblocks PR #3920: Test oversubscription implemented in framework with HPL easyblock)](https://github.com/easybuilders/easybuild-easyblocks/pull/3920)
    - Add `return_conflicts` options to `check_conflicts` function and enhance tests ([PR #5000](https://github.com/easybuilders/easybuild-framework/pull/5000))
  * *code cleanup*
    - ...
  * *changes*
    - Deprecate support for running EasyBuild with Python < 3.9 ([PR #4966](https://github.com/easybuilders/easybuild-framework/pull/4966))
    - Make command environment of shell commands more discoverable in the log ([PR #4999](https://github.com/easybuilders/easybuild-framework/pull/4999))
  * *tests*
    - also with test Python 3.14 ([WIP PR #4992](https://github.com/easybuilders/easybuild-framework/pull/4992))
        - premature since Python 3.14 is not released yet (only RCs)
        - only 2 failing tests, one of which due to `3.14.0rc2` version

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - ...
  * enhancements
    - Add test for PyTorch test-results (XML files) parsing ([PR #3803](https://github.com/easybuilders/easybuild-easyblocks/pull/3803))
    - add dummy minor version to default CUDA version in NVHPC if not present ([PR #3924](https://github.com/easybuilders/easybuild-easyblocks/pull/3924))
    - enhance `PythonPackage` easyblock to error out when only build-options are given for pip-based Python package installation ([PR #3925](https://github.com/easybuilders/easybuild-easyblocks/pull/3925))
    - use `clean_dir` instead of `remove_dir` on installation directory in various easyblocks (PRs [#3926](https://github.com/easybuilders/easybuild-easyblocks/pull/3926), [#3927](https://github.com/easybuilders/easybuild-easyblocks/pull/3927), [#3928](https://github.com/easybuilders/easybuild-easyblocks/pull/3928), [#3929](https://github.com/easybuilders/easybuild-easyblocks/pull/3929), [#3930](https://github.com/easybuilders/easybuild-easyblocks/pull/3930), [#3931](https://github.com/easybuilders/easybuild-easyblocks/pull/3931), [#3932](https://github.com/easybuilders/easybuild-easyblocks/pull/3932), [#3933](https://github.com/easybuilders/easybuild-easyblocks/pull/3933), [#3934](https://github.com/easybuilders/easybuild-easyblocks/pull/3934), [#3935](https://github.com/easybuilders/easybuild-easyblocks/pull/3935))
    - add `-DCACHE_SECTOR_SIZE_READONLY` to when building BLIS for A64FX ([PR #3938](https://github.com/easybuilders/easybuild-easyblocks/pull/3938))
  * *updates*
    - Update CP2K easyblock for v2024 and v2025 ([PR #3892](https://github.com/easybuilders/easybuild-easyblocks/pull/3892))
    - Update LAMMPS easyblock: v2025 fix + extra tests ([PR #3894](https://github.com/easybuilders/easybuild-easyblocks/pull/3894))
    - update numpy easyblock for SciPy-bundle v2024.05 w/ `iimkl/2024a` ([PR #3922](https://github.com/easybuilders/easybuild-easyblocks/pull/3922))
  * *changes*
    - change LLVM EasyBlock to not apply concurrency workaround for pre-release LLVM 20 ([PR #3937](https://github.com/easybuilders/easybuild-easyblocks/pull/3937))
  * *code cleanup*
    - ...
  * *new easyblocks*
    - ...

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - add patch for FlexiBLAS v3.3.1 to disable `-ftree-vectorize` for netlib LAPACK ([PR #23974](https://github.com/easybuilders/easybuild-easyconfigs/pull/23974))
        - alternatives being considered...
        - only relevant on recent AMD systems (Genoa/Zen4 or Turin/Zen5), for relatively old toolchains (`foss/2023a` + `foss/2023b`)
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ...
  * software updates
    * PyTorch v2.3.0 w/ `foss/2023b` + CUDA 12.4.0 ([PR #23553](https://github.com/easybuilders/easybuild-easyconfigs/pull/23553))
    * PyTorch v2.6.0 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23433](https://github.com/easybuilders/easybuild-easyconfigs/pull/23433))
    * PyTorch v2.7.1 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23923](https://github.com/easybuilders/easybuild-easyconfigs/pull/23923))
    * CP2K v2025.2 w/ `foss/2025a` ([PR #23696](https://github.com/easybuilders/easybuild-easyconfigs/pull/23696))
    * OpenFOAM v13 w/ `foss/2025a` ([PR #23716](https://github.com/easybuilders/easybuild-easyconfigs/pull/23716))
        * blocked by gnuplot 6.0.3 ([PR #23647](https://github.com/easybuilders/easybuild-easyconfigs/pull/23647)) and ParaView v6.0.0 ([PR #23671](https://github.com/easybuilders/easybuild-easyconfigs/pull/23671))
    * TensorFlow 2.18.1 w/ `foss/2024a` ([PR #22921](https://github.com/easybuilders/easybuild-easyconfigs/pull/22921))
    * NVHPC 25.9 ([PR #23989](https://github.com/easybuilders/easybuild-easyconfigs/pull/23989))
  * *changes*
    * use generic version of RAxML v8.2.13 as dependency for bcgTree and Parsnp ([PR #23975](https://github.com/easybuilders/easybuild-easyconfigs/pull/23975))


### Common toolchains

#### `2025b`

- `foss/2025b` + `intel/2025b` defined, easyconfigs will be included in upcoming EasyBuild v5.1.2 release ([easyconfigs PR #23708](https://github.com/easybuilders/easybuild-easyconfigs/pull/23708))
- [lots of relevant easyconfig PRs merged already](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc+label%3A2025b)

#### `2026a`

- ETA early 2026
- will likely use GCC 15.x as base...

### Q&A / other

* Jörg: puzzling test failures for OpenBabel PR
    * https://github.com/easybuilders/easybuild-easyconfigs/pull/23927
    * now failing, was working fine before (see also boegelbot test report)
    * segfaults in several tests
* Jörg: NWChem with PLUMED w/ i8
    * NWChem downloads old version of PLUMED (and patching it) with own BLAS/LAPACK
    * Can we provide an easyconfig for PLUMED w/ i8?
    * @Jörg: please share relevant easyconfigs/patches so other who are interested can help