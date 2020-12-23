(back to [[Conference calls]])

Notes on the **163rd** EasyBuild conference call, Wednesday December 23rd 2020 (9:00 UTC - 10:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)


* Sebatian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (University of Birmingham, UK)
* Alex Domingo (ULB, Belgium)
* Fotis Georgatos (SDSC, Switzerland)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Robert Mijakovic (LuxProvide)
* Pavlin Mitev (Uppsala Univ., Sweden)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (ComputeCanada)
* Victor Rusu (CSCS, Switzerland)
* Lars Viklund (Umeå University, Sweden)


#### Agenda

* update on recent developments
* support for installing/using a toolchain based on Intel oneAPI
* compilers and libraries for AMD toolchain (AOCC & co)
* pros and cons for merging `foss` and `fosscuda` toolchains
* Q&A

### Recent developments

* recent changes
    * **framework**
      * *bug fixes*
        * *(none)*
      * *enhancements*
        * *(none)*
    * **easyblocks**
      * *bug fixes*
        * *(nothing special)*
      * *enhancements*
        * create versioned symlinks (`cmake3`) for CMake commands ([PR #2259](https://github.com/easybuilders/easybuild-easyblocks/pull/2259))
          * to avoid that PyTorch picks up `cmake3` from system...
        * unify handling of `pylibdirs` and don't add duplicated `$PYTHONPATH` in `PythonBundle` ([PR #2281](https://github.com/easybuilders/easybuild-easyblocks/pull/2281))
        * add options to run unit tests to TensorFlow EasyBlock ([PR #2263](https://github.com/easybuilders/easybuild-easyblocks/pull/2263))
      * *new software*
        * *(nothing special)*
    * **easyconfigs**
      * *bug fixes*
        * fix name of source file for GDRCopy v2.1 ([PR #11887](https://github.com/easybuilders/easybuild-easyconfigs/pull/11887))
        * add patch to fix miscompilation bug on POWER for GCC 8.x and 9.x ([PR #11837](https://github.com/easybuilders/easybuild-easyconfigs/pull/11837))
        * fix compilation of TensorFlow 2.3.1 with CUDA and glibc 2.26 on POWER ([PR #11859](https://github.com/easybuilders/easybuild-easyconfigs/pull/11859))
      * *enhancements*
        * *(nothing special)*
      * *new software*
        * SeisSol ([PR #7194](https://github.com/easybuilders/easybuild-easyconfigs/pull/7194))
      * *software updates*
        * LibInt for `2020b` toolchains ([PR #11665](https://github.com/easybuilders/easybuild-easyconfigs/pull/11665))
        * PLUMED for `2020b` toolchains ([PR #11668](https://github.com/easybuilders/easybuild-easyconfigs/pull/11668))
        * R v4.0.3 ([PR #11663](https://github.com/easybuilders/easybuild-easyconfigs/pull/11663) + [PR #11922](https://github.com/easybuilders/easybuild-easyconfigs/pull/11922))
      * *changes*
        * replace easyconfigs for bpp-core/bpp-phyl/bpp-seq v2.4.1 with a single easyconfig for BioPP v2.4.1 (using Bundle easyblock) ([PR #11609](https://github.com/easybuilders/easybuild-easyconfigs/pull/11609))
* to merge/fix/tackle soon
    * **framework** ([v4.4.0 milestone](https://github.com/easybuilders/easybuild-framework/milestone/81))
      * support additional features in easystack files (see issues [#3468](https://github.com/easybuilders/easybuild-framework/issues/3468), [#3512](https://github.com/easybuilders/easybuild-framework/issues/3512), [#3513](https://github.com/easybuilders/easybuild-framework/issues/3513), [#3516](https://github.com/easybuilders/easybuild-framework/issues/3516))
      * directories that don't contain any library files shouldn't be added to `$LD_LIBRARY_PATH` ([issue #3504](https://github.com/easybuilders/easybuild-framework/issues/3504))
      * EasyBuild may loop forever when out of disk space ([issue #3531](https://github.com/easybuilders/easybuild-framework/issues/3531))
      * log files leaking into each other when using `--robot` ([issue #3533](https://github.com/easybuilders/easybuild-framework/issues/3533))
      * avoid duplicate or useless entries in RPATH ([issue #3534](https://github.com/easybuilders/easybuild-framework/issues/3534))
    * **easyblocks** ([v4.4.0 milestone](https://github.com/easybuilders/easybuild-easyblocks/milestone/70))
      * *bug fixes*
        * correctly determine path to active binutils in TensorFlow easyblock ([PR #2218](https://github.com/easybuilders/easybuild-easyblocks/pull/2218))
        * fix taking into account `--sysroot` when installing/using CMake
          * two options:
            * use toolchain file in `CMakeMake` ([PR #2247](https://github.com/easybuilders/easybuild-easyblocks/pull/2247))
            * patch CMake installation ([PR #2248](https://github.com/easybuilders/easybuild-easyblocks/pull/2248))
        * check `scipy` test results ([PR #2241](https://github.com/easybuilders/easybuild-easyblocks/pull/2241))
          * some `scipy` tests are failing, have to tweak accuracy tolerances?
      * *enhancements*
        * enhance OpenBLAS easyblock to make it aware of `optarch` ([PR #1946](https://github.com/easybuilders/easybuild-easyblocks/pull/1946))
        * run `motorBike` tutorial case for recent (community) OpenFOAM versions ([PR #2201](https://github.com/easybuilders/easybuild-easyblocks/pull/2201))
          * needs testing...
        * add support for statically linking Bazel ([PR #2272](https://github.com/easybuilders/easybuild-easyblocks/pull/2272))
        * set `$PYTHONNOUSERSITE` in PythonBundle.extensions_step ([PR #2272](https://github.com/easybuilders/easybuild-easyblocks/pull/2272))
        * improve Bazel EasyBlock ([PR #2285](https://github.com/easybuilders/easybuild-easyblocks/pull/2285))
        * add support for skipping steps in Extension PythonPackages ([PR #2290](https://github.com/easybuilders/easybuild-easyblocks/pull/2290))
        * set `$TF_GPU_COUNT` and `$TF_TESTS_PER_GPU` for TensorFlow tests ([PR #2292](https://github.com/easybuilders/easybuild-easyblocks/pull/2292))
      * *new software*
        * custom easyblock for `ADIOS` ([PR #2070](https://github.com/easybuilders/easybuild-easyblocks/pull/2070)), `JAX` ([PR #2262](https://github.com/easybuilders/easybuild-easyblocks/pull/2262)),  `RELION` ([PR #2274](https://github.com/easybuilders/easybuild-easyblocks/pull/2274))
    * **easyconfigs** ([v4.4.0 milestone](https://github.com/easybuilders/easybuild-easyconfigs/milestone/75))
      * *bug fixes*
        * added missing space in `configopts` in ParaView 5.8.0 easyconfigs using 2020a toolchain ([PR #10989](https://github.com/easybuilders/easybuild-easyconfigs/pull/10989))
          * *(cfr. discussion last conf call)*
      * *enhancements*
      * *new software*
        * `gobff` toolchains ([PR #11761](https://github.com/easybuilders/easybuild-easyconfigs/pull/11761))
          * exceptions need to be added to tests
      * *software updates*
        * Julia 1.5.2 (WIP) ([PR #11522](https://github.com/easybuilders/easybuild-easyconfigs/pull/11522))
        * PyTorch 1.7 (WIP) ([PR #11636](https://github.com/easybuilders/easybuild-easyconfigs/pull/11636))
        * TensorFlow 2.4.0 (WIP) ([PR #11637](https://github.com/easybuilders/easybuild-easyconfigs/pull/11637))
        * QIIME2 2020.08 (WIP) ([PR #11661](https://github.com/easybuilders/easybuild-easyconfigs/pull/11661))

### Support for installing/using a toolchain based on Intel oneAPI

### Compilers and libraries for AMD toolchain (AOCC & co)

### Pros and cons for merging `foss` and `fosscuda` toolchains

### Q&A

* 