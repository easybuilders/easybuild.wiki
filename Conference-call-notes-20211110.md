(back to [[Conference calls]])

Notes on the **185th** EasyBuild conference call, Wednesday Nov 10th 2021 (16:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Bart Oldeman (ComputeCanada)

* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jorge Guerra (Universidad Polit écnica de Madrid, Spain)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Jurij Pečar (EMBL, Germany)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)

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
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
    * **easyblocks**
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * new easyblocks
         * ...
      * *changes*
        * *(none)*
    * **easyconfigs**
      * ~Over XXX easyconfig PRs merged since last conf call
      * *bug fixes*
        * add patch for GROMACS 2019.3 easyconfigs using CMake 3.15.3 to fix CPU detection ([PR #14212](https://github.com/easybuilders/easybuild-easyconfigs/pull/14212))
      * *enhancements*
        * ...
      * *new software*
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * failing GitHub tests in CI with recent `git` version ([issue #3873](https://github.com/easybuilders/easybuild-framework/issues/3873))
        *  FlexiBLAS module and toolchain use $EBROOTFLEXIBLAS/include and not $EBROOTFLEXIBLAS/include/flexiblas ([issue #3868](https://github.com/easybuilders/easybuild-framework/issues/3868))
      * *enhancements*
        * add initial/experimental support for installing extensions in parallel ([PR #3667](https://github.com/easybuilders/easybuild-framework/pull/3667))
          * opt-in via `--parallel-extensions-install --experimental`
          * two requirements for extensions:
            * must be able to determine list of required dependencies (via `required_deps` property method in easyblock)
            * must be able to start installation asynchronously via `run_async` + check for completion via `async_cmd_check`
          * works well with `R` easyconfigs: installation is several hours faster with enough cores available
          * known limitations:
            * doesn't work yet for `R-bundle-Bioconductor`, because all required dependencies must be listed in `exts_list`
            * skipping of installed extensions and sanity check for extensions is still done sequentially
        * detect download failure due to outdated certificate and print helpful warning? ([issue #3863](https://github.com/easybuilders/easybuild-framework/issues/3863))
      * *changes*
        * print the hook messages only for debug-mode ([PR #3843](https://github.com/easybuilders/easybuild-framework/pull/3843))
    * **easyblocks**
      * *reported bugs / bug fixes*
        * ...
      * *enhancements*
        * add support for installing R extensions in parallel ([PR #2408](https://github.com/easybuilders/easybuild-easyblocks/pull/2408))
        * detect problem with compiling CPU detection code in configure output in GROMACS easyblock ([PR #2609](https://github.com/easybuilders/easybuild-easyblocks/pull/2609))
        * add custom custom easyconfig parameter '`blas_libs`' in FlexiBLAS easyblock to specify backends ([PR #2605](https://github.com/easybuilders/easybuild-easyblocks/pull/2605))
          * `backends` would be a better name?
      * *changes*
        * don't use `--config=mkl` for TensorFlow 2.4+ ([PR #2583](https://github.com/easybuilders/easybuild-easyblocks/pull/2583))
          * cfr. reported performance problems for CPU-only TensorFlow installations ([issue #2577](https://github.com/easybuilders/easybuild-easyblocks/issues/2577)), which can worked around via `export OMP_NUM_THREADS=1`
          * also fixes other problem with TensorFlow `tf.matmul` that ends up using CPU backend for 32bit floats ([issue #14120](https://github.com/easybuilders/easybuild-easyconfigs/issues/14120))
          * TensorFlow 2.5.0 and 2.6.0 easyconfigs were tweaked to skip broken `mkl_fused_batch_norm_op_test` test (easyconfigs [PR #14151](https://github.com/easybuilders/easybuild-easyconfigs/pull/14151) + [PR #14153](https://github.com/easybuilders/easybuild-easyconfigs/pull/14153)); see also https://github.com/tensorflow/tensorflow/issues/52151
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
      * *noteworthy software updates*
        * ...


### Q&A

* ...