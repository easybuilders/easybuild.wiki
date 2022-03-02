(back to [[Conference calls]])

Notes on the **192nd** EasyBuild conference call, Wednesday 2 Mar 2022 (09:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)

* Sebastian Achilles (JSC, Germany)
* Erica Bianco (HPCNow!)
* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (VUB, Belgium)
* Em Dragowsky (CWRU, US)
* Jasper Grimm (University of York, UK)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (Univ. of Antwerpen - LUMI)
* Alan O'Cais (CECAM)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (ComputeCanada)
* Jurij Pečar (EMBL, Germany) 
* Jörg Saßmannshausen
* Åke Sandgren (Umeå University, Sweden)
* Fotis Georgatos (EPFL, Switzerland)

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
        * add nvompi toolchain definition (NVHPC + ParaStationMPI) ([PR #3970](https://github.com/easybuilders/easybuild-framework/pull/3970))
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
      * ~XXX easyconfig PRs merged since last conf call!
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
       * AlphaFold v2.1.2
          * `foss/2020b` + `fosscuda/2020b` ([PR #14905](https://github.com/easybuilders/easybuild-easyconfigs/pull/14905))
          * `foss/2021a` ([PR #14985](https://github.com/easybuilders/easybuild-easyconfigs/pull/14985))
          * `foss/2021a` + CUDA 11.3.1 ([PR #14986](https://github.com/easybuilders/easybuild-easyconfigs/pull/14986))
      * changes
        * ...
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
        * set `$NINJAFLAGS` to make sure Ninja doesn't use all visible cores when building Qt5 ([PR #2338[(https://github.com/easybuilders/easybuild-easyblocks/pull/2338))
          * so be done more generally in EasyBuild framework instead?
          * perhaps only when `Ninja` is included as a build dependency?
        * enable system SSL certificates in OpenSSL installations ([PR #2683](https://github.com/easybuilders/easybuild-easyblocks/pull/2683))
          * to fix ([issue #2674](https://github.com/easybuilders/easybuild-easyblocks/issues/2674))
      * enhancements
        * add automatic CUDA support for ELPA ([PR #2673](https://github.com/easybuilders/easybuild-easyblocks/pull/2673))
        * enhance Clang easyblock to add support for building with AMDGPU offload ([PR #2684](https://github.com/easybuilders/easybuild-easyblocks/pull/2684))
        *  avoid dependency on 'which' command in sanity check for Python, use 'command -v' instead ([PR #2687](https://github.com/easybuilders/easybuild-easyblocks/pull/2687))
      * *updates*
        * update wxPython easyblock to support wxPython v4.1 ([PR #2689](https://github.com/easybuilders/easybuild-easyblocks/pull/2689))
        * update Siesta EasyBlock to support GCC 10+ by adding `-fallow-argument-mismatch` Fortran compiler option ([PR #2690](https://github.com/easybuilders/easybuild-easyblocks/pull/2690))
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * bug fixes
        * R-4.1.2-foss-2021b.eb install failing ([issue #15005](https://github.com/easybuilders/easybuild-easyconfigs/issues/15005))
          * includes some suggested changes w.r.t. PROJ + NLopt that we should apply?
      * enhancements
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * MPItrampoline-based toolchain (WIP) ([PR #14607](https://github.com/easybuilders/easybuild-easyconfigs/pull/14607))
      * *noteworthy software updates*
        * RoseTTAFold v1.0.0 ([PR #13795](https://github.com/easybuilders/easybuild-easyconfigs/pull/13795))
        * TensorFlow v2.7.1 (WIP) ([PR #14990](https://github.com/easybuilders/easybuild-easyconfigs/pull/14990))

### Broader testing

* EasyBuild v4.5.2 was crashing hard on SLES-based OSs (fixed in EasyBuild v4.5.3)
* We should have caught this prior to the release of EasyBuild v4.5.2...
* Current testing is too focused on RHEL derivates (mainly CentOS 7 + Rocky Linux 8 currently)
* We should start using container images to test (selected?) contributions in more OS configurations
  * Different distros + versions (CentOS, Rocky, Ubuntu, openSUSE, ...)
  * Standard vs minimal vs fat configurations
    * `standard`: `g++` and other common packages installed in OS
    * `minimal`: only the bare minimum required by EasyBuild: `python(3)`, `module`, `tar`, `gzip`, `bzip2`, `patch`, `make`, ...
    * `fat`: also packages that are often available in the OS, and are known to cause trouble sometimes (`Boost`, `cmake`, ...)
* This blows up the matrix of test configurations up *a lot*, so we have to make choices...
  * on `generoso` (Rocky Linux 8): ~1.3TB of disk space used for ~5.1k software installations (excl. sources)
  * only use `standard` configuration for building compilers, otherwise use `minimal`?
  * focus on CentOS 7 + Rocky 8 (all contributions)
  * make testing with other OSs opt-in, or avoid blocking PRs in case of problems that are not easy to fix?
* new repository: https://github.com/easybuilders/easybuild-containers
  * starting point for testing EasyBuild in container images
  * `Dockerfile` for different OSs
  * Docker images are built automatically through GitHub Actions
  * can be consumed using Singularity, for example: `singularity shell docker://ghcr.io/easybuilders/opensuse-15.4`
  * only bare minimum of packages is installed: Python + Lmod
  * more stuff definitely needs to be added: `tar`, `patch`, `make`, etc.
* TODO:
  * set up container recipes for `standard` vs `minimal` vs `fat`
  * maybe *generate* container recipes to facilitate maintenance?

### OpenMPI + CUDA, OpenMPI 5.x

* `foss` + CUDA + UCX-CUDA apparently doesn't fully work as expected...
* see [easyconfigs issue #14801](https://github.com/easybuilders/easybuild-easyconfigs/issues/14801)
* see upstream issue "`Specific OSU benchmarks segfault when non-CUDA aware OpenMPI 4.1.1 compiled with CUDA-aware UCX`" @ https://github.com/open-mpi/ompi/issues/9906
* Åke: working proof-of-concept patched OpenMPI @ https://github.com/easybuilders/easybuild-easyconfigs/pull/14919
  * feedback wanted!
  * this is just a starting point, also need `OpenMPI-CUDA` (will need a custom easyblock)

### Q&A

* ...