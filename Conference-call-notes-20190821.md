(back to [[Conference calls]])

Notes on the **130th** EasyBuild conference call, Wednesday Aug 21st 2019 (17:00 - 18:00 CEST)

#### Attendees

Alphabetical list of attendees (2):

* Kenneth Hoste (HPC-UGent)
* Davide Vanzo (Vanderbilt University, USA)

#### Agenda

* update on 2019b toolchains
 - `foss/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8567
 - `intel/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8681
* outlook to next EasyBuild releases: v3.9.4 & v4.0.0
* Q&A

#### Outlook to next EasyBuild releases

* EasyBuild v3.9.4
  * last 3.x release?
* ETA: mid/end Aug'19

* EasyBuild 4.0.0
  * https://github.com/easybuilders/easybuild/issues/447
  * (moving) pre-alpha "release" @ https://github.com/easybuilders/easybuild-easyconfigs/pull/8568
* local variable names
  * https://easybuild.readthedocs.io/en/4.x/Easyconfig-files-local-variables.html
* TODO:
  * custom easyblock for `OpenMPI`: https://github.com/easybuilders/easybuild-easyblocks/pull/1780
  * more testing with EasyBuild on top of Python 3...

#### `2019b` update of common toolchains

* `foss/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8567
* `intel/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8681
   * Davide: drop `-GCC-*` from `versionsuffix` for? `iccifort`
     * also drop `-OpenBLAS-*` suffix for `ScaLAPACK`?
* note: `binutils` version dropped from `versionsuffix` in subtoolchain: `GCC/8.3.0` (rather than `GCC/8.3.0-2.32`)
* some further testing needed to vet these proposals...
* include in next EasyBuild 3.x, or only in EasyBuild 4.0 as incentive to make the jump?
  * EasyBuild 4.0 will not include any actual (major) *breaking* changes, so that shouldn't hold back sites from picking up on `2019b` toolchains


#### Q&A

* *(none)*