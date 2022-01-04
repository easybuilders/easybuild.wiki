(back to [[Conference calls]])

Notes on the **188th** EasyBuild conference call, Wednesday 5 Jan 2022 (09:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)

* Simon Branford (Univ. of Birmingham, UK)
* Bob Dröge (Univ. of Groningen, Netherlands)
* Fotis Georgatos (EPFL, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden) 
* Jurij Pečar (EMBL, Germany)
* Åke Sandgren (Umeå University, Sweden)
* Alexandre Strube (Jülich Supercomputer Centre, Germany)


#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.5.1 (Dec 13th 2021)
  * ETA next release: mid Jan'21 ?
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
      * *changes*
        * ...
    * **easyconfigs**
      * over 100 easyconfig PRs merged since last conf call!
      * *bug fixes*
        * ...
      * *enhancements*
        * ...      
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * ...
      * *enhancements*
        * allow oversubscription in sanity check for OpenMPI-based toolchains ([PR #3909](https://github.com/easybuilders/easybuild-framework/pull/3909))
          * see also [easyblocks PR #2615](https://github.com/easybuilders/easybuild-easyblocks/pull/2615) (allow oversubscription in OpenFOAM sanity check)
    * **easyblocks**
      * bug fixes
        * set `wm_*` class variable in OpenFOAM easyblock when using `--sanity-check-only` ([PR #2616](https://github.com/easybuilders/easybuild-easyblocks/pull/2616))
      * enhancements
        * add option to control MKL-DNN in jaxlib ([PR #2619](https://github.com/easybuilders/easybuild-easyblocks/pull/2619))
        * add CUDA support in SuiteSparse easyblock ([PR #2627](https://github.com/easybuilders/easybuild-easyblocks/pull/2627))
      * *changes*
        * allow oversubscription in OpenMPI sanity check ([PR #2611](https://github.com/easybuilders/easybuild-easyblocks/pull/2611))
      * new software
        * add custom easyblock for Clang-AOMP ([PR #2617](https://github.com/easybuilders/easybuild-easyblocks/pull/2617))
          * required for dependencies of HIP/ROCm 4.5.0 (see [PR #14339](https://github.com/easybuilders/easybuild-easyconfigs/pull/14339) and [PR #14355](https://github.com/easybuilders/easybuild-easyconfigs/pull/14355))
    * **easyconfigs**
      * bug fixes
        * pass tests on `A*` GPUs by setting '`NVIDIA_TF32_OVERRIDE=0`' in jax 0.2.19 ([PR #14502](https://github.com/easybuilders/easybuild-easyconfigs/pull/14502))
        * don't add bin subdir to $PATH in ReFrame easyconfigs ([PR #14415](https://github.com/easybuilders/easybuild-easyconfigs/pull/14415))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * HIP ([PR #14339](https://github.com/easybuilders/easybuild-easyconfigs/pull/14339))
        * ROCm ([PR #14355](https://github.com/easybuilders/easybuild-easyconfigs/pull/14355)
      * *noteworthy software updates*
        * AlphaFold v2.1.1 with `foss/2021a` ([PR #14500](https://github.com/easybuilders/easybuild-easyconfigs/pull/14500))
      * changes
        * consolidate easyconfigs for grace/Grace ([PR #14493](https://github.com/easybuilders/easybuild-easyconfigs/pull/14493))

### Q&A

* ...