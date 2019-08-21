(back to [[Conference calls]])

Notes on the **130th** EasyBuild conference call, Wednesday Aug 21st 2019 (17:00 - 18:00 CEST)

#### Attendees

Alphabetical list of attendees (6):

* Victor Holanda (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent)
* Adam Huffman (Big Data Institute, Oxford)
* Åke Sandgren (Umeå University, Sweden)
* Davide Vanzo (Vanderbilt University, USA)
* Lars Viklund (Umeå University, Sweden)

#### Agenda

* update on 2019b toolchains
 - `foss/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8567
 - `intel/2019b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/8681
* outlook to next EasyBuild releases: v3.9.4 & v4.0.0
* Q&A

### 2019b toolchains

* only to be included EasyBuild v4.0.0
* R 3.6.0 with `foss/2019b` tested by @boegel
* `intel/2019b`: combine `icc` & `ifort` into a single `iccifort` (#8082)
  * `iccifort` should do the `module use`
  * also set `$EBROOTICC` & `$EBROOTIFORT` (+ versions)

#### Outlook to next EasyBuild releases

* EasyBuild v3.9.4
  * last 3.x release?
  * missing `pkg-config` dep PRs by Åke (#8787, ...)
* ETA: mid/end Aug'19

* merge `4.x` into `develop` branches (+ remove `4.x`)
  * impact on already open PRs, may fail in `develop` after merge
  * enhance `--merge-pr` to check Travis timestamp

* EasyBuild 4.0.0
  * https://github.com/easybuilders/easybuild/issues/447
  * (moving) pre-alpha "release" @ https://github.com/easybuilders/easybuild-easyconfigs/pull/8568
* local variable names
  * https://easybuild.readthedocs.io/en/4.x/Easyconfig-files-local-variables.html
* TODO:
  * custom easyblock for `OpenMPI`: https://github.com/easybuilders/easybuild-easyblocks/pull/1780
  * more testing with EasyBuild on top of Python 3...
  * clear overview of breaking changes


#### Q&A

* Victor: Julia
  * support for installing Julia libraries as dependencies?
    * see existing support for `RPackage`, `OctavePackage`, `PerlModule`
  * no Julia supported yet?
    * only easyconfig file for binary Julia in EasyBuild v3.9.4 (cfr. https://github.com/easybuilders/easybuild-easyconfigs/pull/8578)
* Davide: RELION PRs by Åke
  * stuck because of shell wrapper 'hack' in dependency, see https://github.com/easybuilders/easybuild-easyconfigs/pull/8045
    * MotionCor is now actually updated (support for more recent CUDA versions), thanks to Davide
  * see https://github.com/easybuilders/easybuild-easyconfigs/pull/8294
  * see also SCIPION PR (https://github.com/easybuilders/easybuild-easyconfigs/pull/6516)