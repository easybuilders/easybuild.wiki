(back to [[Conference calls]])

Notes on the **183th** EasyBuild conference call, Wednesday Oct 13th 2021 (15:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)

* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Miguel Dias Costa (Univ. of Singapore)

#### Agenda

* overview of recent developments
* support for using Intel SVML in numpy
* broken PMIx detection in OpenMPI 4.x
* Perl-minimal as wrapper around system Perl in the style of OpenSSL?
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.4.2 (Sept 7th 2021)
  * next release
    * EasyBuild v4.5.0 (some significant enhancements already in the pipeline)
    * ETA: mid Oct'21 (?)
    * project with target issues/PRs for this release: https://github.com/orgs/easybuilders/projects/14
* recent changes
    * **framework**
      * *bug fixes*
        * fix `copy_file` so it doesn't fail when copying a symbolic link if the target path is an existing directory ([PR #3855](https://github.com/easybuilders/easybuild-framework/pull/3855))
      * *enhancements*
        * add support for collecting GPU info (via nvidia-smi), and include it in --show-system-info and test report ([PR #3851](https://github.com/easybuilders/easybuild-framework/pull/3851))
      * *changes*
        * ...
    * **easyblocks**
      * *bug fixes*
        * fix installation of `libcp2k` for recent CP2K versions ([PR #2585](https://github.com/easybuilders/easybuild-easyblocks/pull/2585))
      * *enhancements*
        * update `MotionCor2` easyblock to consider to locations for built binary ([PR #2541](https://github.com/easybuilders/easybuild-easyblocks/pull/2541) + [PR #2598](https://github.com/easybuilders/easybuild-easyblocks/pull/2598))
        * enhance FlexiBLAS easyblock to support building with Intel MKL (imkl) as backend ([PR #2588](https://github.com/easybuilders/easybuild-easyblocks/pull/2588))
          * related easyconfigs PR: [#14082](https://github.com/easybuilders/easybuild-easyconfigs/pull/14082)
          * requires pulling `imkl` to compiler-only toolchain, to avoid having to use an MPI toolchain for FlexiBLAS...
        * update MATLAB easyblock for 2021b (jre is no longer included) ([PR #2589](https://github.com/easybuilders/easybuild-easyblocks/pull/2589))
        * update OpenCV easyblock to detect GTK3 and GTK2 dependencies (next to GTK+) ([PR #2591](https://github.com/easybuilders/easybuild-easyblocks/pull/2591))
        * enhance COMSOL easyblock to change permission on build directory during extract step (to allow using patches) ([PR #2598](https://github.com/easybuilders/easybuild-easyblocks/pull/2598))
      * new easyblocks
         * *(none)*
      * *changes*
        * *(none)*
    * **easyconfigs**
      * ~25 easyconfig PRs merged since last conf call
      * *bug fixes*
        * also add location to MPI startup tests to $PATH in OSU-Micro-Benchmarks easyconfigs ([PR #14126](https://github.com/easybuilders/easybuild-easyconfigs/pull/14126))
      * *enhancements*
        * ...
      * *new software*
        * ...
      * *noteworthy software updates*
        * OpenBLAS 0.3.18 ([PR #14105](https://github.com/easybuilders/easybuild-easyconfigs/pull/14105))
        * AlphaFold 2.0.1 ([PR #14111](https://github.com/easybuilders/easybuild-easyconfigs/pull/14111))
      * changes
        * ...
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * sources for extensions are still downloaded with `--module-only` ([issue #3849](https://github.com/easybuilders/easybuild-framework/issues/3849))
      * *enhancements*
        * use separate different progress bars for different aspects of the installations being performed **(WIP)** ([PR #3844](https://github.com/easybuilders/easybuild-framework/pull/3844))
      * *changes*
        * ...
    * **easyblocks**
      * *reported bugs / bug fixes*
        * restore RPATH wrappers for OpenMPI sanity check (WIP) ([PR #2582](https://github.com/easybuilders/easybuild-easyblocks/pull/2582))
        * avoid that path to CUDA install directory is added to $PATH ([PR #2593](https://github.com/easybuilders/easybuild-easyblocks/pull/2593))
      * *enhancements*
        * enhance GCC easyblock to add support for AMD GPU offloading ([PR #2578](https://github.com/easybuilders/easybuild-easyblocks/pull/2578))
      * *changes*
        * don't use `--config=mkl` for TensorFlow 2.4+ ([PR #2583](https://github.com/easybuilders/easybuild-easyblocks/pull/2583))
          * cfr. reported performance problems for CPU-only TensorFlow installations ([issue #2577](https://github.com/easybuilders/easybuild-easyblocks/issues/2577)), which can worked around via `export OMP_NUM_THREADS=1`
          * blocked by broken TensorFlow tests when not using `--config=mkl` (see https://github.com/tensorflow/tensorflow/issues/52151)
          * **should we make not using `--config=mkl` opt-in for now, so we can switch to it for selected (latest) TensorFlow versions?**
      * *new software*
        * *(nothing major?)*
    * **easyconfigs**
      * *bug reports & fixes*
        * remove superfluous `-DCMAKE_BUILD_TYPE` ([PR #13384](https://github.com/easybuilders/easybuild-easyconfigs/pull/13384))
      * *enhancements*
        * Add CI check for `CMAKE_BUILD_TYPE` ([PR #14008](https://github.com/easybuilders/easybuild-easyconfigs/pull/14008))
      * changes
        * update to UCX 1.11.2 as dependency for OpenMPI 4.1.1 ([PR #14090](https://github.com/easybuilders/easybuild-easyconfigs/pull/14090))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * SciPy-bundle with `intel/2021a` ([PR #12964](https://github.com/easybuilders/easybuild-easyconfigs/pull/12964))
          * need to look into handful of failing tests...
        * `intel/2021.09` ([PR #14085](https://github.com/easybuilders/easybuild-easyconfigs/pull/14085))

### Common toolchains

#### 2021b (WIP!)

* for now: `foss/2021.07` and `intel/2021.09` (candidates for `2021b` after testing confirms they work well)
  * `foss/2021.07`: included with EasyBuild v4.4.2 release
  * `intel/2021.09`: WIP at [PR #14085](https://github.com/easybuilders/easybuild-easyconfigs/pull/14085)
      * includes `intel-compilers` 2021.4 release, which support GCC 11.2
      * includes `impi` 2021.4 **on top of UCX 1.11.2**
* [PR #14090](https://github.com/easybuilders/easybuild-easyconfigs/pull/14090) (+ [PR #14091](https://github.com/easybuilders/easybuild-easyconfigs/pull/14091)) suggests bumping UCX to 1.11.2 (from 1.11.0) for the OpenMPI involved in `foss/2021.07`
* failing tests for `SciPy-bundle` with `foss/2021.07` ([PR #13789](https://github.com/easybuilders/easybuild-easyconfigs/pull/13789))
* **toolchain working group to follow up on this** (?)

### Support for using Intel SVML in numpy

* see https://www.phoronix.com/scan.php?page=news_item&px=Intel-Numpy-AVX-512-Landed
* [easyconfigs issue #14121](https://github.com/easybuilders/easybuild-easyconfigs/issues/14121)

### Broken PMIx detection in OpenMPI 4.x

* see https://github.com/open-mpi/ompi/issues/8823

### Perl-minimal as wrapper around system Perl in the style of OpenSSL?

* ...

### Q&A

* ...