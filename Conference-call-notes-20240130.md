(back to [[Conference calls]])

Notes on the **238th** EasyBuild conference call, Wednesday 30 Jan 2024 (09:00 UTC)

#### Attendees

List of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)


#### Agenda

* overview of recent developments
* quick status update on development for EasyBuild 5.0
* Q&A

### Recent developments

* latest EasyBuild release: 4.9.0 (30 Dec 2023)
  * see [release notes](https://docs.easybuild.io/release-notes/#release_notes_eb490) + [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v4.9.0)
* next EasyBuild release: hopefully EasyBuild v5.0.0
  * there will only be an EasyBuild v4.9.1 if there's a clear need for it, or if getting EasyBuild 5.0 is taking too long (way beyond 8 weeks after v4.9.0 release)
* ETA for EasyBuild 5.0 release: hopefully first EasyBuild release of 2024
  * started doing short sprint meetings, each Monday at 15:00 CE(S)T to set next 5 goals to tackle that week
  * monthly sync meetings every 1st Wed of the month at 14:00 CE(S)T: next *today* Wed 7 Feb'24 at 14:00 CET
  * see also https://hackmd.io/tZtz6vMmRfGL6N9Rf__OEA
* recent changes
    * **docs** *(merged PRs)*
        * ...
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * improve output produced by `--check-github` ([PR #4437](https://github.com/easybuilders/easybuild-framework/pull/4437))
        * show error when multiple PR options are passed ([PR #4440](https://github.com/easybuilders/easybuild-framework/pull/4440))
      * *changes*
        * ...
      * *code cleanup*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * *bug fixes*
            * don't hardcode `/bin/bash` in eb script, RPATH wrapper script, and `run_shell_cmd` ([PR #4441](https://github.com/easybuilders/easybuild-framework/pull/4441))
        * *changes*
          * deprecate `EnvironmentModulesC` and `EnvironmentModulesTcl` ([PR #4439](https://github.com/easybuilders/easybuild-framework/pull/4439))
        * *enhancements*
          * ...
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * pick Tcl/Tk lib directory correctly in R easyblock, may be either lib or lib64 ([PR #3072](https://github.com/easybuilders/easybuild-easyblocks/pull/3072))
        * use `(=|:=)` in regex because OpenFOAM rule files use `:=` instead of `=` since v2212 ([PR #3073](https://github.com/easybuilders/easybuild-easyblocks/pull/3073))
        * apply CMake policy to select python based on $PATH order, instead of highest Python version ([PR #3088](https://github.com/easybuilders/easybuild-easyblocks/pull/3088))
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new easyblocks
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * enable `download_dep_fail`, `use_pip`, `sanity_pip_check` by default in `PythonPackage` easyblock ([PR #3022](https://github.com/easybuilders/easybuild-easyblocks/pull/3022))
    * **easyconfigs** *(merged PRs)*
      * ***~over XXX** easyconfig PRs were merged since last conf call*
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
        * Run unit tests on an updated version of Modules 4 ([PR #4415](https://github.com/easybuilders/easybuild-framework/pull/4415))
      * *enhancements*
        * ...
      * *changes*
        * drop load storm safe guard for Environment Modules v4.2.4+ ([PR #4373](https://github.com/easybuilders/easybuild-framework/pull/4373))
        * use more performant and concise dict construction ([PR #4410](https://github.com/easybuilders/easybuild-framework/pull/4410))
        * clean up & speed up environment checks ([PR #4409](https://github.com/easybuilders/easybuild-framework/pull/4409))
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * deprecate failure to resolve a template value ([PR #3285](https://github.com/easybuilders/easybuild-framework/pull/3285))
          * change `tar` command used in `get_source_tarball_from_git` to get reproducible tarballs ([PR #4248](https://github.com/easybuilders/easybuild-framework/pull/4248))
          * replace `parallel` easyconfig parameter by `maxparallel` ([PR #4398](https://github.com/easybuilders/easybuild-framework/pull/4398))
          * rename unclear `run` methods to install extensions ([PR #4400](https://github.com/easybuilders/easybuild-framework/pull/4400))
          * bump minimum required Tmod (4.x) to 4.3.0 ([PR #4425](https://github.com/easybuilders/easybuild-framework/pull/4425))
              * requires that [PR #4415](https://github.com/easybuilders/easybuild-framework/pull/4415) is merged first
          * deprecate `run_cmd` and `run_cmd_qa` & co, move them to `easybuild._deprecated` module (WIP) ([PR #4433](https://github.com/easybuilders/easybuild-framework/pull/4433))
              * requires that implementation of `run_shell_cmd` is complete, incl. support for asynchronously running commands and running interactive shell commands (WIP)
          * create `lib`/`lib64` symlink before running `postinstallcmds` ([PR #4435](https://github.com/easybuilders/easybuild-framework/pull/4435))
          * support uninstalling software + module ([issue #590](https://github.com/easybuilders/easybuild-framework/issues/590))
          * clean up SLURM/Batchsystem environment before doing builds ([issue #4434](https://github.com/easybuilders/easybuild-framework/issues/4434))
              * unset all `$SLURM_*` environment variables to avoid trouble with `srun`/MPI
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
            * [easyconfigs PR #18789](https://github.com/easybuilders/easybuild-easyconfigs/pull/18789) is a big step towards merging this, but there are other easyconfigs that needs to be tested first, like `XML-LibXML`, `worker`, `GD`, ...
        * update PyTorch easyblock to avoid configure warnings by disabling some options ([PR #3070](https://github.com/easybuilders/easybuild-easyblocks/pull/3070))
      * enhancements
        * update KOKKOS_CPU_MAPPING for AArch64 in LAMMPS ([PR #3036](https://github.com/easybuilders/easybuild-easyblocks/pull/3036))
        * refactor GAMESS-US easyblock to directly write `install.info` (v2) ([PR #3047](https://github.com/easybuilders/easybuild-easyblocks/pull/3047))
        * Support GROMACS builds with SYCL (AdaptiveCpp implementation) ([PR #3077](https://github.com/easybuilders/easybuild-easyblocks/pull/3077))
      * *updates*
        * update Clang-AOMP easyblock for ROCm 5.6 ([PR #2958](https://github.com/easybuilders/easybuild-easyblocks/pull/2958))
      * new easyblocks
        * ...
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * update `ConfigureMake` easyblock to error out on unknown configure args ([PR #3025](https://github.com/easybuilders/easybuild-easyblocks/pull/3025) + [#3026](https://github.com/easybuilders/easybuild-easyblocks/pull/3026))
    * **easyconfigs** *(open PRs + issues)*
      * bug fixes/reports
        * ...
      * enhancements
	    * ...
      * *new software*
        * ...
      * *noteworthy software updates*
        * Qt5 v5.15.11 w/ `GCCcore/13.2.0` (for `foss/2023b`) ([PR #19320](https://github.com/easybuilders/easybuild-easyconfigs/pull/19320))
      * changes
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
          * clean up easyconfigs that explicitly set `use_pip`, `sanity_pip_check` and `download_dep_fail` ([PR #19265](https://github.com/easybuilders/easybuild-easyconfigs/pull/19265))
      * closed PRs
        * ...

### Q&A / others

* ...