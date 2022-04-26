(back to [[Conference calls]])

Notes on the **196th** EasyBuild conference call, Wednesday 27 April 2022 (08:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)

* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Sebastien Moretti (SIB, Switzerland)
* Jurij Pečar (EMBL, Germany
* Jörg Saßmannshausen (Imperial College London, UK)
* Åke Sandgren (Umeå University, Sweden)


#### Agenda

* overview of recent developments
* 2022a update of common toolchains
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.5.4 (31 March 2022)
  * ETA next release: mid May 2022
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
      * *updates*
        *  ...
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * over XXX easyconfig PRs merged since last conf call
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
        * ...
      * *changes*
        * ...
    * **easyblocks**
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
      * enhancements
        * enhance Clang easyblock to add support for building with AMDGPU offload ([PR #2684](https://github.com/easybuilders/easybuild-easyblocks/pull/2684))
      * *updates*
        * ...
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * bug fixes
        * ...
      * enhancements
        * ...
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * MPItrampoline-based toolchain (WIP) ([PR #14607](https://github.com/easybuilders/easybuild-easyconfigs/pull/14607))
        * VisIt ([PR #15109](https://github.com/easybuilders/easybuild-easyconfigs/pull/15109))
      * *noteworthy software updates*
        * RoseTTAFold v1.0.0 ([PR #13795](https://github.com/easybuilders/easybuild-easyconfigs/pull/13795))
        * TensorFlow v2.7.1 (WIP) ([PR #14990](https://github.com/easybuilders/easybuild-easyconfigs/pull/14990))
          * failing tests are for new features of TensorFlow
          * ignore these failing tests for now, report upstream
        * hipSYCL v0.9.2 ([PR #15074](https://github.com/easybuilders/easybuild-easyconfigs/pull/15074))
        * Qt6 ([PR #15096](https://github.com/easybuilders/easybuild-easyconfigs/pull/15096))
        * AlphaFold v2.2.0 ([PR #15129](https://github.com/easybuilders/easybuild-easyconfigs/pull/15129))
          * failing `jax` tests on A100?
        * PyTorch v1.11.0 ([PR #15137](https://github.com/easybuilders/easybuild-easyconfigs/pull/15137))
        * CP2K v9.1 with `foss/2021a` ([PR #15146](https://github.com/easybuilders/easybuild-easyconfigs/pull/15146)) and `intel/2021a` ([PR #15147](https://github.com/easybuilders/easybuild-easyconfigs/pull/15147))
      * changes
        * ...

### 2022a update of common toolchain

* GCC 10.3 as base (see [PR #15311](https://github.com/easybuilders/easybuild-easyconfigs/pull/15311))
* `foss/2022a`:
  * ...
* `intel/2022a`:
  * ...
### Q&A

* ...