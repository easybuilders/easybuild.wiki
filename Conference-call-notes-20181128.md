(back to [[Conference calls]])

Notes on the **115th** EasyBuild conference call, Wednesday Nov 28th 2018 (17:00 - 18:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Damian Alvarez (JSC, Germany)
* Victor Holanda (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)  
* Fotis Georgatos (SDSC, Switzerland
* Alan O'Cais (JSC, Germany) 
* Bart Oldeman (ComputeCanada)
* Åke Sandgren (Umeå University, Sweden)


#### Agenda

* updates on upcoming EasyBuild v3.8.0
* deprecating of old toolchains: `ictce`, `goolf` + oldest `intel` toolchains
* Q&A

#### Outlook to EasyBuild v3.8.0

* ETA: *(unknown, but soonish)*
* framework
  * https://github.com/easybuilders/easybuild-framework/milestone/60
  * highlights:
      * support use of version ranges in --filter-deps
        * see https://github.com/easybuilders/easybuild-framework/pull/2357
      * support for --list-prs
        * see https://github.com/easybuilders/easybuild-framework/pull/2400
      * archiving of easyblocks in `reprod` dir
        * see https://github.com/easybuilders/easybuild-framework/pull/2653
      * fixing bug that could cause to silently overwrite an existing easyconfig when using `--try-*`
        * see https://github.com/easybuilders/easybuild-framework/pull/2635
      * deprecating of `ictce` toolchain
        * see https://github.com/easybuilders/easybuild-framework/pull/2667
      * various small bug fixes & enhancements
   * TODO
      * fix issue with easyconfig files saved in `reprod` dir
        * cfr. https://github.com/easybuilders/easybuild-framework/pull/2664
        * blocked because of warning that is printed when `--module-only` is used, requires more work
      * deprecating `goolf` toolchain (WIP by @boegel)
      * deprecating oldest versions of `intel` toolchain
      * support for `eb --new` + `--edit`, `--copy`, `--show`
        * https://github.com/easybuilders/easybuild-framework/pull/2665
* easyblocks
  * https://github.com/easybuilders/easybuild-easyblocks/milestone/52
  * highlights:
      * small fixes/enhancements to existing easyblocks
  * TODO:
      * (whatever is ready in time can be merged, no blockers)
* easyconfigs
  * https://github.com/easybuilders/easybuild-easyconfigs/milestone/55
  * highlights:
      * mostly software updates + handful of easyconfigs for new software
  * TODO:
      * support for LAMMPS?
        * https://github.com/easybuilders/easybuild-easyconfigs/pull/6917
        * can be cleaned up via a dedicated easyblock later
      * deprecating of easyconfigs for `ictce`, `goolf` and oldest `intel` toolchains

#### deprecating of old toolchains: `ictce`, `goolf` + oldest `intel` toolchains

* proper support for deprecating toolchains & easyconfigs is now in framework
  * see https://github.com/easybuilders/easybuild-framework/pull/2656
* done:
  * deprecating of `ictce` toolchain: https://github.com/easybuilders/easybuild-framework/pull/2667
* TODO:
  * deprecating of `goolf` toolchain (WIP by @boegel)
  * deprecating of oldest `intel` toolchain (< `2016a`)
  * deprecating of easyconfigs for `ictce`, `goolf` and oldest `intel` toolchains

#### Other

* EUM19: https://tiny.cc/eum19