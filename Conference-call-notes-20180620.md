(back to [[Conference calls]])

Notes on the **104th** EasyBuild conference call, Wednesday June 20th 2018 (5pm - 6pm CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Damian Alvarez (JSC, Germany)
* Adam Huffman (Big Data Institute, University of Oxford)
* Kenneth Hoste (HPC-UGent, Belgium)
* Victor Holanda (CSCS, Switzerland)
* Davide Vanzo (Vanderbilt University, US)
* Bart Oldeman (ComputeCanada)
* Fotis Georgatos (SDSC, Switzerland)

#### Agenda

* report on testing of proposed 2018b common toolchains
* outlook to next EasyBuild release (3.6.2)
* Q&A


#### Outlook to next EasyBuild release (3.6.2)

* framework: https://github.com/easybuilders/easybuild-framework/milestone/57
* easyblocks: https://github.com/easybuilders/easybuild-easyblocks/milestone/49
* easyconfigs: https://github.com/easybuilders/easybuild-easyconfigs/milestone/52


#### Report on testing of proposed 2018b common toolchains

* `foss/2018b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/6424
* `intel/2018b` proposal: https://github.com/easybuilders/easybuild-easyconfigs/pull/6409
* resolved problems:
  * segfault in `hwloc`, cfr. https://github.com/easybuilders/easybuild-easyconfigs/pull/6461
    * fixed by disabling `-ftree-vectorize` for `hwloc`
  * patch for bug in binutils 2.30, cfr. https://github.com/easybuilders/easybuild-easyconfigs/pull/6463
    * ran into this when building PLUMED with `intel/2018b`, which uses an obscure linker option
* rebuild of all `2018a` easyconfigs (without version updates):
  * 140 installed modules for intel/2018b
  * 136 modules for foss/2018b
  * 94 modules for GCCcore/7.3.0
  * only ran into issues with `hwloc` (when building `FFTW` on Skylake) and `PLUMED`, see above
  * everything else built fine without issues...
* proposed `2018b` common toolchain updates can be considered good to lock down?
  * what about OpenBLAS 0.3.1? cfr. https://github.com/xianyi/OpenBLAS/issues/1576
* PRs have been opened for updated versions of:
  * X11 (20180604)
  * Perl (5.26.2)
  * Python (2.7.15 & 3.7.0 (WIP rc1))
  * Mesa (18.1.1)
  * coming up: R (3.5.0)
  * cfr. https://github.com/easybuilders/easybuild-easyconfigs/labels/2018b


#### Q&A

* 