(back to [[Conference calls]])

Notes on the EasyBuild conference call dedicated to discussing installation issues with the 2016 versions of the Intel tools, Wednesday December 3rd 2015 (10am - 11am CEST)

#### Attendees

Alphabetical list of attendees (7):

* Damian Alvarez Mallon (JSC, Germany)
* Fotis Georgatos (freelancer)
* Kenneth Hoste (HPC-UGent, Belgium)
* Lumír Jasiok (IIT4Innovations, Czech Republic)
* Luca Marcella (CSCS, Switzerland)
* Alan O'Cais (JSC, Germany)
* Ward Poelmans (HPC-UGent, Belgium)


#### Agenda

* discussing the issues related to supporting the 2016 versions of the Intel compilers/libraries

#### Notes

##### Known issues

* changed layout of install directories: https://software.intel.com/en-us/articles/new-directory-layout-for-intel-parallel-studio-xe-2016
* 'fat' installations of icc/ifort: also include TBB, MKL, ... by default
* broken versioning scheme
* incompatibility of Intel 2016.0.109 (and earlier) with GCC 5.x (https://github.com/hpcugent/easybuild-easyconfigs/issues/2100)

##### WIP

* overview issue: https://github.com/hpcugent/easybuild-easyblocks/issues/751
* wrapper PR by Ward (@wpoely86) to fix support for Intel 2016: https://github.com/hpcugent/easybuild-easyblocks/pull/756
  * combination of:
    * update of `icc` easyblock: https://github.com/hpcugent/easybuild-easyblocks/pull/691 (@DirkDeDraak)
    * update for `imkl` 11.3.1: https://github.com/hpcugent/easybuild-easyblocks/pull/745 (Lumír, a.k.a. @jas02)
* easyconfigs for new versions of `intel` toolchain:
  * with 2016.0.109 compilers: https://github.com/hpcugent/easybuild-easyconfigs/pull/1973 (@DirkDeDraak)
  * with 2016.1.150 compilers: https://github.com/hpcugent/easybuild-easyconfigs/pull/2148 (Lumír, a.k.a. @jas02)
