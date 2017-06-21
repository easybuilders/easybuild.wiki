(back to [[Conference calls]])

Notes on the **79th** EasyBuild conference call, Wednesday June 21st 2017 (5pm - 6.pm CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Damian Alvarez (JSC, Germany)
* Fotis Georgatos (Illumina, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Alan O'Cais (JSC, Germany)
* Davide Vanzo (Vanderbilt University)

#### Agenda

* outlook to EasyBuild v3.3.0
* moving EasyBuild repositories to https://github.com/easybuilders organisation
* 2017b toolchains
* Q&A

#### Notes

##### EasyBuild v3.3.0

* overview of already merged changes:
  * framework: https://github.com/hpcugent/easybuild-framework/milestone/46?closed=1
  * easyblocks: https://github.com/hpcugent/easybuild-easyblocks/milestone/38?closed=1
  * https://github.com/hpcugent/easybuild-easyconfigs/milestone/41?closed=1
* ETA: this or next week (or the week after...)

##### Moving to https://github.com/easybuilders

* before or after summer holidays (July 14th for @boegel)?
  * Wed July 5th would be feasible, in hours before next conf call...
* impact should be minimal, cfr. https://help.github.com/articles/about-repository-transfers/
  * only http://hpcugent.github.io/easybuild/ affected, everything else redirects automagically?

##### More helping hands for reviewing/testing/merging contributions

* mainly for easyconfig PRs
* checklist: https://gist.github.com/boegel/315385ae425268cb75ec583f451da88b

##### 2017b toolchains

* `intel/2017b`
  * latest & greatest components:
    * GCC 7.1.0 (20170502) + binutils 2.28 (20170302)
    * Intel compilers 2017.4.196 (20170510)
    * Intel MPI 2017.3.196 (20170506)
    * Intel MKL 2017.3.196 (20170428)
  * TODO:
    * get confirmation from Intel about 2017.4.196 compilers on top of GCC 7.1
    * prepare PR (based on https://github.com/hpcugent/easybuild-easyconfigs/pull/4618)
    * test existing `intel/2017a` (& `intel/2016b`?) easyconfigs with proposed `intel/2017b`

* `foss/2017b`
  * latest & greatest components:
    * GCC 7.1.0 (20170502) + binutils 2.28 (20170302)
    * OpenMPI 2.1.1 (20170510)
    * OpenBLAS 0.2.19 (20160901) (quite old...)
    * FFTW 3.3.6(.pl2)
  * TODO
    * prepare PR
    * test existing `foss/2017a` (& `foss/2016b`?) easyconfigs with proposed `foss/2017b`

##### Other

* 