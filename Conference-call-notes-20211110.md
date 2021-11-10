(back to [[Conference calls]])

Notes on the **185th** EasyBuild conference call, Wednesday Nov 10th 2021 (16:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Bart Oldeman (ComputeCanada)

* Mikael Öhman (C3SE)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Alexandre Strube (Jülich Supercomputing Centre, Germany)
* Terje Kvernes (University of Oslo, Norway)
* Davide Vanzo (Microsoft)
* Fotis Georgatos (EPFL)
* Ake

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jorge Guerra (Universidad Polit écnica de Madrid, Spain)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Jurij Pečar (EMBL, Germany)

#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.5.0 (Oct 29th 2021)
  * ETA next release: end of Nov'21?
* recent changes
    * **framework**
      * *bug fixes*
        * restore resolving of non-broken symlinks in copy_file ([PR #3877](https://github.com/easybuilders/easybuild-framework/pull/3877))
        * explictly disable rebase when pulling develop branch to create a merge commit ([PR #3879](https://github.com/easybuilders/easybuild-framework/pull/3879))
          * required for recent Git versions, see ([issue #3873](https://github.com/easybuilders/easybuild-framework/issues/3873))
        * fix easyconfig + extensions progress bars when `--skip` is used ([PR #3882](https://github.com/easybuilders/easybuild-framework/pull/3882))
        * make sure correct include directory is used for FlexiBLAS toolchain component ([PR #3875](https://github.com/easybuilders/easybuild-framework/pull/3875), see also [issue #3868](https://github.com/easybuilders/easybuild-framework/issues/3868))
        * also dump environment to reprod directory ([PR #3374](https://github.com/easybuilders/easybuild-framework/pull/3374))
        * take into account that repositorypath could specify remote repository via `git@<server>:<org>/<repo>.git` ([PR #3893](https://github.com/easybuilders/easybuild-framework/pull/3893))
          * this fix is actually incomplete, also need to take into account `https://` and `ssh://` URIs, see [issue #3892](https://github.com/easybuilders/easybuild-framework/issues/3892)
      * *enhancements*
        * add initial/experimental support for installing extensions in parallel ([PR #3667](https://github.com/easybuilders/easybuild-framework/pull/3667) + [PR #3878](https://github.com/easybuilders/easybuild-framework/pull/3878))
          * see also https://docs.easybuild.io/en/latest/Installing_extensions_in_parallel.html
        * add `--review-pr-max` and `--review-pr-filter` options to limit easyconfigs used by `--review-pr` + retain order of easyconfigs being compared with ([PR #3754](https://github.com/easybuilders/easybuild-framework/pull/3754))
      * *changes*
        * only print the hook messages if EasyBuild is running in debug mode ([PR #3843](https://github.com/easybuilders/easybuild-framework/pull/3843))
        * deprecate old toolchain versions (pre-2019a common toolchains) ([PR #3876](https://github.com/easybuilders/easybuild-framework/pull/3876) + [PR #3884](https://github.com/easybuilders/easybuild-framework/pull/3884))
          * see also https://docs.easybuild.io/en/latest/Deprecated-easyconfigs.html#deprecated-toolchains
    * **easyblocks**
      * *bug fixes*
        * make sure custom easyblock for installing EasyBuild respects requested version of Python (like `$EB_PYTHON`) ([PR #2581](https://github.com/easybuilders/easybuild-easyblocks/pull/2581))
        * use correct include directory for FlexiBLAS ([PR #2610](https://github.com/easybuilders/easybuild-easyblocks/pull/2610))
      * *enhancements*
        * add support for installing R extensions in parallel ([PR #2408](https://github.com/easybuilders/easybuild-easyblocks/pull/2408))
        * enhance PETSc easyblock to run tests in parallel ([PR #2601](https://github.com/easybuilders/easybuild-easyblocks/pull/2601))
        * detect problem with compiling CPU detection code in configure output in GROMACS easyblock ([PR #2609](https://github.com/easybuilders/easybuild-easyblocks/pull/2609))
        * add custom custom easyconfig parameter '`backends`' in FlexiBLAS easyblock to specify backends ([PR #2605](https://github.com/easybuilders/easybuild-easyblocks/pull/2605))
      * new easyblocks
         * ...
      * *changes*
        * don't use `--config=mkl` for TensorFlow 2.4+ ([PR #2583](https://github.com/easybuilders/easybuild-easyblocks/pull/2583))
          * cfr. reported performance problems for CPU-only TensorFlow installations ([issue #2577](https://github.com/easybuilders/easybuild-easyblocks/issues/2577)), which can worked around via `export OMP_NUM_THREADS=1`
          * also fixes other problem with TensorFlow `tf.matmul` that ends up using CPU backend for 32bit floats ([issue #14120](https://github.com/easybuilders/easybuild-easyconfigs/issues/14120))
    * **easyconfigs**
      * ~100 easyconfig PRs merged since last conf call
      * *bug fixes*
        * add patch for GROMACS 2019.3 easyconfigs using CMake 3.15.3 to fix CPU detection ([PR #14212](https://github.com/easybuilders/easybuild-easyconfigs/pull/14212))
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * `nnU-Net` ([PR #14249](https://github.com/easybuilders/easybuild-easyconfigs/pull/14249))
      * *noteworthy software updates*
        * SciPy-bundle 2021.10 with `intel/2020b` ([PR #14255](https://github.com/easybuilders/easybuild-easyconfigs/pull/14255))
        * AlphaFold v2.1.1 ([PR #14273](https://github.com/easybuilders/easybuild-easyconfigs/pull/14273))
        * R v4.1.2 ([PR #14264](https://github.com/easybuilders/easybuild-easyconfigs/pull/14264))
        * Bioconductor 3.14 ([PR #14268](https://github.com/easybuilders/easybuild-easyconfigs/pull/14268))
      * changes
        * promote `foss/2021.07` to `foss/2021b` and update FFTW to 3.3.10 ([PR #14217](https://github.com/easybuilders/easybuild-easyconfigs/pull/14217))
        * promote `intel/2021.09` to `intel/2021b` ([PR #14218](https://github.com/easybuilders/easybuild-easyconfigs/pull/14218))
        * rename R bindings for Arrow to `arrow-R`, so it can be used in a lowercase module naming scheme ([PR #](https://github.com/easybuilders/easybuild-easyconfigs/pull/14262))
        * add BLIS and imkl (x86_64 only) builddependencies to FlexiBLAS 0.3.4 with GCC/11.2.0 toolchain ([PR #14225](https://github.com/easybuilders/easybuild-easyconfigs/pull/14225))
        * add missing dependencies for recent LibTIFF versions: XZ, jbigkit, zstd ([PR #14079](https://github.com/easybuilders/easybuild-easyconfigs/pull/14079))
          * this seems to have caused some fallout, see [issue #14219](https://github.com/easybuilders/easybuild-easyconfigs/issues/14219)
          * **ideas/suggestions to fix that regression are welcome in the issue!**
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * only remove lock if it was created in the same EasyBuild session (not if it existed already)  ([PR #3889](https://github.com/easybuilders/easybuild-framework/pull/3889))
        * TODO: fully fix regression w.r.t. using remote Git repository as easyconfigs archive ([issue #3892](https://github.com/easybuilders/easybuild-framework/issues/3892))
        * `builddir` not set correctly when `build_in_installdir = True` and running `--sanity-check-only` ([issue #3895](https://github.com/easybuilders/easybuild-framework/issues/3895))
      * *enhancements*
        * determine which extensions can be skipped in parallel (if `--parallel-extensions-install` is enabled) ([PR #3890](https://github.com/easybuilders/easybuild-framework/pull/3890))
      * *changes*
        * ...
    * **easyblocks**
      * *reported bugs / bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * allow oversubscription of MPI ranks w.r.t. available cores in sanity check
          * see also [issue #13945](https://github.com/easybuilders/easybuild-easyconfigs/issues/13945): OpenMPI does not build on machine with six cores
          * allow oversubscription in OpenMPI MPI execution check ([PR #2611](https://github.com/easybuilders/easybuild-easyblocks/pull/2611))
            * see also [PR #2570](https://github.com/easybuilders/easybuild-easyblocks/pull/2570): prevent OpenMPI from failing on machines with less than 8 cores
          * skip motorBike tutorial case in OpenFOAM sanity check if available cores < 6 ([PR #2615](https://github.com/easybuilders/easybuild-easyblocks/pull/2615))
          * it would be better to have a central fix for this in framework, or at least something that can be leveraged easily from easyblocks/easyconfigs?
            * `self.toolchain.allow_mpi_oversubscription()` to call in `sanity_check_step` of specific easyblocks?
            * support for using `sanity_check_allow_mpi_oversubscription = True` in easyconfigs?
      * *new software*
        * *(nothing major?)*
    * **easyconfigs**
      * *bug reports & fixes*
        * ...
      * *enhancements*
        * ...
      * changes
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * https://github.com/easybuilders/easybuild-easyconfigs/pull/14270
          Does MATLAB really need LD_LIBRARY_PATH?
      * *noteworthy software updates*
        * PyTorch 1.10.0 with `foss/2021a` + CUDA-11.3.1 ([PR #14233](https://github.com/easybuilders/easybuild-easyconfigs/pull/14233))
          * blocked by failing tests, which seem to be resolved now?


### Q&A

* PackagingCon in progress. Can be followed via YouTube livestreams.
* 