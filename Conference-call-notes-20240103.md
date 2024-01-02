(back to [[Conference calls]])

Notes on the **237th** EasyBuild conference call, Wednesday 3 Jan 2024 (09:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Kurt Lust (UAntwerpen, Belgium + LUMI User Support Team)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Jure Pečar (EMBL, Heidelberg, Germany)
* Jörg Saßmannshausen (Imperial College London, UK)
* Alexandre Strube (JSC, Germany)



#### Agenda

* overview of recent developments
* quick status update on development for EasyBuild 5.0
* Q&A

### Recent developments

* latest EasyBuild release: 4.9.0 (29 De 2023)
  * next EasyBuild release: hopefully EasyBuild v5.0.0
    * there will only be an EasyBuild v4.9.1 if there's a clear need for it
  * ETA for EasyBuild 5.0 release: hopefully first EasyBuild release of 2024
      * started doing short sprint meetings, each Monday at 10:00 CE(S)T to set next 5 goals to tackle that week
      * monthly sync meetings every 1st Wed of the month at 14:00 CE(S)T: next *today* Wed 3 Jan'24 at 14:00 CET
      * see also https://hackmd.io/tZtz6vMmRfGL6N9Rf__OEA
* recent changes
    * **docs** *(merged PRs)*
        * ...
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * *bug fixes*
          * ...
        * *changes*
          * ...
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new easyblocks
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyconfigs** *(merged PRs)*
      * ***~XXX** easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
* work-in-progress
    * **docs** *(open PRs + issues)*
        * project board to perform yearly review cycle of all documentation pages: https://github.com/orgs/easybuilders/projects/17/views/1
    * **framework** *(open PRs + issues)*
      * *reported bugs / bug fixes*
        * fix support for Environment Modules as modules tool to pass unit tests with v4.2+ ([PR #4369](https://github.com/easybuilders/easybuild-framework/pull/4369))
        * adapt module function check for Environment Modules v4+ ([PR #4371](https://github.com/easybuilders/easybuild-framework/pull/4371))
      * *enhancements*
        * add support for `--list-software --output-format=json` ([PR #4152](https://github.com/easybuilders/easybuild-framework/pull/4152))
            * see also [WIP docs PR #233](https://github.com/easybuilders/easybuild-docs/pull/233) to add json version data to docs
        * also run `test_cases` with `--sanity-check-only` ([PR #4399](https://github.com/easybuilders/easybuild-framework/pull/4399))
        * add terse support to `--missing-modules` ([PR #4407](https://github.com/easybuilders/easybuild-framework/pull/4407))
        *  make `is_rpath_wrapper` faster by only checking file contents if file is not located in subdirectory of RPATH wrapper subdirectory #4406  ([PR #4406](https://github.com/easybuilders/easybuild-framework/pull/4406))
      * *changes*
        * drop load storm safe guard for Environment Modules v4.2.4+ ([PR #4373](https://github.com/easybuilders/easybuild-framework/pull/4373))
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * deprecate failure to resolve a template value ([PR #3285](https://github.com/easybuilders/easybuild-framework/pull/3285))
          * detect Fortran `.mod` files in GCCcore installations ([PR #4389](https://github.com/easybuilders/easybuild-framework/pull/4389))
          * rename unclear `run` methods to install extensions ([PR #4400](https://github.com/easybuilders/easybuild-framework/pull/4400))
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
            * [easyconfigs PR #18789](https://github.com/easybuilders/easybuild-easyconfigs/pull/18789) is a big step towards merging this, but there are other easyconfigs that needs to be tested first, like `XML-LibXML`, `worker`, `GD`, ...
        * add requirement for EULA acceptance to CUDA easyblock ([PR #3045](https://github.com/easybuilders/easybuild-easyblocks/pull/3045))
        * implementation of CMake policy error for Python ([PR #3055](https://github.com/easybuilders/easybuild-easyblocks/pull/3055))
        * fix SuiteSparse path in numpy, Trilinos, PETSc easyblocks ([PR #3056](https://github.com/easybuilders/easybuild-easyblocks/pull/3056))
            * fixes [issue #3051](https://github.com/easybuilders/easybuild-easyblocks/issues/3051)
        * fix `det_pylibdir` provided by `PythonPackage` easyblock for Python 3.12+ ([PR #3057](https://github.com/easybuilders/easybuild-easyblocks/pull/3057))
      * enhancements
        * add custom easyconfig parameter `cmake_options` to SuiteSparse easyblock ([PR #3031](https://github.com/easybuilders/easybuild-easyblocks/pull/3031))
            * revised after review, probably ready to merge?
            * see also [easyconfigs PR #19177](https://github.com/easybuilders/easybuild-easyconfigs/pull/19177)
        * update KOKKOS_CPU_MAPPING for AArch64 in LAMMPS ([WIP PR #3036](https://github.com/easybuilders/easybuild-easyblocks/pull/3036))
        * refactor GAMESS-US easyblock to directly write install.info (v2) ([PR #3047](https://github.com/easybuilders/easybuild-easyblocks/pull/3047))
            * gets rid of Q&A install procedure, generates install.info file instead
            * there's some version mixup in the corresponding easyconfigs [PR #19310](https://github.com/easybuilders/easybuild-easyconfigs/pull/19310)?
            * at ComputeCanada this is done via the `MakeCp` easyblock, see [here](https://github.com/ComputeCanada/easybuild-easyconfigs/blob/computecanada-main/easybuild/easyconfigs/g/GAMESS-US/GAMESS-US-20230930-R2-iofb-2023a.eb)
            * is there a reason why we wouldn't use huge values for `maxcpus` and `maxnodes`?
            * GAMESS-US requires OpenBLAS with 64-bit integers
                * relates to Jasper's old PR for OpenBLAS easyblock, see [easyblocks PR #2753](https://github.com/easybuilders/easybuild-easyblocks/pull/2753)
      * *updates*
        * update Clang-AOMP easyblock for ROCm 5.6 ([PR #2958](https://github.com/easybuilders/easybuild-easyblocks/pull/2958))
        * update custom easyblock for Intel MPI easyblock for v2021.11 ([PR #3039](https://github.com/easybuilders/easybuild-easyblocks/pull/3039))
            * easyconfigs [PR #19314](https://github.com/easybuilders/easybuild-easyconfigs/pull/19314) that requires this is already merged
        * update custom easyblock for Intel MKL for v2024.x ([PR #3042](https://github.com/easybuilders/easybuild-easyblocks/pull/3042))
      * new easyblocks
        * add generic `CargoPythonBundle` easyblock ([PR #2964](https://github.com/easybuilders/easybuild-easyblocks/pull/2964))
        * new easyblock for DualSPHysics ([PR #3050](https://github.com/easybuilders/easybuild-easyblocks/pull/3050))
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * enable `download_dep_fail`, `use_pip`, `sanity_pip_check` by default in `PythonPackage` easyblock ([PR #3022](https://github.com/easybuilders/easybuild-easyblocks/pull/3022))
            * needs some tests to make sure nothing is horribly broken (but should be fine)
            * follow-up is needed in easyconfigs, to:
                * clean up easyconfigs in `5.0.x` branch that now set `use_pip` & co to `True` (see [easyconfigs PR #19265](https://github.com/easybuilders/easybuild-easyconfigs/pull/19265))
                * explicitly set `use_pip` & co to `False` in (non-archived) easyconfig that currently don't specify them at all (which should be a minimal set of easyconfigs)
        * convert generic easyblocks to `run_shell_cmd` ([PR #3046](https://github.com/easybuilders/easybuild-easyblocks/pull/3046))
    * **easyconfigs** *(open PRs + issues)*
      * bug fixes/reports
        * move cmake options to easyblock and support customizing `cmake_options` for SuiteSparse-7.1.0 ([PR #19177](https://github.com/easybuilders/easybuild-easyconfigs/pull/19177))
      * enhancements
	    * ...
      * *new software*
        * ...
      * *noteworthy software updates*
        * PyTorch v2.1.0 w/ `foss/2022b` ([PR #19087](https://github.com/easybuilders/easybuild-easyconfigs/pull/19087))
        * PyTorch v2.1.2 w/ `foss/2022a` [PR #19444](https://github.com/easybuilders/easybuild-easyconfigs/pull/19444))
        * Qt5 v5.15.11 w/ `GCCcore/13.2.0` (for `foss/2023b`) ([PR #19320](https://github.com/easybuilders/easybuild-easyconfigs/pull/19320))
      * changes
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * clean up easyconfigs that explicitly set `use_pip`, `sanity_pip_check` and `download_dep_fail` ([PR #19265](https://github.com/easybuilders/easybuild-easyconfigs/pull/19265))
      * closed PRs
        * ...

### Q&A / others

* ...