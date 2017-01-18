(back to [[Conference calls]])

Notes on the **68th** EasyBuild conference call, Wednesday January 18th 2017 (5pm - 6pm CET)

#### Attendees

Alphabetical list of attendees (6):

* Fotis Georgatos (Illumina, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Francis Crick Institute, UK)
* Alan O'Cais (JSC, Germany)
* Robert Schmidt (OHRI, Canada)
* Davide Vanzo

#### Agenda

* RHEL 7.3 incompatible with intel/2016b installations
  * cfr. https://bugzilla.redhat.com/show_bug.cgi?id=1377895
* update on 2017a common toolchains
  * foss/2017a: https://github.com/hpcugent/easybuild-easyconfigs/pull/3968
  * intel/2017a: https://github.com/hpcugent/easybuild-easyconfigs/pull/3969
* update on EasyBuild v3.1.0
* Q&A

#### Notes

##### 2017a toolchains

* `foss/2017a` WIP PR: https://github.com/hpcugent/easybuild-easyconfigs/pull/3968
  * still on hold for OpenMPI 2.0.2...

* `intel/2017a` WIP PR: https://github.com/hpcugent/easybuild-easyconfigs/pull/3969
  * install Intel PSXE 2017.x as a whole rather than as individual components (`icc`,`ifort`,`impi`,`imkl`)
  * impact on hierarchical module naming schemes?
  * requires changes in framework w.r.t. `intel` toolchain definition, maybe also custom easyblock for `intel-psxe`

##### EasyBuild v3.1.0



##### Other
