(back to [[Conference calls]])

Notes on the **281st** EasyBuild conference call, Wednesday 22 Oct 2025 (15:00 UTC / 17:00 CEST)

#### Attendees

List of attendees (15):

* Xavier Besseron (LuxProvide, Luxembourg)
* Davide Grassano (CECAM)
* Jasper Grimm (University of York, UK)
* Alexander Grund (ZIH, Dresden, Germany)
* Jorge Delgado Guerrero (University of Luxembourg)
* Jack S. Hale (Univ. of Luxembourg)
* Sven Hansen (RWTH, Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Sébastien Moretti (SIB, Switzerland)
* Alan O'Cais (freelancer)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill, CQ, Digital Research Alliance Canada)
* Jarne Renders (Vrije Universiteit Brussel, Belgium)
* Jan Reuter (JSC, Germany)

#### Agenda

* quick evaluation of easyconfigs merge sprint
* report on 1st meeting of PyTorch working group
* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.1.2 (26 Sept 2025)
* next (stable) EasyBuild release: EasyBuid v5.2.0 *(ETA: end of Oct'25)*
    * incl. support for LLVM-based toolchain, NVHPC toolchain, etc.    

#### News

* PyTorch working group kickstarted
    * first meeting was held on Thu 9 Oct'25, [notes here](https://github.com/easybuilders/easybuild/wiki/PyTorch-working-group)
    * some clear action points defined...
    * **next meeting scheduled for Thu 13 Nov'25 at 15:00 CET**

#### Merge sprints

- Mon 13 Oct 2025
    - ~100 PRs were merged/closed during merge sprint
    - # open easyconfig PRs was pushed down with another ~30 in the wake of the merge sprint
    - diving under 500 open easyconfig PRs is in view
    - see also https://hackmd.io/W0mQ7qb8QCih_Vtr1m_w0Q?view
    - concept of bi-monthly merge sprint seems to be working, planning to keep organising one every other month
- future easyconfigs merge sprints planned:
    - **Mon 15 Dec 2025**
    - Mon 16 Feb 2026
    - Mon 13 Apr 2026
    - Mon 15 Jun 2026
    - Mon 17 Aug 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months

#### Merged PRs

*(changed made in PRs marked with `*` are included latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  * ...

* **framework** *(merged PRs)*
  * *bug fixes*
    - ...
  * *enhancements*
    - ...
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - also with test Python 3.14 ([PR #4992](https://github.com/easybuilders/easybuild-framework/pull/4992))
    - also run tests with Lmod 9.0 ([PR #5026](https://github.com/easybuilders/easybuild-framework/pull/5026))

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - Unify handling of vendored crates in cargo EasyBlock and add support for non-virtual workspaces ([PR #3665](https://github.com/easybuilders/easybuild-easyblocks/pull/3665))
    - ensure all versioned symlinks are created for bzip2 ([PR #3948](https://github.com/easybuilders/easybuild-easyblocks/pull/3948))
    - enhance `PythonPackage` & `PythonBundle` easyblock to consider `$EBPYTHONPREFIXES` for test installs and path configuration files ([PR #3953](https://github.com/easybuilders/easybuild-easyblocks/pull/3953))
    - Move setting of `$PYTHON*` environment variables to `load_module` method in Python easyblock ([PR #3958](https://github.com/easybuilders/easybuild-easyblocks/pull/3958))
    - Fix MPIEXEC and improve handling of FlexiBLAS in GROMACS easyblock ([PR #3959](https://github.com/easybuilders/easybuild-easyblocks/pull/3959))
  * *enhancements*
    - enhance `Bundle` generic easyblock to support use of post-install patches ([PR #3887](https://github.com/easybuilders/easybuild-easyblocks/pull/3887))
    - add support to Python easyblock for conditionally applying extra patch to fix ctypes when EasyBuild is configured to filter `$LD_LIBRARY_PATH` ([PR #3860](https://github.com/easybuilders/easybuild-easyblocks/pull/3860) + [PR #3965](https://github.com/easybuilders/easybuild-easyblocks/pull/3965))
        - see also [easyconfigs PR #23499](https://github.com/easybuilders/easybuild-easyconfigs/pull/23499)
    - add support to `PythonPackage` easyblock to disable use of `--no-build-isolation` option for '`pip install`' ([PR #3954](https://github.com/easybuilders/easybuild-easyblocks/pull/3954))
  * *updates*
    - Update TensorRT easyblock for TensorRT 10+ ([PR #3554](https://github.com/easybuilders/easybuild-easyblocks/pull/3554))
  * *changes*
    - change LLVM EasyBlock to not apply concurrency workaround for pre-release LLVM 20 ([PR #3937](https://github.com/easybuilders/easybuild-easyblocks/pull/3937))
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI*
    - also run easyblocks test suite with Python 3.13 and 3.14 ([PR #3955](https://github.com/easybuilders/easybuild-easyblocks/pull/3955))

* **easyconfigs** *(merged PRs)*

  * ***Over 200** easyconfig PRs were merged since last conf call \o/*
  * *bug fixes/reports*
    - add patch for GCCcore 10.3-13.2 to fix AVX-512 vectorizer bug (upstream PR 114566) ([PR #24073](https://github.com/easybuilders/easybuild-easyconfigs/pull/24073))
        - mostly relevant for systems with an AMD CPU that support AVX-512
    - fix Rust sysroot patch to properly skip libraries when setting the interpreter with patchelf ([PR #24331](https://github.com/easybuilders/easybuild-easyconfigs/pull/24331))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    -  numba-cuda v0.20.0 w/ `foss/2025b` + CUDA 12.9.1 ([PR #24081](https://github.com/easybuilders/easybuild-easyconfigs/pull/24081))
  * *noteworthy software updates*
    * OpenFOAM v13 w/ `foss/2025a` ([PR #23716](https://github.com/easybuilders/easybuild-easyconfigs/pull/23716))
    * TensorFlow 2.18.1 w/ `foss/2024a` + CUDA 12.6.0 ([PR #22921](https://github.com/easybuilders/easybuild-easyconfigs/pull/22921))
  * *cleanup*
    - ...
  * *changes*
    -  Drop ILP64 from LAPACKe in 2025b as FlexiBLAS doesn't support it ([PR #24231](https://github.com/easybuilders/easybuild-easyconfigs/pull/24231))
        -  relevant for Mikaels' PRs for LAPACK++ ([PR #24135](https://github.com/easybuilders/easybuild-easyconfigs/pull/24135) + [PR #24246](https://github.com/easybuilders/easybuild-easyconfigs/pull/24246))

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * add blog post about reproducible tarballs ([blog PR #9](https://github.com/easybuilders/easybuild-blog/pull/9))
  * add FlexiBLAS blog post ([blog WIP PR #13](https://github.com/easybuilders/easybuild-blog/pull/13))
  * Added documentation for entrypoints ([docs WIP PR #331](https://github.com/easybuilders/easybuild-docs/pull/331))

* **framework** *(open PRs + issues)*
  * *bugs*
    - pass dependencies to `toolchain.prepare` when setting up build environment for extensions ([PR #5023](https://github.com/easybuilders/easybuild-framework/pull/5023))
        - fixes a problem with not finding header files provided by dependencies when using `--search-path-cpp-headers=include_paths` because `$C_INCLUDE_PATH` & co set by toolchain only include paths for toolchain components
    - Pass correct` -march` option on RISC-V systems when `optarch` toolchain option is enabled ([PR #5029](https://github.com/easybuilders/easybuild-framework/pull/5029))
  * *enhancements*
    - Make specifying `exts_defaultclass` optional ([PR #4800](https://github.com/easybuilders/easybuild-framework/pull/4800))
    - new LLVM based toolchain ([PR #4914](https://github.com/easybuilders/easybuild-framework/pull/4914))
    - make EasyBuild plugin-able through entrypoints ([PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918))
    - make NVHPC a full toolchain with nvidia-compilers, NVHPCX and NVBLAS ([PR #4927](https://github.com/easybuilders/easybuild-framework/pull/4927))
        - refactor NVHPC easyblock into NvidiaBase, nvidia-compilers and NVHPC ([easyblocks PR #3788](https://github.com/easybuilders/easybuild-easyblocks/pull/3788))
    - `click` CLI wrapper around normal CLI ([PR #4961](https://github.com/easybuilders/easybuild-framework/pull/4961))
    - Add `--keep-going` option to fail at the end not at first failing installation ([PR #5022](https://github.com/easybuilders/easybuild-framework/pull/5022))
    - Add templates for source with just version numbers ([PR #5025](https://github.com/easybuilders/easybuild-framework/pull/5025))
    - Add templates for patch versions ([PR #5028](https://github.com/easybuilders/easybuild-framework/pull/5028))
  * *code cleanup*
    - ...
  * *changes*
    - Deprecate support for running EasyBuild with Python < 3.9 ([PR #4966](https://github.com/easybuilders/easybuild-framework/pull/4966))
  * *tests*
    - Add decorator to ignore PR test failures due to rate limit ([PR #5019](https://github.com/easybuilders/easybuild-framework/pull/5019))

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Potentially wrong `cblas.h` in OpenBLAS installations with 64bit support ([issue #3872](https://github.com/easybuilders/easybuild-easyblocks/issues/3872))
    - Update Clang easyblock for fixed 'finalpath' source attributes ([PR #3961](https://github.com/easybuilders/easybuild-easyblocks/pull/3961))
  * enhancements
    - Add test for PyTorch test-results (XML files) parsing ([PR #3803](https://github.com/easybuilders/easybuild-easyblocks/pull/3803))
    - use `clean_dir` instead of `remove_dir` on installation directory in various easyblocks (PRs [#3926](https://github.com/easybuilders/easybuild-easyblocks/pull/3926), [#3927](https://github.com/easybuilders/easybuild-easyblocks/pull/3927), [#3928](https://github.com/easybuilders/easybuild-easyblocks/pull/3928), [#3929](https://github.com/easybuilders/easybuild-easyblocks/pull/3929), [#3930](https://github.com/easybuilders/easybuild-easyblocks/pull/3930), [#3931](https://github.com/easybuilders/easybuild-easyblocks/pull/3931), [#3932](https://github.com/easybuilders/easybuild-easyblocks/pull/3932), [#3933](https://github.com/easybuilders/easybuild-easyblocks/pull/3933), [#3934](https://github.com/easybuilders/easybuild-easyblocks/pull/3934), [#3935](https://github.com/easybuilders/easybuild-easyblocks/pull/3935))
    - Show summary of relevant LLVM test failures ([PR #3962](https://github.com/easybuilders/easybuild-easyblocks/pull/3962))
  * *updates*
    - Update CP2K easyblock for v2024 and v2025 ([PR #3892](https://github.com/easybuilders/easybuild-easyblocks/pull/3892))
    - Update LAMMPS easyblock: v2025 fix + extra tests ([PR #3894](https://github.com/easybuilders/easybuild-easyblocks/pull/3894))
    - Update jaxlib easyblock for jax 0.6.2 with CUDA-12.6.0 ([PR #3951](https://github.com/easybuilders/easybuild-easyblocks/pull/3951))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - new easyblock for `systemd_wrapper` ([WIP PR #3963](https://github.com/easybuilders/easybuild-easyblocks/pull/3963))
        - use case for this was xorg-server, but also other things like nvtop eed `udev`

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - add patch to Python easyconfigs to fix ctypes when `$LD_LIBRARY_PATH` is not being set ([PR #23499](https://github.com/easybuilders/easybuild-easyconfigs/pull/23499))
    - Fix mlir-pdll-lsp-server of Clang-18 ([PR #24327](https://github.com/easybuilders/easybuild-easyconfigs/pull/24327))
    - Fix python-igraph EasyConfigs to use installed igraph ([PR #24288](https://github.com/easybuilders/easybuild-easyconfigs/pull/24288))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * Fluxbox + Openbox window managers ([PR #24280](https://github.com/easybuilders/easybuild-easyconfigs/pull/24280)) + jgmenu ([PR #24323](https://github.com/easybuilders/easybuild-easyconfigs/pull/24323))
        * (Mikael) some recent progress with xfce + Wayland on accelerated desktop environment
            * Xorg is a dead end, we should focus on next-gen solution like Wayland instead
  * software updates
    * PyTorch v2.3.0 w/ `foss/2023b` + CUDA 12.4.0 ([PR #23553](https://github.com/easybuilders/easybuild-easyconfigs/pull/23553))
    * PyTorch v2.6.0 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23433](https://github.com/easybuilders/easybuild-easyconfigs/pull/23433))
    * PyTorch v2.7.1 w/ `foss/2024a` + CUDA 12.6.0 ([PR #23923](https://github.com/easybuilders/easybuild-easyconfigs/pull/23923))
    * CP2K v2025.2 w/ `foss/2025a` ([PR #23696](https://github.com/easybuilders/easybuild-easyconfigs/pull/23696))
    * NVHPC 25.9 ([PR #23989](https://github.com/easybuilders/easybuild-easyconfigs/pull/23989))
  * *changes*
    * ...


### Common toolchains

#### `2026a`

- ETA early 2026
- will likely use GCC 15.x as base...

### Q&A / other

* introductions by Jarne, Jack, Sven
* feedback from Jarne as new user
    * good to know what best practices are
    * for example how to deal with failures in CI in GitHub
* Jack: interested in getting FEniCS into EESSI
    * cfr. [easyconfigs PR #23838](https://github.com/easybuilders/easybuild-easyconfigs/pull/23838)
* (Mikael) how is FlexiBLAS planning to deal with 64-bit builds of backend libraries?
    * see also recent updates in https://github.com/mpimd-csc/flexiblas/issues/12
* (Davide) support for "breakpoints" to be able to jump in after `configure` step
* (Mikael) problems with tests for ADIOS2
    * see easyconfig PRs [#23215](https://github.com/easybuilders/easybuild-easyconfigs/pull/23215) (Alain), [#24194](https://github.com/easybuilders/easybuild-easyconfigs/pull/24194) (Mikael), [#24316](https://github.com/easybuilders/easybuild-easyconfigs/pull/24316) (Davide)
    * tests seems flaky...
        * we should reach out to upstream, ask if this is a known issue?
        * consider doing multiple iterations for `make test`, essentially trying again in case of failing tests to allow for flaky tests?
            * similar to what we start doing for `jax` recently
* (Jan) reminder for PRs for AMD ROCm:
    * [easyblock PR #3823](https://github.com/easybuilders/easybuild-easyblocks/pull/3823)
    * easyconfig [PR #23304](https://github.com/easybuilders/easybuild-easyconfigs/pull/23304) + [WIP PR #23939](https://github.com/easybuilders/easybuild-easyconfigs/pull/23939) (ROCM 7.0.0)
* (Jan) custom easyblock for Kokkos + corresponding easyconfig are ready to go
    * [easyblocks PR #3893](https://github.com/easybuilders/easybuild-easyblocks/pull/3893) + [easyconfig PR #23723](https://github.com/easybuilders/easybuild-easyconfigs/pull/23723)