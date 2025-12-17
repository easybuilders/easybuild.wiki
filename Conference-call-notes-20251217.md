(back to [[Conference calls]])

Notes on the **285th** EasyBuild conference call, Wednesday 17 Dec 2025 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (14):

* Ake Sandgren
* Jurij Pečar (EMBL, Germany)
* Bart Verheyde (UCB) Pfizer
* Roberto Scipioni Red Oak Consulting
* Jorge Guerra Garcia (UPM)
* Sébastien Moretti (SIB, Switzerland)
* Andrea Piserchia (E4)
* Georgios Kafanas (University of Luxembourg)
* Jan Reuter (JSC, Germany)
* Jorge Delgado Guerrero (University of Luxembourg)
* Jasper Grimm
* Mikael Ohman
* Bart
* Alexander Grund (ZIH, Dresden, Germany)
* Vladislav Mogilev (BEAR)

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

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ...
  * software updates
    * ...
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

