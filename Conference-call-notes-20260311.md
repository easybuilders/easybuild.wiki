(back to [[Conference calls]])

Notes on the **290th** EasyBuild conference call, Wednesday 11 Mar 2026 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (20):

** Jorge Delgado Guerrero (University of Luxembourg)
** Miguel Dias Costa (University of Coimbra, Portugal)
** Loris Ercole (CECAM)
** Davide Grassano (CECAM)
** Jasper Grimm (University of York, UK)
** Sven Hansen (RWTH, Germany)
** Leonardo Honfi Camilo (Wageningen University, The Netherlands)
** Kenneth Hoste (HPC-UGent)
** Adam Huffman (University of Oxford, UK)
** Kurt Lust (UAntwerpen & LUMI User Support Team)
** Sam Moors (Vrije Universiteit Brussel, Belgium)
** Alan O'Cais (freelancer, HPC-UGent)
** Mikael Öhman (Chalmers University of Technology, Sweden)
** Andrea Piserchia (E4)
** Jarne Renders (Vrije Universiteit Brussel, Belgium)
** Jan André Reuter (JSC, Germany)
** Jörg Saßmannshausen (Imperial College London, UK)
** Åke Sandgren (Umeå University, Sweden)
** Alain van Hoof (TU Eindhoven, Netherlands) 
** Cintia Willemyns (Vrije Universiteit Brussel, Belgium)

#### Agenda

* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.2.1 (20 Feb 2026)
    * [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v5.2.1)
    * [detailed release notes](https://docs.easybuild.io/release-notes/#release_notes_eb521)
* next (stable) EasyBuild release: EasyBuild v5.2.2 or v5.3.0 (likely latter)
    * ETA: end of March'26
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/114) | [easyblocks](https://github.com/easybuilders/easybuild-easyblocks/milestone/103) | [easyconfigs milestone](https://github.com/easybuilders/easybuild-easyconfigs/milestone/107)
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* 11th EasyBuild User Meeting: 21-23 April 2026 @ Portugal, see https://easybuild.io/eum26
    * registration open!
    * ~50% of in-person seats taken (max. 40)
    * travel + hotels suggestions on website
    * preliminary program available - more talks to be confirmed
* EasyBuild User Survey
    * coming (really really) soon
    * will likely be open for most of March 2026

---

#### Merge sprints

- last merge sprint (Mon 16 Feb 2026)
    - number of open easyconfig PRs was pushed down from 601 to 542
    - even went down to ~530 in the aftermath
    - now back to 570...
- future easyconfigs merge sprints planned:
    - Mon 13 Apr 2026
    - Mon 15 Jun 2026
    - Mon 17 Aug 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months
- at some point a sprint to revise & close outdated open issues across different EasyBuild repos

---

#### Merged PRs


* **blog/docs** *(merged PRs)*
  * ...

* **framework** *(merged PRs)*
  * *bug fixes*
    - filter out NVHPC toolchains that share name from the toolchain hirearchy ([PR #5140](https://github.com/easybuilders/easybuild-framework/pull/5140))
    - Be a bit more forgiving with copy_file ([PR #5142](https://github.com/easybuilders/easybuild-framework/pull/5142))

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - Make sure that netcdf easyblock picks up the EB-provided libxml2 and bzip2 ([PR #4086](https://github.com/easybuilders/easybuild-easyblocks/pull/4086))
    - Also handle references to git tags in Cargo crates and download git repos recursively ([PR #4081](https://github.com/easybuilders/easybuild-easyblocks/pull/4081))
    - take into account that no Python dependency may be provided when setting $Python3_ROOT_DIR in configure step of PythonPackage easyblock ([PR #4079](https://github.com/easybuilders/easybuild-easyblocks/pull/4079))
  * *enhancements*
    - add search paths to CUPTI in installations of nvidia-compilers with CUDA ([PR #4085](https://github.com/easybuilders/easybuild-easyblocks/pull/4085))
  * *changes*
    - ...
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI*
    - ...

* **easyconfigs** *(merged PRs)*
  * ***~80** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - Update git-annex easyconfigs source ([PR #25426](https://github.com/easybuilders/easybuild-easyconfigs/pull/25426))
    - Fix binutils build dep test for BinariesTarball ([PR #25305](https://github.com/easybuilders/easybuild-easyconfigs/pull/25305))
    - fix extension name for SMC++-1.15.4 ([PR #25468](https://github.com/easybuilders/easybuild-easyconfigs/pull/25468))
    - fix pyiron 0.5.2-20251013 extension version ([PR #25473](https://github.com/easybuilders/easybuild-easyconfigs/pull/25473))
    - add patch to Mesa in 2025a and OpenGL in 2025b to fix build for glibc v2.43 ([PR #25505](https://github.com/easybuilders/easybuild-easyconfigs/pull/25505))
    - use -fno-tree-ter compiler option when building libaom and SVT-AV1 on Arm with GCC 14.2.0, to work around bug causing segmentation fault ([PR #25466](https://github.com/easybuilders/easybuild-easyconfigs/pull/25466))
    - make libdisplay-info proper dependency for Xfce 4.20, add Wayland build dependency to VTE 0.82.2 ([PR #25365](https://github.com/easybuilders/easybuild-easyconfigs/pull/25365))
    - add back patch to fix hardcoded paths in setup.py for libxml2-python 2.12.10 + 2.14.3 ([PR #25465](https://github.com/easybuilders/easybuild-easyconfigs/pull/25465))
    - make Python, Meson, Ninja, and CMake build dependencies in easyconfigs for btllib 1.7.0 + 1.7.5 ([PR #25456](https://github.com/easybuilders/easybuild-easyconfigs/pull/25456))
    - fix mpirun patch for CRYSTAL 23.1.0.1 ([PR #25023](https://github.com/easybuilders/easybuild-easyconfigs/pull/25023))
    - Wrong source URL for python-parasail ([PR #25403](https://github.com/easybuilders/easybuild-easyconfigs/pull/25403))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ...
  * *noteworthy software updates*
    * ...
  * *cleanup*
    - ...
  * *changes*
    - DMTCP: Patch for RHEL-8 syscalls added ([PR #25530](https://github.com/easybuilders/easybuild-easyconfigs/pull/25530))

---

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * ...

* **framework** *(open PRs + issues)*
  * *bugs*
    - Always reset environment after build in `build_and_install_software` ([PR #5120](https://github.com/easybuilders/easybuild-framework/pull/5120))
        - intrusive change, may need to wait until EasyBuild 6.0?
  * *enhancements*
    - Proposed changes to make EasyBuild plugin-able through entrypoints ([PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918))
        - better alternative to hooks for customizing EasyBuild
    - New experimental eb2 CLI using `click` ([PR #4961](https://github.com/easybuilders/easybuild-framework/pull/4961))
    - Added command line parameter `--fetch-all` ([PR #5014](https://github.com/easybuilders/easybuild-framework/pull/5014))
    - load list of modules in one go as opposed to running separate module load commands for each of them ([draft PR #5114](https://github.com/easybuilders/easybuild-framework/pull/5114))
        - very simply PR, but unclear if it actually is a significant (performance) improvement
        - more extensive work is required to counter the slowdown observed for EasyBuild 5.x vs 4.x (due to resetting of environment before installation of each extension) ([issue #5052](https://github.com/easybuilders/easybuild-framework/issues/5052))
    - Make `test_cases_step` command executable ([PR #5118](https://github.com/easybuilders/easybuild-framework/pull/5118))
    - allow the use of extension specific github_account ([PR #5121](https://github.com/easybuilders/easybuild-framework/pull/5121))
    - add rich colors to `print_msg` ([draft PR #5125](https://github.com/easybuilders/easybuild-framework/pull/5125))
    - Only make use of graphviz to generate dependency graphs instead of pygraph ([PR #5128](https://github.com/easybuilders/easybuild-framework/pull/5128))
    - add support for installing with `bwrap` ([PR #5130](https://github.com/easybuilders/easybuild-framework/pull/5130))
        - what if `bwrap` doesnt' work?
        - how does this work with `--job`?
        - experimental feature?
        - follow-up with `--deploy` feature
        - metadata file alongside bwrapped installations
            - keep track of what was the installation target
            - maybe to also sign installations
    - Add support for non-path variables in `module_load_environment` ([PR #5138](https://github.com/easybuilders/easybuild-framework/pull/5138))
  * *code cleanup*
    - Replace assertTrue/False with assertRegex in easyblock test ([PR #5137](https://github.com/easybuilders/easybuild-framework/pull/5137))
  * *changes*
    - use isolated contextes for environment variables ([draft PR #5136](https://github.com/easybuilders/easybuild-framework/pull/5136))
  * *CI/test suite*
    - also test with Python 3.15 ([draft PR #5113](https://github.com/easybuilders/easybuild-framework/pull/5113))
        - Python 3.15 is not released yet, but it seems like no changes will be required to EasyBuild framework to be compatible with Python 3.15 \o/
        - interesting because of support fo lazy imports

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Fix `ofi_internal` for impi ([PR #4075](https://github.com/easybuilders/easybuild-easyblocks/pull/4075))
  * enhancements
    - add `sanity_pip_list` parameter to verify Python package names and versions with `pip list` ([PR #4049](https://github.com/easybuilders/easybuild-easyblocks/pull/4049))
        - can be tested with `--sanity-check-only` on `jsc-zen3`
        - others can help with `--sanity-check-only --include-easyblocks-from-pr 4049 --upload-test-report`
        - Mikael: should definitely test `CUDA-Python`
  * *updates*
    - ...
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - add custom easyblock to build & install ROCm components ([PR #3861](https://github.com/easybuilders/easybuild-easyblocks/pull/3861))
    - custom easyblock for ESPResSo ([PR #4066](https://github.com/easybuilders/easybuild-easyblocks/pull/4066))

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * software updates
    * ...
  * *changes*
    * ...

---

### Common toolchains

- `{foss/intel/lfoss}/2026.1`
    - revised versioning scheme for common toolchains, moving away from `<year>{a,b}`
        - aiming to be closer to one common toolchain version per year (instead of two)
    - likely to be included with next EasyBuild release...
    - [relevant PRs tagged with `2026.1` label](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Aopen+label%3A2026.1)

---

### Q&A / other

* 