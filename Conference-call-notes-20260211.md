(back to [[Conference calls]])

Notes on the **288th** EasyBuild conference call, Wednesday 11 Feb 2026 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (17):

* Jorge Delgado Guerrero (University of Luxembourg)
* Loris Ercole (CECAM)
* Davide Grassano (CECAM)
* Jasper Grimm (University of York, UK)
* Alexander Grund (ZIH, Dresden, Germany)
* Kenneth Hoste (HPC-UGent)
* Adam Huffman (University of Oxford, UK)
* Georgios Kafanas (University of Luxembourg)
* Kurt Lust (UAntwerpen & LUMI User Support Team)
* Vladislav Mogilev (Univ. of Birmingham, UK)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill, Calcul Québec, Digital Research Alliance Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Åke Sandgren (Umeå University, Sweden)
* Roberto Scipioni (Red Oak Consulting)

#### Agenda

* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.2.0 (23 Dec 2025)
* next (stable) EasyBuild release: EasyBuild v5.2.1
    * ETA: mid Feb'26
    * [framework milestone](https://github.com/easybuilders/easybuild-framework/milestone/113)
    * [easyblocks milestone](https://github.com/easybuilders/easybuild-easyblocks/milestone/102)

#### News

* 11th EasyBuild User Meeting: 21-23 April 2026 @ Portugal, see https://easybuild.io/eum26
    * registration will be opened *really* soon
        * awaiting confirmation on venue details, hotel suggestions
    * starting to puzzle together draft agenda, ideas/suggestions welcome!
    * Robert McLay will be joining us in-person at EUM'26
* EasyBuild User Survey
    * coming (really) soon...

#### Merge sprints

- future easyconfigs merge sprints planned:
    - **Mon 16 Feb 2026**
    - Mon 13 Apr 2026
    - Mon 15 Jun 2026
    - Mon 17 Aug 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months
- at some point a sprint to revise & close outdated open issues

#### Merged PRs

*(changed made in PRs marked with `*` are included latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  * ...

* **framework** *(merged PRs)*
  * *bug fixes*
    - Properly handle toolchains defining openmp toolchain opt as dict ([PR #5093](https://github.com/easybuilders/easybuild-framework/pull/5093))
    - Ensure git repo URL does not contan double slashes due to trailing slash in source URL ([PR #5097](https://github.com/easybuilders/easybuild-framework/pull/5097))
    - fix sub-toolchains of NVHPC and NVHPCToolchain and load each one where appropriate ([PR #5103](https://github.com/easybuilders/easybuild-framework/pull/5103))
    - don't require installation prefix for toolchain dependencies that are an external module ([PR #5108](https://github.com/easybuilders/easybuild-framework/pull/5108))
        - bug fix relevant for use of EasyBuild on LUMI
  * *enhancements*
    - Add LLVM toolchains using ParaStationMPI ([PR #5094](https://github.com/easybuilders/easybuild-framework/pull/5094))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - change NVHPCToolchain deprecation warning to simple warning in unit tests ([PR #5105](https://github.com/easybuilders/easybuild-framework/pull/5105))
    - Fix broken CI for Python>=3.12 ([PR #5111](https://github.com/easybuilders/easybuild-framework/pull/5111))
        - temporary workaround to fix problem in the tests, we need a better way to avoid crashes when `python-graph-dot` is installed (unmaintained since 2012 :scream:)
        - see also [issue #5110](https://github.com/easybuilders/easybuild-framework/issues/5110)
  * *other*
    - ...

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - Fix missed sanity check in custom easyblock for GCC ([PR #4041](https://github.com/easybuilders/easybuild-easyblocks/pull/4041))
    - Fix duplicate self parameter in `Bundle` easyblock ([PR #4057](https://github.com/easybuilders/easybuild-easyblocks/pull/4057))
  * *enhancements*
    - update ELPA easyblock to make it aware of NVHPC toolchain compiler ([PR #4051](https://github.com/easybuilders/easybuild-easyblocks/pull/4051))
    - Update QuantumESPRESSO easyblock - add pretestopts + GPU test cmd ([PR #4053](https://github.com/easybuilders/easybuild-easyblocks/pull/4053))
  * *updates*
    - ...
  * *changes*
    - ...
  * *new*
    - new easyblock for AOCL-LAPACK ([PR #4042](https://github.com/easybuilders/easybuild-easyblocks/pull/4042))
  * *code cleanup*
    - ...
  * *CI*
    - ...

* **easyconfigs** *(merged PRs)*

  * ***~XXX** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * Xfce v4.20 ([PR #24369](https://github.com/easybuilders/easybuild-easyconfigs/pull/24369))
  * *noteworthy software updates*
    * ...
  * *cleanup*
    - ...
  * *changes*
    - ...

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * ...

* **framework** *(open PRs + issues)*
  * *bugs*
    - Building easyconfigs with many extensions is much slower with EasyBuild 5.x than with EasyBuild 4.x ([issue #5052](https://github.com/easybuilders/easybuild-framework/issues/5052))
  * *enhancements*
    - ...
  * *code cleanup*
    - ...
  * *changes*
    - Deprecate `print_error` function and replace it with new `print_error_and_exit` function ([PR #5092](https://github.com/easybuilders/easybuild-framework/pull/5092))
  * *CI/test suite*
    - ...


* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Fix setting Python variables in TensorRT easyblock ([PR #4046](https://github.com/easybuilders/easybuild-easyblocks/pull/4046))
    - fix WIEN2k easyblock for newer toolchains ([PR #4048](https://github.com/easybuilders/easybuild-easyblocks/pull/4048))
    - fix error reporting for number of checksums vs number of sources + patches in custom easyblock for Python ([PR #4055](https://github.com/easybuilders/easybuild-easyblocks/pull/4055))
  * enhancements
    - add `sanity_pip_list` parameter to verify Python package names and versions with `pip list` ([PR #4049](https://github.com/easybuilders/easybuild-easyblocks/pull/4049))
        - user-facing names of Python extensions should be normalised
            - keep `.` (like `keyrings.alt`)
            - replace `_` with `-` (like `semantic_version`)
    - Add option to allow missing or additional detected PyTorch test suites ([PR #4052](https://github.com/easybuilders/easybuild-easyblocks/pull/4052))
  * *updates*
    - Update CP2K easyblock for v2024 and v2025 ([PR #3892](https://github.com/easybuilders/easybuild-easyblocks/pull/3892))
  * *changes*
    - Always setup config for vendored crates in Cargo easyblock ([PR #4018](https://github.com/easybuilders/easybuild-easyblocks/pull/4018))
  * *code cleanup*
    - Enable flake8-comprehension code style check and fix issues ([PR #3989](https://github.com/easybuilders/easybuild-easyblocks/pull/3989))
  * *new easyblocks*
    - add custom easyblock to build & install ROCm components ([PR #3861](https://github.com/easybuilders/easybuild-easyblocks/pull/3861))
    - ...

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - add patches to GCCcore 14.2.0 & 14.3.0 to fix ICE with SVE on aarch64 ([PR #25090](https://github.com/easybuilders/easybuild-easyconfigs/pull/25090))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
  * software updates
    * PyTorch v2.3.0 w/ `foss/2023b` + CUDA 12.4.0 ([PR #23553](https://github.com/easybuilders/easybuild-easyconfigs/pull/23553))
    * CP2K v2025.2 w/ `foss/2025a` ([PR #23696](https://github.com/easybuilders/easybuild-easyconfigs/pull/23696))
  * *changes*
    * add patches to allow offline build of Amber ([PR #23747](https://github.com/easybuilders/easybuild-easyconfigs/pull/23747))
    * require setting `sanity_pip_list` for new PRs ([PR #25112](https://github.com/easybuilders/easybuild-easyconfigs/pull/25112))

### Common toolchains

- `{foss/intel/lfoss}/{2026a,2026b}` (as usual) or only `{foss/intel/lfoss}/2026` (one toolchain per year)?
    - `foss/2026.1` (optional: another common toolchain in `foss/2026.2`)
- multiple generations of easyconfigs within same toolchain
    - back to using `versionsuffix` for things that depend on common dependency like `R`, `PyTorch`
        - maybe also `jax`
        - `TensorFlow` is way less popular today

#### `{foss,intel,lfoss}/2026.1`

- [relevant PRs tagged with `2026.1` label](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Aopen+label%3A2026a)
- `foss/2026.1` will be based on GCC 15.2 (GCC 15.3 is only coming in May'26)
- MPICH 5.0.0 is released
- OpenMPI is working on implementing common ABI in MPI-5 standard (see https://github.com/open-mpi/ompi/pull/13280)

### Q&A / other

* munge bug: https://github.com/dun/munge/security/advisories/GHSA-r9cr-jf4v-75gh
* Jörg: Scikit-HEP [PR #22394](https://github.com/easybuilders/easybuild-easyconfigs/pull/22394)