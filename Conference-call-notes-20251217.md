(back to [[Conference calls]])

Notes on the **285th** EasyBuild conference call, Wednesday 17 Dec 2025 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (14):

* Ake Sandgren
* Jurij Pecar
* Bart Verheyde (UCB) Pfizer
* Roberto Scipioni Red Oak Consulting
* Jorge Guerra Garcia (UPM)
* Sebastien Moretti
* Andrea Piserchia (E4)
* Georgios Kafanas (ULHPC)
* Jan Reuter (JSC)
* Jorge Delgado Guerrero (UPM)
* Jasper Grimm
* Mikael Ohman
* Bart
* Alexander Grund
* Vladislav Mogilev (BEAR)

* Jorge Delgado Guerrero (University of Luxembourg)
* Bob Dröge (Univ. of Groningen, The Netherlands)
* Davide Grassano (CECAM)
* Alexander Grund (ZIH, Dresden, Germany)
* Sven Hansen (RWTH, Germany)
* Kenneth Hoste (HPC-UGent)
* Georgios Kafanas (University of Luxembourg)
* Kurt Lust (UAntwerpen & LUMI User Support Team)
* Sébastien Moretti (SIB, Switzerland)
* Jurij Pečar (EMBL, Germany)
* Jan Reuter (JSC, Germany)
* Alexandre Strube (JSC, Germany)
* Alain van Hoof (TU Eindhoven, The Netherlands)
* Helena Vela Beltran (Do IT Now Spain)

#### Agenda

* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.1.2 (26 Sept 2025)
* next (stable) EasyBuild release: EasyBuid v5.2.0 *(ETA: ASAP)*
    * incl. support for LLVM-based toolchain, NVHPC toolchain, etc.
    * window of opportunity for merging PRs to be included in EasyBuild v5.2.0 has closed, `5.2.x` branch created in framework for release.
    * one remaining blocking PR: https://github.com/easybuilders/easybuild-easyblocks/pull/3803
    * planning to start regression test & start preparing release notes end of this week...

#### News

* 11th EasyBuild User Meeting: 21-23 April 2026 @ Portugal, see https://easybuild.io/eum26

#### Merge sprints

- Dec 15 merge sprint, open easyconfig PRs 575 -> 533. 
- future easyconfigs merge sprints planned:
    - Mon 16 Feb 2026
    - Mon 13 Apr 2026
    - Mon 15 Jun 2026
    - Mon 17 Aug 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months
- at some point a sprint to revise & close outdated open issues

#### Merged PRs

*(changed made in PRs marked with `*` are included in latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  * ...

* **framework** *(merged PRs)*
  * *enhancements*
    - `*` Don't show command string again when showing in which folder it runs ([PR #5003](https://github.com/easybuilders/easybuild-framework/pull/5003))
    - `*` make NVHPC a full toolchain with nvidia-compilers, NVHPCX, NVBLAS, and NVScaLAPACK ([PR #4927](https://github.com/easybuilders/easybuild-framework/pull/4927))
    - `*` Add `--keep-going` option to fail at the end not at first failing installation + use proper exit code as determined by `main` function ([PR #5022](https://github.com/easybuilders/easybuild-framework/pull/5022))
    - `*` Vendor copy of `tomli-w` 1.2.0, use it to implement `dump_toml` function in `easybuild.tools.filetools` ([PR #5071](https://github.com/easybuilders/easybuild-framework/pull/5071))
    - `*` Vendor a copy of `tomli` in `easybuild.tools.tomllib` ([PR #5063](https://github.com/easybuilders/easybuild-framework/pull/5063))
    - `*` allow `f` suffix in CUDA compute capabilities ([PR #5067](https://github.com/easybuilders/easybuild-framework/pull/5067))
    - `*` Handle `post_install_patches` in GitHub uploads ([PR #5016](https://github.com/easybuilders/easybuild-framework/pull/5016))
    - `*` Improve test report formatting ([PR #5018](https://github.com/easybuilders/easybuild-framework/pull/5018))
    - `*` Add support for `--disable-robot` ([PR #4781](https://github.com/easybuilders/easybuild-framework/pull/4781))
    - `*` Make command environment of shell commands more discoverable in the log ([PR #4999](https://github.com/easybuilders/easybuild-framework/pull/4999))
    - `*` Remove escaping when converting `EasyBuildError` to a string ([PR #5009](https://github.com/easybuilders/easybuild-framework/pull/5009))
    - `*` add `search_path_vars_headers` and `search_path_vars_linker` properties to `Toolchain` ([PR #5031](https://github.com/easybuilders/easybuild-framework/pull/5031))
    - `*` deprecate support for running EasyBuild with Python < 3.9 ([PR #4966](https://github.com/easybuilders/easybuild-framework/pull/4966))
    - `*` Implementing a new LLVM based toolchain ([PR #5018](https://github.com/easybuilders/easybuild-framework/pull/5018))
    - `*` add custom GitHub Actions workflow to run tests with Python 3.6 in Ubuntu 20.04 container ([PR #4790](https://github.com/easybuilders/easybuild-framework/pull/4790))
    - `*` Set $___EASYBUILD___ environment variable to 'EasyBuild' to indicate that you're in an EasyBuild session ([PR #5058](https://github.com/easybuilders/easybuild-framework/pull/5058))
  * *bug fixes*
    - `*` fix subtoolchains for nvompi + old NVHPC toolchains, and mark nvidia-compilers as optional subtoolchain since it's only used for recent NVHPC versions ([PR #5073](https://github.com/easybuilders/easybuild-framework/pull/5073))
    - `*` Don't append empty component to `start_dir` in `EasyBlock.guess_start_dir` ([PR #5057](https://github.com/easybuilders/easybuild-framework/pull/5057))
    - `*` Fix typo in `EasyConfig.update` error message ([PR #5072](https://github.com/easybuilders/easybuild-framework/pull/5072))
    - `*` Add back CI for Python 3.6 by using pyenv ([PR #5064](https://github.com/easybuilders/easybuild-framework/pull/5064))
    - `*` fix test_github_det_commit_status by using more recent commits ([PR #5066](https://github.com/easybuilders/easybuild-framework/pull/5066))


* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - ...
  * *enhancements*


* **easyconfigs** *(merged PRs)*

  * ***~100,000** easyconfig PRs were merged since last conf call \o/*
  * *bug fixes/reports*
    - ...

#### Open (active) PRs

**PRs marked with `(***)` are considered blockers for releasing EasyBuild v5.2.0**
  * `***` Fix issues with PyTorch test-results (XML files) parsing and add tests
([PR #5072](https://github.com/easybuilders/easybuild-easyblocks/pull/3803))
 
* **blog/docs** *(open PRs + issues)*
  * ...

* **framework** *(open PRs + issues)*
  * ...

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Set required environment variables in Python sanity check ([PR #3913](https://github.com/easybuilders/easybuild-easyblocks/pull/3913))
    - `buildenv` block uses setenv and does not recognise PATH-like variables ([issue #4004](https://github.com/easybuilders/easybuild-easyblocks/issues/4004))
  * enhancements
    - `(***)` Add test for PyTorch test-results (XML files) parsing ([PR #3803](https://github.com/easybuilders/easybuild-easyblocks/pull/3803))
        - would be nice to also merge PR for PyTorch 2.7.1 + CUDA (see [easyconfigs PR #23923](https://github.com/easybuilders/easybuild-easyconfigs/pull/23923))
        - is it worth the effort to still have a CPU-only PyTorch
            - CUDA-enabled PyTorch also supports running CPU-only anyway
            - yes, there are use cases for this
                - PyTorch installation on a CPU-only cluster, where CUDA should not be installed (to avoid confusing users)
                - PyTorch as dependency for CPU-only tools that don't do heavy computation
        - description of PyTorch without CUDA shouldn't claim it provides GPU support
    - enhance LLVM easyblock to allow control over `$LLVM_PARALLEL_LINK_JOBS` ([PR #3971](https://github.com/easybuilders/easybuild-easyblocks/pull/3971))
        - to help deal excessive memory requirements when building LLVM, see also [issue #3970](https://github.com/easybuilders/easybuild-easyblocks/issues/3970)
        - requires using Ninja, make sense to aim for this with LLVM 21+
    - enhance GROMACS easyblock to provide more control over building `gmxapi` Python package ([PR #3982](https://github.com/easybuilders/easybuild-easyblocks/pull/3982))
    - enhance GROMACS easyblock to improve control over PLUMED support (native vs. patching) ([PR #3984](https://github.com/easybuilders/easybuild-easyblocks/pull/3984))
    - Implement merging `Cargo.toml` file with workspace file ([PR #3988](https://github.com/easybuilders/easybuild-easyblocks/pull/3988))
        - ways to avoid implementing our own TOML parser
        - use `tombllib` which is available in Python 3.11, vendor it in EaysBuild framework to use in older versions
        - see https://github.com/python/cpython/tree/3.14/Lib/tomllib
    - Improve Mathematica easyblock to support license server configuration and version-specific executable names ([PR #3991](https://github.com/easybuilders/easybuild-easyblocks/pull/3991))
    - Create lockfile for Cargo package if missing ([PR #3995](https://github.com/easybuilders/easybuild-easyblocks/pull/3995))
    - Allow FlexiBLAS to link to MKL with LLVM ([PR #3997](https://github.com/easybuilders/easybuild-easyblocks/pull/3997))
    - enhance QuantumESPRESSO easyblock to bind to 1 socket by default in test step ([PR #3998](https://github.com/easybuilders/easybuild-easyblocks/pull/3998))
        - doesn't fully fix the problem that it intends to fix, but it does help in some contexts, and doesn't seem to hurt in others, so can be merged
  * *updates*
    - Update CP2K easyblock for v2024 and v2025 ([PR #3892](https://github.com/easybuilders/easybuild-easyblocks/pull/3892))
    - Update jaxlib easyblock for jax 0.6.2 with CUDA-12.6.0 ([PR #3951](https://github.com/easybuilders/easybuild-easyblocks/pull/3951))
    - enhance GROMACS easyblock to add support for optarch X86-64-V? notation ([PR #3981](https://github.com/easybuilders/easybuild-easyblocks/pull/3981))
    - Update GAMESS easyblock for 20240715-R2 ([PR #3990](https://github.com/easybuilders/easybuild-easyblocks/pull/3990))
    - update binutils easyblock to handle libzstd in binutils 2.40+ ([PR #3966](https://github.com/easybuilders/easybuild-easyblocks/pull/3966))
  * *changes*
    - Make `CargoPythonPackage` the default class for extensions/components of `CargoPythonBundle` ([PR #3993](https://github.com/easybuilders/easybuild-easyblocks/pull/3993))
    - Call Cargo configure step from `CargoPythonPackage` ([PR #3996](https://github.com/easybuilders/easybuild-easyblocks/pull/3996))
  * *code cleanup*
    - Enable flake8-comprehension code style check and fix issues ([PR #3989](https://github.com/easybuilders/easybuild-easyblocks/pull/3989))
  * *new easyblocks*
    - add custom easyblock for Kokkos ([PR #3893](https://github.com/easybuilders/easybuild-easyblocks/pull/3893))
    - new easyblock for sentaurus ([PR #4001](https://github.com/easybuilders/easybuild-easyblocks/pull/4001))

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ...
  * software updates
    * PyTorch v2.3.0 w/ `foss/2023b` + CUDA 12.4.0 ([PR #23553](https://github.com/easybuilders/easybuild-easyconfigs/pull/23553))
    * PyTorch v2.6.0 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23433](https://github.com/easybuilders/easybuild-easyconfigs/pull/23433))
    * PyTorch v2.7.1 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23923](https://github.com/easybuilders/easybuild-easyconfigs/pull/23923))
    * CP2K v2025.2 w/ `foss/2025a` ([PR #23696](https://github.com/easybuilders/easybuild-easyconfigs/pull/23696))
    * R-bundle-Bioconductor v3.22 w/ `foss/2025b` ([PR #24469](https://github.com/easybuilders/easybuild-easyconfigs/pull/24469))
  * *changes*
    * ...

### LLVM toolchain effort

- framework & easyblock PRs have been battle-tested, and merged
- specific issues, like individual test failures in math libraries on specific CPUs, will need to be followed up
- problem with Autoconf, only pops up when using `-march=native`
    - fixed with [easyconfigs PR #24699](https://github.com/easybuilders/easybuild-easyconfigs/pull/24669)
    - Jan is looking into contributing this fix upstream

### Common toolchains

- 

#### `2026a`

- ETA early 2026
- will likely use GCC 15.x as base
    - will be a bit painful because default C standard has been changed
- being considered:
    - use `zlib-ng` instead of `zlib` across the board
        - introduce detection for using `zlib` dependency in easyconfigs test suite

### Q&A / other

* Bart Verheyde: RELION https://github.com/easybuilders/easybuild-easyconfigs/pull/19678
Jasper:
I've been working on an updated PR based on my old PR for RELION; I've been waiting on the new PyTorch
19678 is mine, I'm working on an updated version
I've been waiting for PyTorch w/CUDA for a new toolchain
some of the more hacky stuff in the easyconfig will be simpler now that we have the Dataset easyblock
which will help review
it's complicated, lots of different ways to install/configure it. Lots of people have their own ideas about what is important
I tried to get a sensible base install that is easy enough to modify
getting it to this point was tricky, their upstream docs involve overlaying a conda env on the compiled RELION code. obviously we'd rather avoid conda
I'll open a PR in the new year I thikn
they're also allergic to bumping the version lol

