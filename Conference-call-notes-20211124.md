(back to [[Conference calls]])

Notes on the **186th** EasyBuild conference call, Wednesday Nov 24th 2021 (09:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent)


* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Fotis Georgatos (EPFL, Switzerland)
* Terje Kvernes (University of Oslo, Norway)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden
* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Alexandre Strube (Jülich Supercomputing Centre, Germany)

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
        * only remove lock if it was created in the same EasyBuild session (not if it existed already) ([PR #3889](https://github.com/easybuilders/easybuild-framework/pull/3889))
      * *enhancements*
        * determine which extensions can be skipped in parallel (if `--parallel-extensions-install` is enabled) ([PR #3890](https://github.com/easybuilders/easybuild-framework/pull/3890))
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
      * ~100 easyconfig PRs merged since last conf call
      * *bug fixes*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * PyTorch 1.10.0 with `foss/2021a` + CUDA-11.3.1 ([PR #14233](https://github.com/easybuilders/easybuild-easyconfigs/pull/14233))
      * changes
        * ...
* to merge/fix/tackle soon
    * **framework**
      * *reported bugs / bug fixes*
        * TODO: fully fix regression w.r.t. using remote Git repository as easyconfigs archive ([issue #3892](https://github.com/easybuilders/easybuild-framework/issues/3892))
        * `builddir` not set correctly when `build_in_installdir = True` and running `--sanity-check-only` ([issue #3895](https://github.com/easybuilders/easybuild-framework/issues/3895))
      * *enhancements*
        * ...
    * **easyblocks**
      * *changes*
        * allow oversubscription of MPI ranks w.r.t. available cores in sanity check
          * see also [issue #13945](https://github.com/easybuilders/easybuild-easyconfigs/issues/13945): OpenMPI does not build on machine with six cores
          * allow oversubscription in OpenMPI MPI execution check ([PR #2611](https://github.com/easybuilders/easybuild-easyblocks/pull/2611))
            * see also [PR #2570](https://github.com/easybuilders/easybuild-easyblocks/pull/2570): prevent OpenMPI from failing on machines with less than 8 cores
          * skip motorBike tutorial case in OpenFOAM sanity check if available cores < 6 ([PR #2615](https://github.com/easybuilders/easybuild-easyblocks/pull/2615))
          * it would be better to have a central fix for this in framework, or at least something that can be leveraged easily from easyblocks/easyconfigs?
            * `self.toolchain.allow_mpi_oversubscription()` to call in `sanity_check_step` of specific easyblocks?
            * support for using `sanity_check_allow_mpi_oversubscription = True` in easyconfigs?
            * build option, configuration parameter?
    * **easyconfigs**
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * [PR #14270](https://github.com/easybuilders/easybuild-easyconfigs/pull/14270)
          Does MATLAB really need LD_LIBRARY_PATH?
      * *noteworthy software updates*
        * ...


### Q&A

* ...