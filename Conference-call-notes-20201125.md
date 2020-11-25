(back to [[Conference calls]])

Notes on the **161st** EasyBuild conference call, Wednesday November 25th 2020 (9:00 UTC - 10:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Simon
* Alan
* Jörg
* Adam
* Sebatian Achilles (JSC, Germany)

* Alex Domingo (VUB, Belgium)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Denis Kristak (INUITS)
* Terje Kvernes (University of Oslo, Norway)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (ComputeCanada)
* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)


#### Agenda

* recent developments
* easyconfigs for 2020b generation
* virtual EasyBuild User Meeting
* Q&A

### Recent developments

* recent changes
    * **framework**
      * *bug fixes*
        * don't pass username in `github_api_get_request` when no GitHub token is available ([PR #3494](https://github.com/easybuilders/easybuild-framework/pull/3494))
        * graciously handle wrong PR # in `fetch_pr_data` ([PR #3503](https://github.com/easybuilders/easybuild-framework/pull/3503))
      * *enhancements*
        * 
      * *changes*
        * 
    * **easyblocks**
      * *bug fixes*
        * fix two bugs in GROMACS easyblock when using GCC & MKL for FFT and BLAS/LAPACK ([PR #2212](https://github.com/easybuilders/easybuild-easyblocks/pull/2212))
        * always define `$FCCPP` in QuantumESPRESSO easyblock ([PR #2221](https://github.com/easybuilders/easybuild-easyblocks/pull/2221))
        * only configure Python with `--enable-optimizations` when compiling Python with (recent) GCC compiler [PR #2228](https://github.com/easybuilders/easybuild-easyblocks/pull/2228)
        * Don't try to patch newer versions of Bazel where the patches won't apply ([PR #2249](https://github.com/easybuilders/easybuild-easyblocks/pull/2249))
        * fix sanity check for Boost with multithreading support ([PR #2231](https://github.com/easybuilders/easybuild-easyblocks/pull/2231))
      * *enhancements*
        * enhance extension filter for Python packages to ignore user site dir when for checking Python package extensions ([PR #2224](https://github.com/easybuilders/easybuild-easyblocks/pull/2224))
        * add support for building Clang with OpenMP offload support ([PR #2229](https://github.com/easybuilders/easybuild-easyblocks/pull/2229))
        * add support for building GCC with GPU offloading support via `nvptx` ([PR #2235](https://github.com/easybuilders/easybuild-easyblocks/pull/2235))
        * evaluate `numpy` test results (rather than ignoring them) ([PR #2238](https://github.com/easybuilders/easybuild-easyblocks/pull/2238))
    * **easyconfigs**
      * *bug fixes*
        * in-place update to magma 2.5.4 for PyTorch easyconfigs using fosscuda/2019b toolchain ([PR #11726](https://github.com/easybuilders/easybuild-easyconfigs/pull/11726)
      * *enhancements*
        * 
      * *new software*
        * 
      * *software updates*
        * Clang 11.0 ([PR #11729](https://github.com/easybuilders/easybuild-easyconfigs/pull/11729)
      * *changes*
        * 
* to merge soon
    * **framework** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-framework/milestone/82))
      * *bug fixes*
        * fix combination of `--copy-eb` and `--from-pr` (PRs [#3473](https://github.com/easybuilders/easybuild-framework/pull/3473) + [#3482](https://github.com/easybuilders/easybuild-framework/pull/3482))
          * needs more love after other PRs that were split off have been merged...
        * crash in `apply_regex_substitutions` when passing list of paths to patch ([issue #3493](https://github.com/easybuilders/easybuild-framework/issues/3493))
        * check if PR is already merged in `--merge-pr` ([PR #3502](https://github.com/easybuilders/easybuild-framework/pull/3502))
      * *enhancements*
        * enhance `apply_regex_substitutions` to allow specifying action to take in case there are no matches ([PR #3440](https://github.com/easybuilders/easybuild-framework/pull/3440))
        * add support for using customized HTTP headers in `download_file` ([PR #3472](https://github.com/easybuilders/easybuild-framework/pull/3472))
        * support for specifying easyconfig files via "easystack" file ([PR #3479](https://github.com/easybuilders/easybuild-framework/pull/3479))
    * **easyblocks** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-easyblocks/milestone/69))
      * *bug fixes*
        * correctly determine path to active binutils in TensorFlow easyblock ([PR #2218](https://github.com/easybuilders/easybuild-easyblocks/pull/2218))
        * fix taking into account `--sysroot` when installing/using CMake
          * two options:
            * use toolchain file in `CMakeMake` ([PR #2247](https://github.com/easybuilders/easybuild-easyblocks/pull/2247))
            * patch CMake installation ([PR #2248](https://github.com/easybuilders/easybuild-easyblocks/pull/2248))
        * scipy test results ([PR #2241](https://github.com/easybuilders/easybuild-easyblocks/pull/2241)
         * some scipy tests are failing, have to tweak accuracy tolerances?
      * *enhancements*
        * enhance OpenBLAS easyblock to make it aware of `optarch` ([PR #1946](https://github.com/easybuilders/easybuild-easyblocks/pull/1946))
        * improve config checks for Boost.MPI and Boost.Python and fix sanity checks of MT libs ([PR #2167](https://github.com/easybuilders/easybuild-easyblocks/pull/2167))
        * run `motorBike` tutorial case for recent (community) OpenFOAM versions ([PR #2201](https://github.com/easybuilders/easybuild-easyblocks/pull/2201))
          * needs testing...
        * enhance OpenMPI easyblock to catch any `--with-ucx*` configure options ([PR #2230](https://github.com/easybuilders/easybuild-easyblocks/pull/2230)
      * *new software*
        * custom easyblock for `Metagenome-Atlas` ([PR #2219](https://github.com/easybuilders/easybuild-easyblocks/pull/2219))
    * **easyconfigs** ([v4.3.2 milestone](https://github.com/easybuilders/easybuild-easyconfigs/milestone/74))
      * *bug fixes*
        * added missing space in `configopts` in ParaView 5.8.0 easyconfigs using 2020a toolchain ([PR #10989](https://github.com/easybuilders/easybuild-easyconfigs/pull/10989))
          * *(cfr. discussion last conf call)*
        * Add patch to fix possible memory leak in OpenBLAS ([PR #11745](https://github.com/easybuilders/easybuild-easyconfigs/pull/11745))
      * *enhancements*
      * *new software*
        * 
      * *software updates*
        * Julia 1.5.2 ([PR #11522](https://github.com/easybuilders/easybuild-easyconfigs/pull/11522))
        * PyTorch 1.7 (WIP) ([PR #11636](https://github.com/easybuilders/easybuild-easyconfigs/pull/11636))
        * TensorFlow 2.4.0 (WIP) ([PR #11637](https://github.com/easybuilders/easybuild-easyconfigs/pull/11637))
        * QIIME2 2020.08 (WIP) ([PR #11661](https://github.com/easybuilders/easybuild-easyconfigs/pull/11661))
        * *see PRs for `2020b` generation of easyconfigs (more below)*

### easyconfigs for 2020b generation

* done (to be included in EasyBuild v4.3.2)
  * `foss/2020b` ([PR #11489](https://github.com/easybuilders/easybuild-easyconfigs/pull/11489)
  * `fosscuda/2020b` ([PR #11701](https://github.com/easybuilders/easybuild-easyconfigs/pull/11701))
  * `intel/2020b` ([PR #11337](https://github.com/easybuilders/easybuild-easyconfigs/pull/11337))
* **TODO**:
  * [ ] `intelcuda/2020b` ([PR #11730](https://github.com/easybuilders/easybuild-easyconfigs/pull/11730))
  * [x] Boost 1.74.0 (without MPI) ([PR #11642](https://github.com/easybuilders/easybuild-easyconfigs/pull/11642))
  * [ ] CP2K 7.1
    * [ ] `foss/2020b`: [PR #11669](https://github.com/easybuilders/easybuild-easyconfigs/pull/11669)
    * [ ] `intel/2020b`: [PR #11670](https://github.com/easybuilders/easybuild-easyconfigs/pull/11670))
  * [x] HDF5, netCDF, netCDF-Fortran ([PR #11639](https://github.com/easybuilders/easybuild-easyconfigs/pull/11639))
  * [ ] FFmpeg ([PR #11671](https://github.com/easybuilders/easybuild-easyconfigs/pull/11671))
  * [x] FFTW 3.3.8 with `intel/2020b` ([PR #11664](https://github.com/easybuilders/easybuild-easyconfigs/pull/11664))
  * [X] GSL 2.6 ([PR #11650](https://github.com/easybuilders/easybuild-easyconfigs/pull/11650))
  * [ ] Libint 2.6.0 ([PR #11665](https://github.com/easybuilders/easybuild-easyconfigs/pull/11665))
  * [x] libxc 4.3.4 ([PR #11666](https://github.com/easybuilders/easybuild-easyconfigs/pull/11666))
  * [x] libxsmm 1.16.1 ([PR #11667](https://github.com/easybuilders/easybuild-easyconfigs/pull/11667))
  * [x] METIS 5.1.0 ([PR #11672](https://github.com/easybuilders/easybuild-easyconfigs/pull/11672))
  * [ ] OpenFOAM 8 *(PR pending)*
  * [x] OSU-Micro-Benchmarks 5.6.3 ([PR #11674](https://github.com/easybuilders/easybuild-easyconfigs/pull/11674))
  * [ ] Qt5 5.15.1 ([PR #11555](https://github.com/easybuilders/easybuild-easyconfigs/pull/11555))
    * **requires OpenSSL 1.1.x (CentOS 7 has OpenSSL 1.0.x)...**
  * [ ] PyQt5 5.15.5 ([PR #11563](https://github.com/easybuilders/easybuild-easyconfigs/pull/11563))
  * [ ] ParaView 5.8.1 *(PR pending)*
  * [ ] PLUMED 2.6.2 ([PR #11668](https://github.com/easybuilders/easybuild-easyconfigs/pull/11668))
  * [ ] R 4.0.3 ([PR #11663](https://github.com/easybuilders/easybuild-easyconfigs/pull/11663))
    * failing test reports?!
  * [x] SCOTCH 6.1.0 ([PR #11673](https://github.com/easybuilders/easybuild-easyconfigs/pull/11673))
  * [ ] `SciPy-bundle` 2020.11 ([PR #11629](https://github.com/easybuilders/easybuild-easyconfigs/pull/11629))
    * blocked by Mikael's failing tests?
  * WRF 3.9.1.1 ([PR #11675](https://github.com/easybuilders/easybuild-easyconfigs/pull/11675))
    * failing test reports on `generoso` (CentOS 8)?!

### Easyconfigs merge sprint

* next sprint (still) being planned...

### Ideas for next EasyBuild User Meeting

* see https://github.com/easybuilders/easybuild/wiki/6th-EasyBuild-User-Meeting
* CernVM-FS tutorial
* ReFrame tutorial
* Singularity demo or workshop by Jörg
  * talk to introduce Singularity (Mon)
  * multiple short workshops

### Q&A

* Alan: should `rstudio` be renamed?
  * only includes server component, shouldn't be lowercase
  * probably `RStudio-Server`
* Simon: fairly recent Intel MPI on CentOS 8: segfaults...
  * at HPC-UGent the `impi` in `intel/2019b` was bumped to the one used in `intel/2020a`
* Adam: should we start thinking about `2021a` toolchains
* Adam: should we promote adding of sanity check commands more?
  * require it in tests?
* Sebastian: which math libraries do people use on AMD Rome systems?
  * magic `I_MKL_DEBUG` environment variable, but only works with older `imkl` (2019.x version)
    * also doesn't give best performance when compared to BLIS
  * toolchain with BLIS
    * ~10% faster compared to imkl
    * pure `dgemm` was ~40% faster
    * only double precision kernels are well optimized for AMD Rome in recent imkl
    * in latest imkl version also provides fast-ish single precision kernels (but not as good as BLIS)
  * we should follow up on this in a dedicated conf call on EasyBuild toolchains in AMD systems