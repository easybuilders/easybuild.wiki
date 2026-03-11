(back to [[Conference calls]])

Notes on the **290th** EasyBuild conference call, Wednesday 11 Mar 2026 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (20):

* Åke Sandgren (Umeå University, Sweden)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Georgios Kafanas (UL HPC)
* Bart Oldeman
* Davide Grassano (CECAM)
* Jörg Saßmannshausen (Imperial College London, UK)
* Kenneth Hoste (HPC-UGent)
* Adam
* Sam
* Cintia
* Jan Reuter
* Kurt Lust
* Roberto Scipioni
* Ben Fulton
* Jorge Delgado
* Alexander


** Jorge Delgado Guerrero (University of Luxembourg)
** Miguel Dias Costa (University of Coimbra, Portugal)
** Loris Ercole (CECAM)
** Jasper Grimm (University of York, UK)
** Sven Hansen (RWTH, Germany)
** Leonardo Honfi Camilo (Wageningen University, The Netherlands)
** Adam Huffman (University of Oxford, UK)
** Kurt Lust (UAntwerpen & LUMI User Support Team)
** Sam Moors (Vrije Universiteit Brussel, Belgium)
** Alan O'Cais (freelancer, HPC-UGent)
** Andrea Piserchia (E4)
** Jarne Renders (Vrije Universiteit Brussel, Belgium)
** Jan André Reuter (JSC, Germany)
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
    * 97.5% of in-person seats taken (max. 40, 1 available seat left for whole event!)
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
  * *updates*
    - ...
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
    - DMTCP: Patch for RHEL-8 syscalls added ([PR #25530](https://github.com/easybuilders/easybuild-easyconfigs/pull/25530))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ...
  * *noteworthy software updates*
    * ...
  * *cleanup*
    - ...
  * *changes*
    - ...

---

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * ...

* **framework** *(open PRs + issues)*
  * *bugs*
    - Always reset environment after build in `build_and_install_software` ([PR #5120](https://github.com/easybuilders/easybuild-framework/pull/5120))
        - intrusive change, may need to wait until EasyBuild 6.0?
    - Sort values for cuda_compute_capabilities templates ([PR #5144](https://github.com/easybuilders/easybuild-framework/pull/5144))
    - Ensure transitive dependencies for headers and libraries are always available ([PR #5143](https://github.com/easybuilders/easybuild-framework/pull/5143))
    - fix handling of NVHPC toolchain with HMNS ([PR #5141](https://github.com/easybuilders/easybuild-framework/pull/5141))
    - LLVM: Switch native flag from -march=native to -mcpu=native for aarch64 ([PR #5139](https://github.com/easybuilders/easybuild-framework/pull/5139))
  * *enhancements*
    - Honor sanity_check_commands & sanity_check_paths from extensions ([PR #5012](https://github.com/easybuilders/easybuild-framework/pull/5012))
    - add support for multiple modulenames in extensions ([PR #4716](https://github.com/easybuilders/easybuild-framework/pull/4716))
    - Add ROCm toolchain based on LLVM toolchain efforts ([PR #5099](https://github.com/easybuilders/easybuild-framework/pull/5099))
    - New experimental eb2 CLI using `click` ([PR #4961](https://github.com/easybuilders/easybuild-framework/pull/4961))
    - allow the use of extension specific github_account ([PR #5121](https://github.com/easybuilders/easybuild-framework/pull/5121))
    - add rich colors to `print_msg` ([PR #5125](https://github.com/easybuilders/easybuild-framework/pull/5125))
      - Mikael: fancy coloured success print?
    - add support for installing with `bwrap` ([PR #5130](https://github.com/easybuilders/easybuild-framework/pull/5130))
        - what if `bwrap` doesnt' work?
        - how does this work with `--job`?
        - experimental feature?
        - follow-up with `--deploy` feature
        - metadata file alongside bwrapped installations
            - keep track of what was the installation target
            - maybe to also sign installations
        - Bart: working on support for bwrap --overlay, new feature of bwrap 0.11.0 that allows to easily run with read-only real installation directory
    - Add support for non-path variables in `module_load_environment` ([PR #5138](https://github.com/easybuilders/easybuild-framework/pull/5138))
  * *code cleanup*
    - Replace assertTrue/False with assertRegex in easyblock test ([PR #5137](https://github.com/easybuilders/easybuild-framework/pull/5137))
  * *changes*
    - use isolated contextes for environment variables ([draft PR #5136](https://github.com/easybuilders/easybuild-framework/pull/5136))
  * *CI/test suite*
    - ...

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Fix start_dir for components of Bundle easyblock ([PR #3769](https://github.com/easybuilders/easybuild-easyblocks/pull/3769))
    - Restructure RPATH and elf interpreter setting for Java, and add the LIBRARY_PATH to the additional RPATH and separate java awt libs ([PR #3583](https://github.com/easybuilders/easybuild-easyblocks/pull/3583))
    - add guard to sanity check in custom easyblock for Stata to avoid running ldd on non ELF executable ([PR #4077](https://github.com/easybuilders/easybuild-easyblocks/pull/4077))
    - Fix LLVM easyblock for no-runtime builds (like Clang 20.1.8) ([PR #4083](https://github.com/easybuilders/easybuild-easyblocks/pull/4083))
    - Updated Boost easyblock to avoid libboost_system on version 1.89 or higher ([PR #4088](https://github.com/easybuilders/easybuild-easyblocks/pull/4088))
  * enhancements
    - support installing pmemd only for Amber easyblock ([PR #4093](https://github.com/easybuilders/easybuild-easyblocks/pull/4093))
    - add support for --ignore-test-failure to amber easyblock ([PR #4084](https://github.com/easybuilders/easybuild-easyblocks/pull/4084))
    - Allow specifying the target directory for the Tarball easyblock ([PR #4091](https://github.com/easybuilders/easybuild-easyblocks/pull/4091))
    - Set TORCH_CUDA_ARCH_LIST in PyTorch modules ([PR #4080](https://github.com/easybuilders/easybuild-easyblocks/pull/4080))
    - add `sanity_pip_list` parameter to verify Python package names and versions with `pip list` ([PR #4049](https://github.com/easybuilders/easybuild-easyblocks/pull/4049))
        - can be tested with `--sanity-check-only` on `jsc-zen3`
        - others can help with `--sanity-check-only --include-easyblocks-from-pr 4049 --upload-test-report`
        - Mikael: should definitely test `CUDA-Python`
  * *updates*
    - Update CP2K easyblock for CUDA version ([PR #3983](https://github.com/easybuilders/easybuild-easyblocks/pull/3983))
    - update LLVM easyblock to support LLVM 22 ([PR #4078](https://github.com/easybuilders/easybuild-easyblocks/pull/4078))
  * *changes*
    - DRAFT: do not set LIBRARY_PATH for LLVM and adapt compiler config to insert paths instead ([draft PR #4089](https://github.com/easybuilders/easybuild-easyblocks/pull/4089))
  * *code cleanup*
    - Consistently use get_cuda_cc_template_value instead of raw values. ([PR #4092](https://github.com/easybuilders/easybuild-easyblocks/pull/4092))
  * *new easyblocks*
    - new easyblock for DeepSpeed ([PR #4082](https://github.com/easybuilders/easybuild-easyblocks/pull/4082))
    - custom easyblock for ESPResSo ([PR #4066](https://github.com/easybuilders/easybuild-easyblocks/pull/4066))

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * software updates
    - ...
  * *changes*
    - build SCOTCH with CMake from version 7.0.3 ([PR #25532](https://github.com/easybuilders/easybuild-easyconfigs/pull/25532))
    - build ParMETIS purely with CMake ([draft PR #25545](https://github.com/easybuilders/easybuild-easyconfigs/pull/25545))

---

### Common toolchains

- `{foss/intel/lfoss}/2026.1`
    - revised versioning scheme for common toolchains, moving away from `<year>{a,b}`
        - aiming to be closer to one common toolchain version per year (instead of two)
    - likely to be included with next EasyBuild release...
    - [relevant PRs tagged with `2026.1` label](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Aopen+label%3A2026.1)

---

### Q&A / other

* Boost at GCCcore (Mikael)
* Ake/Mikael: 32bit/64bit integers (BLAS/LAPACK/GKLIB/METIS/ParMETIS). Need to borrow things from various distributions/packagers.
* Davide: #5136
* Jorg VASP 6.6 option for license checkout (see slack)