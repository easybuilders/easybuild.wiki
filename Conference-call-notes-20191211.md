(back to [[Conference calls]])

Notes on the **138th** EasyBuild conference call, Wednesday Dec 11th 2019 (17:00 - 18:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)
* Davide Vanzo (UT Southwestern)
* Fotis Georgatos (SDSC, Switzerland)
* Adam Huffman (Big Data Institute, Oxford)


#### Agenda

* update on recent developments
* installing CUDA software: picking list of CUDA compute capabilities
* Q&A

### Update on recent developments

* framework
  * merged PRs:
    * looser `import vsc` check: https://github.com/easybuilders/easybuild-framework/pull/3120
  * open PRs:
    * working towards better error reporting: https://github.com/easybuilders/easybuild-framework/pull/3118

* easyblocks:
  * merged PRs:
    * fixes for NCL easyblock: https://github.com/easybuilders/easybuild-easyblocks/pull/1862
    * CUDA fixes on POWER: https://github.com/easybuilders/easybuild-easyblocks/pull/1871 + https://github.com/easybuilders/easybuild-easyblocks/pull/1878
  * open PRs:
    * Python `configure` options: https://github.com/easybuilders/easybuild-easyblocks/pull/1876
    * Bazel fix on POWER: https://github.com/easybuilders/easybuild-easyblocks/pull/1875

* easyconfigs:
  * merged PRs (worth mentioning):
    * parallel build of CMake 3.15.3 + fix for POWER: https://github.com/easybuilders/easybuild-easyconfigs/pull/9469
    * CUDA 10.1 on POWER: https://github.com/easybuilders/easybuild-easyconfigs/pull/9442
    * GROMACS 2019.04: https://github.com/easybuilders/easybuild-easyconfigs/pull/9429
    * OpenFOAM (6 &) 7 with `foss/2019b`: https://github.com/easybuilders/easybuild-easyconfigs/pull/9390 + https://github.com/easybuilders/easybuild-easyconfigs/pull/9440
  * important open PRs:
    * add missing `wcwidth` extension for Python 2.7.{15,16}: https://github.com/easybuilders/easybuild-easyconfigs/pull/9479
    * POWER fixes:
      * Bazel (stick to Java/1.8): https://github.com/easybuilders/easybuild-easyconfigs/pull/9455
      * Java 1.8 missing OS deps: https://github.com/easybuilders/easybuild-easyconfigs/pull/9454

### Installing CUDA software

* see `CuCLARK` PR: https://github.com/easybuilders/easybuild-easyconfigs/pull/9482
* which CUDA compute capabilities should we set?
* do we need support in framework to deal with this (dedicated configuration option?)

* We're no longer specifying CUDA compute capabilities for TensorFlow, shouldn't we?

### Q&A

* 