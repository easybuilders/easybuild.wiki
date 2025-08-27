(back to [[Conference calls]])

Notes on the **277th** EasyBuild conference call, Wednesday 27 Aug 2025 (15:00 UTC / 17:00 CEST)

#### Attendees

List of attendees (16):

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Em Dragowsky (Case Western Reserve University, Ohio, US)
* Davide Grassano (CECAM, Switzerland)
* Jasper Grimm (University of York, UK) 
* Leonardo Honfi Camilo (Wageningen University, The Netherlands)
* Kenneth Hoste (HPC-UGent, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill, CQ, Digital Research Alliance Canada
* Jure Pečar (EMBL, Germany)
* Jan Reuter (JSC, Germany)
* Farah Salhany (Concordia University, Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Helena Vela (Do It Now)
* Carlos (Concordia University, Canada)

#### Agenda

* overview of recent developments
* update of common toolchains
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.1.1 (6 July 2025)
* next (stable) EasyBuild release: EasyBuid v5.1.2 *(ETA: end of Aug'25)*

#### News

- ...

#### Merge sprints

- high-level overview of impact from last merge sprint (20250818)
    - ambitious goal was to dive below 500 open easyconfig PRs (which didn't happen)
        - we did merge/close over 100 PRs in a single day!
    - for future merge sprints, we should set alternate/more realistic goals
- deprecating the `2022a` toolchain generation (because `2025b` toolchains were defined) did create a significant amount of low-hanging fruit again...
- future easyconfigs merge sprints planned:
    - Mon 13 Oct 2025
    - Mon 15 Dec 2025
    - Mon 16 Feb 2026
    - aiming for semi-fixed schedule every other month: 3rd Monday in even months

#### Merged PRs

*(changed made in PRs marked with `*` are included latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  * add blog post on interactive shell and debugging build failures ([blog PR #11](https://github.com/easybuilders/easybuild-blog/pull/11))
      * see https://blog.easybuild.io/2025/08/13/interactive-shell
  * Update Environment Modules installation doc for v5.6 ([docs PR #335](https://github.com/easybuilders/easybuild-docs/pull/335))
  * add documentation on interactive debugging of failing shell commands via env.sh and cmd.sh scripts ([docs PR #336](https://github.com/easybuilders/easybuild-docs/pull/336))
      * see https://docs.easybuild.io/interactive-debugging-failing-shell-commands
  * remove roles EasyBuild 5.x update placeholder pages (never really used) ([docs PR #337](https://github.com/easybuilders/easybuild-docs/pull/337))
  * add info on changes made in EasyBuild 5.0 ([docs PR #338](https://github.com/easybuilders/easybuild-docs/pull/338))
  * include foss/2025b and intel/2025b in overview of common toolchains + update toolchain support policy ([docs PR #340](https://github.com/easybuilders/easybuild-docs/pull/340))
  * mention FlexiBLAS as toolchain component for foss toolchain rather than OpenBLAS ([docs PR #341](https://github.com/easybuilders/easybuild-docs/pull/341))

* **framework** *(merged PRs)*
  * *bug fixes*
    - Fix f-string in rpath check and skip check for linked libs on symlinks ([PR #4975](https://github.com/easybuilders/easybuild-framework/pull/4975))
  * *enhancements*
    - Show readable error message when applying patch without (extracted) source ([PR #4738](https://github.com/easybuilders/easybuild-framework/pull/4738))
    - Check module extensions support within Tcl modulefiles ([PR #4978](https://github.com/easybuilders/easybuild-framework/pull/4978))
    - Handle `post_install_patches` and `post_install_msgs` for extensions ([PR #4980](https://github.com/easybuilders/easybuild-framework/pull/4980))
    - make RPATH wrapper script not add RPATH (linking) flags when -c flag specified ([PR #4981](https://github.com/easybuilders/easybuild-framework/pull/4981))
  * *changes*
    - Disable module extensions for EnvModules for the moment ([PR #4985](https://github.com/easybuilders/easybuild-framework/pull/4985))
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - remove use of deprecated `verbose` option in `build_step` methods ([PR #3856](https://github.com/easybuilders/easybuild-easyblocks/pull/3856))
    - remove duplicated output of test command from `PythonPackage` easyblock ([PR #3859](https://github.com/easybuilders/easybuild-easyblocks/pull/3859))
    - Only consider explicit dependencies in LLVM easyblock ([PR #3881](https://github.com/easybuilders/easybuild-easyblocks/pull/3881))
    - Disable LLVM OpenMP tests using Thread sanitizer if requested ([PR #3883](https://github.com/easybuilders/easybuild-easyblocks/pull/3883))
    - fix ELPA easyblock to not pass sm80 configure flag for newer NVIDIA GPUs ([PR #3886](https://github.com/easybuilders/easybuild-easyblocks/pull/3886))
    - Fix sanity check step of LLVM by loading binutils as extra module ([PR #3899](https://github.com/easybuilders/easybuild-easyblocks/pull/3899))
  * *enhancements*
    - enhance custom easyblock for NCCL so it defines `$NCCL_HOME` in generated module file ([PR #3782](https://github.com/easybuilders/easybuild-easyblocks/pull/3782))
    - enhance LAMMPS easyblock ([PR #3784](https://github.com/easybuilders/easybuild-easyblocks/pull/3784))
    - update torchvision easyblock for libwebp support ([PR #3882](https://github.com/easybuilders/easybuild-easyblocks/pull/3882))
    - Avoid writes to `$HOME` from Triton during PyTorch tests by setting `$TRITON_HOME` ([PR #3876](https://github.com/easybuilders/easybuild-easyblocks/pull/3876))
    - Allow oversubscription for FFTW tests, also for OpenMPI-5.X onwards ([PR #3884](https://github.com/easybuilders/easybuild-easyblocks/pull/3884))
    - enhance custom easyblock for SuperLU to allow oversubscription when running tests ([PR #3885](https://github.com/easybuilders/easybuild-easyblocks/pull/3885))
  * *updates*
    - update ORCA easyblock for version 6.1.0 ([PR #3796](https://github.com/easybuilders/easybuild-easyblocks/pull/3796))
  * *changes*
    - ...
  * *new*
    - bring back easyblock for ipp and update it for EasyBuild 5.0+ ([PR #3890](https://github.com/easybuilders/easybuild-easyblocks/pull/3890))
  * *CI*
    - ...

* **easyconfigs** *(merged PRs)*

  * ***~100** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - add patch to enable installing GLib typelibs for GObject-Introspection 1.80.1 ([PR #22309](https://github.com/easybuilders/easybuild-easyconfigs/pull/22309))
    - add patch to fix VTK HDF5 mangling in Paraview 5.12.0 ([PR #22501](https://github.com/easybuilders/easybuild-easyconfigs/pull/22501))
  * *enhancements*
    - also build static libraries of Abseil ([PR #22805](https://github.com/easybuilders/easybuild-easyconfigs/pull/22805))
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - `foss/2025b` + `intel/2025b` ([PR #23708](https://github.com/easybuilders/easybuild-easyconfigs/pull/23708))
  * *cleanup*
    - ...
  * *changes*
    - use minimal Graphviz as dependency for MUST v1.10.0 + also install prebuilds ([PR #23308](https://github.com/easybuilders/easybuild-easyconfigs/pull/23308))

#### Open (active) PRs

* **blog** *(open PRs + issues)*
  * add blog post about reproducible tarballs ([blog PR #9](https://github.com/easybuilders/easybuild-blog/pull/9))
  * add FlexiBLAS blog post ([blog WIP PR #13](https://github.com/easybuilders/easybuild-blog/pull/13))
  * Added documentation for entrypoints ([docs WIP PR #331](https://github.com/easybuilders/easybuild-docs/pull/331))
  * Environment Modules description improvements ([docs PR #342](https://github.com/easybuilders/easybuild-docs/pull/342))
* **docs** *(open PRs + issues)*
  * there still are some gaps in documentation that covers changed in EasyBuild 5.0.0...

* **framework** *(open PRs + issues)*
  * *bugs*
    - add test for passing command as list of strings to `run_shell_cmd` ([WIP PR #4977](https://github.com/easybuilders/easybuild-framework/pull/4977))
    - Module extension and actual module sharing same name but correspond to different software ([issue #4983](https://github.com/easybuilders/easybuild-framework/issues/4983))
  * *enhancements*
    - try to empty install dir if removing it fails ([PR #4932](https://github.com/easybuilders/easybuild-framework/pull/4932))
        - useful when install dir a directory that is bind mounted in a container (since then it can't be removed)
    - on hold until after EasyBuild v5.1.2 release:
        - implementing a new LLVM based toolchain ([PR #4914](https://github.com/easybuilders/easybuild-framework/pull/4914))
            - related PRs:
                - Changes to easyblocks needed to work with the new LLVM toolchain ([easyblocks PR #3759](https://github.com/easybuilders/easybuild-easyblocks/pull/3759))
                - Add LLVM toolchain support for Boost ([easyblocks PR #3855](https://github.com/easybuilders/easybuild-easyblocks/pull/3855))
        - proposed changes to make EasyBuild plugin-able through entrypoints ([PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918))
        - make NVHPC a full toolchain with nvidia-compilers, NVHPCX and NVBLAS ([PR #4927](https://github.com/easybuilders/easybuild-framework/pull/4927))
        - `click` CLI wrapper around normal CLI ([PR #4961](https://github.com/easybuilders/easybuild-framework/pull/4961))
  * *code cleanup*
    - ...
  * *changes*
    - Don't log variables (un)set when cleaning up fake module ([PR #4942](https://github.com/easybuilders/easybuild-framework/pull/4942))
    - use `python3` instead of hard-coding the path to python executable path in RPATH wrapper scripts ([PR #4984](https://github.com/easybuilders/easybuild-framework/pull/4984))
    - change `ModulesTool.load` to not prepend path to `$MODULEPATH` if that path is already listed in `$MODULEPATH` ([PR #4987](https://github.com/easybuilders/easybuild-framework/pull/4987))
    - on hold until after EasyBuild v5.1.2 release:
        - Deprecate support for running EasyBuild with Python < 3.9 ([PR #4966](https://github.com/easybuilders/easybuild-framework/pull/4966))

* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - Explicitly set LAPACK/BLAS to FlexiBLAS if present in OpenCV ([PR #3874](https://github.com/easybuilders/easybuild-easyblocks/pull/3874))
    - Potentially wrong `cblas.h` in OpenBLAS installations with 64bit support ([issue #3872](https://github.com/easybuilders/easybuild-easyblocks/issues/3872))
        - causes trouble with OpenCV (without fix in PR #3874)
    - HPCC easyblock is broken after changing to `super()` call, since it intentionally used to skip the HPL checks ([issue #3889](https://github.com/easybuilders/easybuild-easyblocks/issues/3889))
  * enhancements
    - Add test for PyTorch test-results (XML files) parsing ([PR #3803](https://github.com/easybuilders/easybuild-easyblocks/pull/3803))
    - add support to Python easyblock for conditionally adding patches when EasyBuild is configured to filter `$LD_LIBRARY_PATH` ([PR #3860](https://github.com/easybuilders/easybuild-easyblocks/pull/3860))
    - Allow postinstall patches for bundles ([PR #3887](https://github.com/easybuilders/easybuild-easyblocks/pull/3887))
    - allow bypass of update_amber in custom easyblock for Amber/AmberTools ([PR #3901](https://github.com/easybuilders/easybuild-easyblocks/pull/3901))
        - see also [issue #3900](https://github.com/easybuilders/easybuild-easyblocks/issues/3900)
    - add custom easyconfig parameter for LLVM to ignore timed out tests ([PR #3903](https://github.com/easybuilders/easybuild-easyblocks/pull/3903))
  * *updates*
    - Update Mathematica easyblock to support versions > 14.1 ([PR #3707](https://github.com/easybuilders/easybuild-easyblocks/pull/3707))
    - Update jaxlib easyblock for jax/jaxlib v0.6.2 ([PR #3852](https://github.com/easybuilders/easybuild-easyblocks/pull/3852))
    - Update CP2K easyblock for v2024 and v2025 ([PR #3892](https://github.com/easybuilders/easybuild-easyblocks/pull/3892))
    - Update LAMMPS easyblock: v2025 fix + extra tests ([PR #3894](https://github.com/easybuilders/easybuild-easyblocks/pull/3894))
    - update Mesa easyblock to remove `osmesa` part of the sanity check, since that's removed from Mesa 25.1 onwards ([PR #3896](https://github.com/easybuilders/easybuild-easyblocks/pull/3896/files))
    - Changes to LLVM easyblock required for LLVM 21 ([PR #3902](https://github.com/easybuilders/easybuild-easyblocks/pull/3902))
  * *changes*
    -  clean installation directory instead of hard removing it in various easyblocks ([PR #3816](https://github.com/easybuilders/easybuild-easyblocks/pull/3816))
  * *code cleanup*
    - ...
  * *new easyblocks*
    - add custom easyblock to build & install ROCm components ([WIP PR #3861](https://github.com/easybuilders/easybuild-easyblocks/pull/3861))
    - New EasyBlock for ROCm-LLVM ([PR #3823](https://github.com/easybuilders/easybuild-easyblocks/pull/3823))
    - new easyblock for Kokkos ([PR #3893](https://github.com/easybuilders/easybuild-easyblocks/pull/3893))

* **easyconfigs** *(open PRs + issues)*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    * ROCm-LLVM v6.4.1 ([PR #23304](https://github.com/easybuilders/easybuild-easyconfigs/pull/23304))
        * tested extensively by Jan, ready for review/merge
    * Add easyconfigs for ROCm 6.4.1 using ROCm-LLVM toolchain ([PR #23542](https://github.com/easybuilders/easybuild-easyconfigs/pull/23542))
  * software updates
    * PyTorch v2.3.0 w/ `foss/2023b` + CUDA 12.4.0 ([PR #23553](https://github.com/easybuilders/easybuild-easyconfigs/pull/23553))
        * should be ready to merge
    * PyTorch v2.6.0 w/ CUDA 12.6.0 ([PR #23433](https://github.com/easybuilders/easybuild-easyconfigs/pull/23433))
        * some trouble with Triton version for this
    * CP2K v2025.2 w/ `foss/2025a` ([PR #23593](https://github.com/easybuilders/easybuild-easyconfigs/pull/23593))
    * WRF 4.7.1, WPS 4.6.0 w/ `foss/2025a` ([PR #23638](https://github.com/easybuilders/easybuild-easyconfigs/pull/23638))
    * GROMACS v2025.2 ([PR #23566](https://github.com/easybuilders/easybuild-easyconfigs/pull/23566))
  * *changes*
    * ...


### Common toolchains

#### `2025b`

- `foss/2025b` + `intel/2025b` defined, easyconfigs will be included in upcoming EasyBuild v5.1.2 release
    - based on GCC 14.3.0
    - see [easyconfigs PR #23708](https://github.com/easybuilders/easybuild-easyconfigs/pull/23708)
- [lots of relevant easyconfig PRs merged already](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+sort%3Aupdated-desc+label%3A2025b)
- CMake 4.x is trouble for some things, so have to opt-in to CMake 3.x (x265, magma)
- would be interesting to use JSC approach w.r.t. OpenGL
    - cfr. Jens-Henrik's talk at EUM'25 ([slides](https://users.ugent.be/~kehoste/eum25/017_eum25_OpenGL.pdf) + [recording](https://www.youtube.com/watch?v=f5TwERJzPEM&list=PLhnGtSmEGEQi5xRViGJwLqZg3HMQJG0QM&index=19))
- seems like we'll be able to use standard LLVM as dependency for llvmlite (required for numba)

#### `2026a`

- ETA early 2026
- will likely use GCC 15.x as base...

### Q&A / others

* Mikael is looking for feedback on his LSP server for EasyBuild
* discussion on avoiding conflicts in extension names
    * related to [issue #4983](https://github.com/easybuilders/easybuild-framework/issues/4983)
    * we could be more strict going forward, good example is `typing-extensions`
* Amber(Tools) patches mirroring?
```
Mirrors
If you would like to download Amber patches from another website or even a folder on a local filesystem, you can use the --amber-updates and --ambertools-updates command-line flags to specify a particular web address (must start with http://) or a local folder (use an absolute path). You can use the --reset-remotes command-line flag to erase these settings and return to the default Amber locations on
https://ambermd.org.
If you set up online mirrors and never plan on connecting directly to http://ambermd.org, you can change the web address that update_amber attempts to connect to when it verifies an internet connection using the --internet-check command-line option
```
* support for installing BLIS with also 64-bit integers?
    * requires a bunch of renaming, "fat" installations not supported with ensuring there's no name clashes
    * renaming of libraries can be done via build option
* PyTorch working group
    * make it less painful to keep up with PyTorch versions
    * JSC is installing pre-built wheels
        * see for example [here](https://github.com/easybuilders/JSC/blob/2025/Golden_Repo/p/PyTorch/PyTorch-2.5.1-gcccoreflexiblas-13.3.0-3.4.4.eb)
    * relax our requirements for the PyTorch test suite?
* Serguei's ORCA [easyconfig PR #22136](https://github.com/easybuilders/easybuild-easyconfigs/pull/22136)
    * should be synced with `develop` to re-trigger CI
    * seems ready for review/testing
    * missing `xtb` dependency?