(back to [[Conference calls]])

Notes on the **192nd** EasyBuild conference call, Wednesday 2 Mar 2022 (09:00 UTC)

#### Attendees

Alphabetical list of attendees (10):

* Alex Domingo (VUB, Belgium)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (Univ. of Antwerpen, Belgium + LUMI User Support Team)
* Jörg Saßmannshausen (Imperial College London, UK)
* Jurij Pečar (EMBL, Germany)
* Åke Sandgren (Umeå University, Sweden)
* Sebastien Moretti (SIB, Switzerland)
* Lars Viklund (Umeå University, Sweden)
* Robert Mijakovic (LuxProvide, Luxembourg)


#### Agenda

* overview of recent developments
* broader testing (different OSs) through containers
* updates on OpenMPI + CUDA, OpenMPI 5.x (?)
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.5.3 (11 Feb 2022)
  * ETA next release: end of March'22?
* recent changes
    * **framework**
      * *bug fixes*
        * only check for patches when using `--new-pr` if easyconfigs repository is target ([PR #3966](https://github.com/easybuilders/easybuild-framework/pull/3966))
           * fix for problem that was introduced in [PR #3759](https://github.com/easybuilders/easybuild-framework/pull/3759)
      * *enhancements*
        * add a '`clone_into`' field to git_config source specification ([PR #3949](https://github.com/easybuilders/easybuild-framework/pull/3949))
          * docs update @ [PR #789](https://github.com/easybuilders/easybuild/pull/789)
        * add nvompi toolchain definition (NVHPC + OpenMPI) ([PR #3969](https://github.com/easybuilders/easybuild-framework/pull/3969))
        * add nvpsmpi toolchain definition (NVHPC + ParaStationMPI) ([PR #3970](https://github.com/easybuilders/easybuild-framework/pull/3970))
        * add `gmpit` toolchain definition (GCC + MPItrampoline) ([PR #3971](https://github.com/easybuilders/easybuild-framework/pull/3971))
      * *changes*
        * enable code linting check for all supported Python versions ([PR #3725](https://github.com/easybuilders/easybuild-framework/pull/3725))
    * **easyblocks**
      * *bug fixes*
        * make sure TensorFlow doesn't see the `nvptx-none` dir when searching for gcc include dir ([PR #2682](https://github.com/easybuilders/easybuild-easyblocks/pull/2682))
      * *enhancements*
        * enhance MRtrix easyblock: build in parallel + enable OpenMP support for MRtrix >= 3.0 ([PR #2685](https://github.com/easybuilders/easybuild-easyblocks/pull/2685))
        * enhance Tarball easyblock to support using it for installing extensions ([PR #2688](https://github.com/easybuilders/easybuild-easyblocks/pull/2688))
        * enhance Gurobi easyblock to also update $MATLABPATH ([PR #2691](https://github.com/easybuilders/easybuild-easyblocks/pull/2691))
      * *updates*
        * update Clang-AOMP easyblock to add support for ROCm v5.0 ([PR #2681](https://github.com/easybuilders/easybuild-easyblocks/pull/2681))
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * over 50 easyconfig PRs merged since last conf call
      * *bug fixes*
        * avoid excessively long shebang in Autoconf/Automake Perl scripts + promote Perl to runtime dependency + fix Perl shebang for intltool ([PR #15055](https://github.com/easybuilders/easybuild-easyconfigs/pull/15055))
        * add patch to fix linking error for imread extension in scikit-image easyconfigs using intel toolchain ([PR #15054](https://github.com/easybuilders/easybuild-easyconfigs/pull/15054))
        * consistently enable usempi toolchain option in OSU-Micro-Benchmarks easyconfigs ([PR #15039](https://github.com/easybuilders/easybuild-easyconfigs/pull/15039))
        * add patches for mauveAligner to fix build on RHEL8 ([PR #15049](https://github.com/easybuilders/easybuild-easyconfigs/pull/15049))
        * fix python shebang in cutadapt script for cutadapt 1.18 w/ GCCcore/8.3.0 ([PR #15059](https://github.com/easybuilders/easybuild-easyconfigs/pull/15059))
      * *enhancements*
        * add check to verify that patch files touched in PRs have a description in place ([PR #15061](https://github.com/easybuilders/easybuild-easyconfigs/pull/15061))
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * Devito ([PR #14984](https://github.com/easybuilders/easybuild-easyconfigs/pull/14984))
        * GraphMap ([PR #15044](https://github.com/easybuilders/easybuild-easyconfigs/pull/15044))
        * Hydra ([PR #14980](https://github.com/easybuilders/easybuild-easyconfigs/pull/14980))
        * Optuna ([PR #15021](https://github.com/easybuilders/easybuild-easyconfigs/pull/15021))
        * porefoam ([PR #15067](https://github.com/easybuilders/easybuild-easyconfigs/pull/15067))
        * STRique ([PR #14980](https://github.com/easybuilders/easybuild-easyconfigs/pull/14980))
      * *noteworthy software updates*
       * AlphaFold v2.1.2
          * `foss/2020b` + `fosscuda/2020b` ([PR #14905](https://github.com/easybuilders/easybuild-easyconfigs/pull/14905))
          * `foss/2021a` ([PR #14985](https://github.com/easybuilders/easybuild-easyconfigs/pull/14985))
          * `foss/2021a` + CUDA 11.3.1 ([PR #14986](https://github.com/easybuilders/easybuild-easyconfigs/pull/14986))
       * shovill v1.1.0 ([PR #15043](https://github.com/easybuilders/easybuild-easyconfigs/pull/15043))
      * changes
        * disable building of documentation for DBus 1.13.18 ([PR #15010](https://github.com/easybuilders/easybuild-easyconfigs/pull/15010))
    * **framework**
      * *reported bugs / bug fixes*
        * ...
      * *enhancements*
        * allow tweaking of easyconfigs from different toolchains ([PR #3669](https://github.com/easybuilders/easybuild-framework/pull/3669))
        * add a 'sync pr' message when the PR has a mergeable state but is showing a failed status for the test suite on the last commit ([PR #3967](https://github.com/easybuilders/easybuild-framework/pull/3967))
        * add end-to-end test for running EasyBuild in different Linux distros using containers ([PR #3968](https://github.com/easybuilders/easybuild-framework/pull/3968))
          * using containers from [`easybuild-containers` repo](https://github.com/orgs/easybuilders/packages?repo_name=easybuild-containers)
        * use '`zypper search -i`' to check whether specified OS dependency is installed on openSUSE ([PR #3973](https://github.com/easybuilders/easybuild-framework/pull/3973))
        * add support for post-install patches ([PR #3974](https://github.com/easybuilders/easybuild-framework/pull/3974))
        * support for using environment variables inside modextrapaths/modextravars ([issue #3972](https://github.com/easybuilders/easybuild-framework/issues/3972))
      * *changes*
        * ...
    * **easyblocks**
      * bug fixes
        * set `$NINJAFLAGS` to make sure Ninja doesn't use all visible cores when building Qt5 ([PR #2338](https://github.com/easybuilders/easybuild-easyblocks/pull/2338))
          * so be done more generally in EasyBuild framework instead?
          * perhaps only when `Ninja` is included as a build dependency?
        * enable system SSL certificates in OpenSSL installations ([PR #2683](https://github.com/easybuilders/easybuild-easyblocks/pull/2683))
          * to fix ([issue #2674](https://github.com/easybuilders/easybuild-easyblocks/issues/2674))
      * enhancements
        * add automatic CUDA support for ELPA ([PR #2673](https://github.com/easybuilders/easybuild-easyblocks/pull/2673))
        * enhance Clang easyblock to add support for building with AMDGPU offload ([PR #2684](https://github.com/easybuilders/easybuild-easyblocks/pull/2684))
        *  avoid dependency on '`which`' command in sanity check for Python, use '`command -v`' instead ([PR #2687](https://github.com/easybuilders/easybuild-easyblocks/pull/2687))
      * *updates*
        * update wxPython easyblock to support wxPython v4.1 ([PR #2689](https://github.com/easybuilders/easybuild-easyblocks/pull/2689))
        * update Siesta EasyBlock to support GCC 10+ by adding `-fallow-argument-mismatch` Fortran compiler option ([PR #2690](https://github.com/easybuilders/easybuild-easyblocks/pull/2690))
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * bug fixes
        * add missing xxd build dependency for recent PLUMED versions (2.6.2, 2.7.x) ([PR #14847](https://github.com/easybuilders/easybuild-easyconfigs/pull/14847))
        * downgrade dependency on nodejs and use jupyter-server-proxy in jupyter-matlab-proxy and configurable-http-proxy ([PR #14942](https://github.com/easybuilders/easybuild-easyconfigs/pull/14942))
        * patch for Clang-9.0.1-GCCcore ([PR #15007](https://github.com/easybuilders/easybuild-easyconfigs/pull/15007))
        * fix GBprocesS easyconfig by switching to source tarball created using git_config ([PR #15048](https://github.com/easybuilders/easybuild-easyconfigs/pull/15048))
        * fix installation of RDKit by using `-DBoost_NO_BOOST_CMAKE=ON` ([PR #15051](https://github.com/easybuilders/easybuild-easyconfigs/pull/15051))
        * R-4.1.2-foss-2021b.eb install failing ([issue #15005](https://github.com/easybuilders/easybuild-easyconfigs/issues/15005))
          * includes some suggested changes w.r.t. PROJ + NLopt that we should apply?
          * to be tested in (fat?) container image
      * enhancements
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * MPItrampoline-based toolchain (WIP) ([PR #14607](https://github.com/easybuilders/easybuild-easyconfigs/pull/14607))
        * OpenFAST ([PR #15032](https://github.com/easybuilders/easybuild-easyconfigs/pull/15032))
      * *noteworthy software updates*
        * DIRAC v22.0 ([PR #15008](https://github.com/easybuilders/easybuild-easyconfigs/pull/15008))
        * RoseTTAFold v1.0.0 ([PR #13795](https://github.com/easybuilders/easybuild-easyconfigs/pull/13795))
        * TensorFlow v2.7.1 (WIP) ([PR #14990](https://github.com/easybuilders/easybuild-easyconfigs/pull/14990))
          * failing tests are for new features of TensorFlow
          * ignore these failing tests for now, report upstream

### Broader testing

* Goal: broader testing of EasyBuild, in different (controlled) OS environment
* using container images: https://github.com/easybuilders/easybuild-containers
  * https://github.com/orgs/easybuilders/packages?repo_name=easybuild-containers
  * containers include basic OS + list of packages required by EasyBuild (`python`, `Lmod`, `make`, `patch`, etc.)
  * container images available for both `x86_64` and `aarch64`
  * can be used with Singularity (`x86_64` vs `aarch64` will be picked automatically by Singularity)
```
singularity shell docker://ghcr.io/easybuilders/centos-7.9
singularity shell docker://ghcr.io/easybuilders/centos-8.4
singularity shell docker://ghcr.io/easybuilders/fedora-35
singularity shell docker://ghcr.io/easybuilders/opensuse-15.3
singularity shell docker://ghcr.io/easybuilders/rockylinux-8.5
singularity shell docker://ghcr.io/easybuilders/ubuntu-20.04
```
* current status:
  * OS packages installed in container images so `R-4.1.2-foss-2021b.eb` and all dependencies can be installed
  * working (on `x86_64`):
    * CentOS 7.9
    * openSUSE 15.4 (now switch to 15.3 since 15.4 is alpha)
    * Ubuntu 20.04
  * WIP:
    * all containers on `aarch64`
    * `x86_64`:
      * CentOS 8.4 (EOL)
      * Rocky Linux 8.5
      * Fedora 35
      * build issue with `GCCcore/11.2.0` to be figured out:
```
g++ -std=c++11   -g -DIN_GCC     -fno-exceptions -fno-rtti -fasynchronous-unwind-tables -W -Wall -Wno-narrowing -Wwrite-strings -Wcast-qual -Wno-error=format-diag -Wno-format -Wmissing-format-attribute -Woverloaded-virtual -pedantic -Wno-long-long -Wno-variadic-macros -Wno-overlength-strings   -DHAVE_CONFIG_H  -DGENERATOR_FILE -fno-PIE -static-libstdc++ -static-libgcc  -no-pie -o build/genenums \
    build/genenums.o build/read-md.o build/errors.o ../build-x86_64-pc-linux-gnu/libiberty/libiberty.a
../../gcc/read-md.h:327: error: undefined reference to 'operator delete(void*)'
../../gcc/read-md.c:1043: error: undefined reference to 'operator delete(void*)'
```
* future work:
  * let `boegelbot` test PRs in multiple different containers on `generoso`
    * which ones should we consider "tier 1" (tests *must* be successful)?
  * minimal vs standard vs fat container images
    * minimal: without C/C++ compiler, Perl, etc.
    * fat: incl. stuff is often installed system-wide, like Boost, CMake, `pkg-config`, etc.

### OpenMPI + CUDA, OpenMPI 5.x

* `foss` + CUDA + UCX-CUDA apparently doesn't fully work as expected...
* see [easyconfigs issue #14801](https://github.com/easybuilders/easybuild-easyconfigs/issues/14801)
* see upstream issue "`Specific OSU benchmarks segfault when non-CUDA aware OpenMPI 4.1.1 compiled with CUDA-aware UCX`" @ https://github.com/open-mpi/ompi/issues/9906
* Åke: working proof-of-concept patched OpenMPI @ https://github.com/easybuilders/easybuild-easyconfigs/pull/14919
  * feedback wanted!
  * this is just a starting point, also need `OpenMPI-CUDA` (will need a custom easyblock)
  * patches could be sent upstream to `4.1` branch as a way of communicating what we want to be able to do with OpenMPI 5.0 (without patches)?

### Q&A

* Åke: working on VisIt easyconfig...