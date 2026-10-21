(back to [[Conference calls]])

Notes on the **304th** EasyBuild conference call, Wednesday 21 Oct 2026 (14:00 UTC / 17:00 CEST)

#### Attendees

List of attendees (14):

* Jorge Delgado Guerrero (University of Luxembourg)
* Davide Grassano (CECAM)
* Alexander Grund (ZIH, Dresden, Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill University, Calcul Québec, Digital Research Alliance of Canada)
* Jan Reuter (JSC, Germany)
* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (Imperial College London, UK)
* Roberto Scipioni (Red Oak Consulting)
* Cintia Willemyns (Vrije Universiteit Brussel, Belgium)

#### Agenda

* overview of recent developments
* outlook to next release
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.4.1 (14 Oct 2026)
    * [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v5.4.0)
    * [detailed release notes](https://docs.easybuild.io/release-notes/#release_notes_eb540)
* next (stable) EasyBuild release: **end of Nov'26**
    * or sooner, should there be an urgent need for a quick bugfix release
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* awaiting vote result for proposal to let EasyBuild join [HPSF](https://hpsf.io/) as a Core proejct
    * see https://github.com/hpsfoundation/tac/issues/103 for context
    * EasyBuild was presented to HPSF Technical Advisory Council (TAC) on 1 Oct 2026
    * vote result expected by Thu ~~15~~ 29 Oct coming months, (well) before EUM'27 and HPSFcon'27

---

#### Merge sprints

- most recent: Mon 19 Oct 2026
    - went from 781 open easyconfig PRs to 683 during merge sprint (so roughly 100 PRs less)
    - currently at ~660 open PRs, so cleanup push continues...
    - 90+ PRs were merged since Monday + ~58 old/stale PRs were closed
- future easyconfigs merge sprints planned:
    - Mon 21 Dec 2026 (or a week earlier at 14 Dec)
    - Mon 15 Feb 2027
    - Mon 19 Apr 2027
    - Mon 21 Jun 2027
    - Mon 16 Aug 2027
- aiming for semi-fixed schedule every other month: 3rd Monday in even months (with exceptions)
- at some point a sprint to revise & close outdated open issues across different EasyBuild repos

---

#### Merged PRs


*(changed made in PRs marked with `(***)` are included latest EasyBuild stable release, v5.4.1)*

* **blog/docs** *(recently merged PRs)*
  - Document deprecated make_module_req_guess ([PR #397](https://github.com/easybuilders/easybuild-docs/pull/397))

* **framework** *(recently merged PRs)*
  * *bug fixes*
    - `(***)` Fix leaked handles and processes in `run_*` functions ([PR #5314](https://github.com/easybuilders/easybuild-framework/pull/5314))
    - `(***)` fix log message for failed download attempts in download_file ([PR #5319](https://github.com/easybuilders/easybuild-framework/pull/5319))
    - restore initial environment after each installation in `build_and_install_software` function (rather than doing so before each installation in `build_and_install_one`) ([PR #5341](https://github.com/easybuilders/easybuild-framework/pull/5341), [PR #5344](https://github.com/easybuilders/easybuild-framework/pull/5344))
        - fixes failure when uploading test report for easyconfig that uses `RPackage` easyblock for stand-alone installation of an R package, cfr [easyblocks issue #4262](https://github.com/easybuilders/easybuild-easyblocks/issues/4262)
  * *enhancements*
    - `(***)` enhance `dep_is_filtered` method in EasyConfig class: call parse_filter_deps if `filter_deps_specs` is None ([PR #5276](https://github.com/easybuilders/easybuild-framework/pull/5276)))
    - `(***)` improve error reporting in fetch step in case module for source dependency is not available yet ([PR #5287](https://github.com/easybuilders/easybuild-framework/pull/5287))
    - `(***)` allow `pathlib.Path` in `apply_regex_substitutions` & remove ([PR #5288](https://github.com/easybuilders/easybuild-framework/pull/5288))
    - `(***)` Enable module extensions for Environment Modules 5.7.0+ - ([PR #5295](https://github.com/easybuilders/easybuild-framework/pull/5295))
    - `(***)` Automatically handle Git LFS for `git_config` sources ([PR #5297](https://github.com/easybuilders/easybuild-framework/pull/5297), [PR #5317](https://github.com/easybuilders/easybuild-framework/pull/5317), [PR #5320](https://github.com/easybuilders/easybuild-framework/pull/5320))
        - Davide: enabled by default, maybe should be opt-in or at least provide way to opt-out?
    - Mention path for which a deprecated checksum is used ([PR #5316](https://github.com/easybuilders/easybuild-framework/pull/5316))
    - `(***)` (drastically) reduce number of stat calls triggered by RPATH wrapper script ([PR #5321](https://github.com/easybuilders/easybuild-framework/pull/5321))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - `(***)` Use constants for commonly used test easyconfig folders, files and content ([PR #5203](https://github.com/easybuilders/easybuild-framework/pull/5203), [PR #5251](https://github.com/easybuilders/easybuild-framework/pull/5251))
    - `(***)` Simplify multi-segment path concatenation in tests ([PR #5315](https://github.com/easybuilders/easybuild-framework/pull/5315))
    - `(***)` replace deprecated `assertErrorRegex` with `assertRaisesRegex` in tests ([PR #5318](https://github.com/easybuilders/easybuild-framework/pull/5318))
    - `(***)` fix broken GitHub tests for `--from-pr` ([PR #5322](https://github.com/easybuilders/easybuild-framework/pull/5322))
    - Avoid `test_regtest` clobbering repo dir ([PR #5327](https://github.com/easybuilders/easybuild-framework/pull/5327))
  * *other*
    - ...

* **easyblocks** *(recently merged PRs)*
  * *bug fixes*
    - `(***)` fix `--sanity-check-only` for `Bundle` easyblock ([PR #4068](https://github.com/easybuilders/easybuild-easyblocks/pull/4068))
    - `(***)` don't check package names and versions with pip list if `sanity_check_pip_list` is False ([PR #4195](https://github.com/easybuilders/easybuild-easyblocks/pull/4195))
    - `(***)` Ensure dependencies libpaths are not baked into binutils's `ld` - ([PR #4209](https://github.com/easybuilders/easybuild-easyblocks/pull/4209))
    - `(***)` Fix setting of component directories in `Bundle` easyblock when using `buildininstalldir` ([PR #4065](https://github.com/easybuilders/easybuild-easyblocks/pull/4065))
    - `(***)` use `modulename` for dependency lookup in RPackage easyblock ([PR #4228](https://github.com/easybuilders/easybuild-easyblocks/pull/4228))
    - `(***)` use `--with-openmp` configure option for PETSc based on `openmp` toolchain option ([PR #4255](https://github.com/easybuilders/easybuild-easyblocks/pull/4255))
        - rebuild of PETSc is required to make sure the `openmp` toolchain option has an actual impact
        - example available to verify that OpenMP support in PETSc installation works?
        - enhanced sanity check in PETSc easyblock to verify this?
  * *enhancements*
    - `(***)` Show directory that was searched for source directory in Clang easyblock ([PR #3960](https://github.com/easybuilders/easybuild-easyblocks/pull/3960))
    - `(***)` Updates to LAMMPS EasyBlock to work with development repo and builds with OBMD plugin ([PR #4005](https://github.com/easybuilders/easybuild-easyblocks/pull/4005))
    - add extra easyconfig parameter `hardlink_object_storage` to generic `Dataset` easyblock ([PR #4162](https://github.com/easybuilders/easybuild-easyblocks/pull/4162))
    - `(***)` Enhance test deduplication in PyTorch test parsing ([PR #4203](https://github.com/easybuilders/easybuild-easyblocks/pull/4203))
    - `(***)` don't remove test installdir when `--disable-cleanup-tmpdir` is set for `PythonPackage` easyblock ([PR #4208](https://github.com/easybuilders/easybuild-easyblocks/pull/4208))
    - `(***)` enhance custom easyblock for Rmpi to support stand-alone Rmpi installations ([PR #4219](https://github.com/easybuilders/easybuild-easyblocks/pull/4219))
    - `(***)` add sanity check commands to custom easyblock for Nim ([PR #4231](https://github.com/easybuilders/easybuild-easyblocks/pull/4231))
    - `(***)` extend list of values for PATH environment variables in generic Rpm easyblock ([PR #4246](https://github.com/easybuilders/easybuild-easyblocks/pull/4246))
    - `(***)` add support for RISC-V to Go easyblock ([PR #4248](https://github.com/easybuilders/easybuild-easyblocks/pull/4248))
    - disable post-install '`pip check`' if it failed before install for EasyBuild ([PR #4260](https://github.com/easybuilders/easybuild-easyblocks/pull/4260))
  * *updates*
    - `(***)` Update TensorFlow easyblock for TensorFlow 2.19+ ([PR #4205](https://github.com/easybuilders/easybuild-easyblocks/pull/4205))
    - `(***)` Add support for newer opam releases in the OCaml easyblock ([PR #4239](https://github.com/easybuilders/easybuild-easyblocks/pull/4239))
    - `(***)` update jaxlib easyblock - adapt compiler handling for JAX 0.10+ ([PR #4242](https://github.com/easybuilders/easybuild-easyblocks/pull/4242))
  * *changes*
    - ...
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently merged PRs)*

  * ***> 120** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - `(***)` add explicit OpenSSL dependency to recent R-bundle-CRAN easyconfigs (2025.10, 2025.11, and 2026.07) ([PR #26676](https://github.com/easybuilders/easybuild-easyconfigs/pull/26676))
    - fix tf_keras not being actually used in tensorflow-probability 0.25.0 - ([PR #27056](https://github.com/easybuilders/easybuild-easyconfigs/pull/27056))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - ...
  * *cleanup*
    - ...
  * *changes*
    - `(***)` enable versioned symbols for cURL 8.x ([PR #27085](https://github.com/easybuilders/easybuild-easyconfigs/pull/27085))
    - remove unavailable interactiveDisplayBase from R-bundle-Bioconductor 3.23 ([PR #27213](https://github.com/easybuilders/easybuild-easyconfigs/pull/27213))
  * *CI/test suite*
    - `(***)` Replace `assertErrorRegex` by `assertRaisesRegex` ([PR #4245](https://github.com/easybuilders/easybuild-easyblocks/pull/4245))

---

#### Open (active) PRs

* **blog/docs** *(recently active open PRs + issues)*
  * ...
  

* **framework** *(recently active open PRs + issues)*
  * *bugs*
    - ...
  * *enhancements*
    - Make `join_path_var` accept paths as separate arguments ([PR #5324](https://github.com/easybuilders/easybuild-framework/pull/5324))
    - Accept `Path` instances for main/parse_options args ([PR #5325](https://github.com/easybuilders/easybuild-framework/pull/5325))
    - Add `sanity_check_cuda` easyconfig parameter to skip CUDA sanity checks ([PR #5326](https://github.com/easybuilders/easybuild-framework/pull/5326))
    - Improve Git LFS handling when creating source archives from Git ([PR #5335](https://github.com/easybuilders/easybuild-framework/pull/5335))
    - add support for configuring test mode to use in easyblocks (minimal, standard, exhaustive) ([draft PR #5337](https://github.com/easybuilders/easybuild-framework/pull/5337))
    - Cache GitHub token ([PR #5338](https://github.com/easybuilders/easybuild-framework/pull/5338))
    - add `cuda_cc_gencode` template ([PR #5339]())
    - Add `%(extension_name)s` templates and use them in `PYPI_*` constants ([PR #5340](https://github.com/easybuilders/easybuild-framework/pull/5340))
  * *code cleanup*
    - ...
  * *changes*
    - EasyBuild should reset the environment before the sanity-check step ([issue #5342](https://github.com/easybuilders/easybuild-framework/issues/5342))
  * *CI/test suite*
    - Reuse `setup_fake_binary` in tests ([PR #5343](https://github.com/easybuilders/easybuild-framework/pull/5343))

* **easyblocks** *(recently active open PRs + issues)*

  * bug fixes/reports
    - ...
  * enhancements
    - improve CUDA dependency check in GROMACS easyblock ([PR #4234](https://github.com/easybuilders/easybuild-easyblocks/pull/4234))
    - enhance LAMMPS easyblock to check if test files still exist for newer versions of LAMMPS ([PR #4258](https://github.com/easybuilders/easybuild-easyblocks/pull/4258))
        - motivated by https://github.com/lammps/lammps/issues/5248
  * *updates*
    - ...
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - add custom easyblock for PsN ([PR #4137](https://github.com/easybuilders/easybuild-easyblocks/pull/4137))
    - add custom easyblock for PMIx ([PR #4214](https://github.com/easybuilders/easybuild-easyblocks/pull/4214))
    - custom EasyBlock for Slicer ([PR #4218](https://github.com/easybuilders/easybuild-easyblocks/pull/4218))
    - add custom easyblock for eOn ([PR #4240](https://github.com/easybuilders/easybuild-easyblocks/pull/4240))
    - add custom easyblock for SeisSol ([PR #4241](https://github.com/easybuilders/easybuild-easyblocks/pull/4241))
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently active open PRs + issues)*
  * **~660 open easyconfig PRs currently**
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * software updates
    - ...
  * *changes*
    - ...
  * *CI/test suite*
    - ...

---

### Q&A / other

* root certificate issue: https://emudhra.we-have-a-problem.com/
    * impact several easyconfigs, especially those that include `certifi` as extension (incl. Python-bundle-PyPI)
* (Åke) question on Arrhenius
    * want to use CUDA-enabled MPICH on GPU nodes
    * we may need to re-allowed `gcccuda`-based toolchain, or make MPICH+CUDA toolchain work
    * Mikael: can we use a `CUDA` versionsuffix in the MPICH?
    * keeping CUDA outside the toolchain is probably better (see why we stopped using `gcccuda`, `fosscuda`, etc.)
    * maybe worth setting up a dedicated call on this, with Alan involved as well?
    * MPICH superiority may be exagerated a bit?
        * MPICH doesn't really have an edge over OpenMPI w.r.t. intra-node MPI, at least when things are properly configured
* (Sam) bwrap [framework PR #5214](https://github.com/easybuilders/easybuild-framework/pull/5214) was updated, ready for another look
    * Alexander checked again, looked OK
    * Bart: `--bwrap` works in HMNS scheme where software install dirs mirror HMNS
        * but can check if it still works on top of this PR
* (Jörg) Any experiences with https://github.com/HPE/torch-hammer?
    * looks interesting, includes ReFrame stuff as well
* (Mikael) adding bioinformatics tools to EasyBuild, with goal to get them into EESSI as well
    * see https://eessi.io/docs/adding_software/overview + https://eessi.io/docs/training-events/2026/webinar-series-2026Q2/#building-software-on-top-of-eessi-contributing-to-eessi
    * no support yet for opening PRs to EESSI from CLI, but hope is to implement this at some point in the EESSI CLI tool, see also https://github.com/EESSI/eessi-cli
* (Åke) starting point for using EESSI bot locally?
    * see README in https://github.com/EESSI/eessi-bot-software-layer/
    * see also https://eessi.io/docs/bot/
    * to get help, ask in `#software-layer-bot` channel in EESSI Slack
* (Mikael) how is EESSI software overview generated?
    * https://eessi.io/docs/available_software/
    * see https://github.com/EESSI/docs/tree/main/scripts/available_software
* (Mikael) some sections in EB 5.0 docs still say "more info soon"
    * see https://docs.easybuild.io/easybuild-v5/changes/#module-extensions