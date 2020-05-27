(back to [[Conference calls]])

Notes on the **148th** EasyBuild conference call, Wednesday May 27th 2020 (15:00 UTC - 17:00 CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)


* Åke Sandgren (Umeå University, Sweden)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Henrik Nagel (NTNU, Norway)
* Alexandre Strube (JSC, Germany)
* Alan O'Cais (JSC, Germany)
* Lars Viklund (Umeå University, Sweden)
* Thekla Loizou (Cyprus Institute)
* Adam Huffman (Big Data Institute, Oxford, UK)

#### Agenda

* recent developments
* EasyBuild tutorial
* policy on Conda (package) contributions (Mikael)
    e.g. https://github.com/easybuilders/easybuild-easyconfigs/pull/9778
* OpenMPI/UCX/PMIx presentation on Wed June 24th (5pm CEST)
* Q&A

### Recent developments

* EasyBuild v4.2.1 was released last week (May 27th)
  * merged shortly before release:
    * framework
      * fix for Java wrappers in HMNS ([PR #](https://github.com/easybuilders/easybuild-framework/pull/3337))
      * style cleanup in `easybuild.tools` ([PR #3282](https://github.com/easybuilders/easybuild-framework/pull/3282))
      * support for copying tweaked easyconfig with `--copy-ec` ([PR #3332](https://github.com/easybuilders/easybuild-framework/pull/3332))
    * easyblocks
      * let CMakeMake remove 'easybuild_obj' build directory if it already exists ([PR #2032](https://github.com/easybuilders/easybuild-easyblocks/pull/2032))
      * rewrite GROMACS easyblock to build all four variations in the same build ([PR #1991](https://github.com/easybuilders/easybuild-easyblocks/pull/1991))
      * update config.guess for all R packages ([PR #1949](https://github.com/easybuilders/easybuild-easyblocks/pull/1949))
      * fix for `--module-only` for GCC ([PR #2059](https://github.com/easybuilders/easybuild-easyblocks/pull/2059))
    * easyconfigs
      * *(nothing shocking)*

* recent changes
    * framework
      * fix for broken Singularity container recipes ([PR #3347](https://github.com/easybuilders/easybuild-framework/pull/3347))
      * `develop` was broken for a couple of hours due to changes in [PR #3344](https://github.com/easybuilders/easybuild-framework/pull/3344), fixed in [PR #3345](https://github.com/easybuilders/easybuild-framework/pull/3345)
        * slipped through due to incomplete test coverage
    * easyblocks
      * new easyblock for LLVM ([PR #2065](https://github.com/easybuilders/easybuild-easyblocks/pull/2065))
    * easyconfigs
      * avoid MPI_Init on 'import h5py' ([PR #10687](https://github.com/easybuilders/easybuild-easyconfigs/pull/10687))

### EasyBuild tutorial

* date set: Tue June 23rd 2020 (afternoon)
* half-day tutorial (remote)
  * pretty much what was accepted for ISC'20 (postponed to ISC'21)
* tutorial is being prepared at https://github.com/boegel/easybuild-tutorial
  * preview at https://boegel.github.io/easybuild-tutorial
    * current state: only introduction part is really done
  * plan is to move this to `easybuilders` GitHub org later
  * also integrate it with EasyBuild documentation
* incl. hands-on exercises
  * installation & configuration of EasyBuild
  * basic usage of `eb` CLI
  * writing easyconfigs for prepared toy software packages:
    * library (`ConfigureMake`)
    * C++ app (`CMakeMake`), which depends on the library
    * Python package (stand-alone + as extension)
* controlled tutorial environment:
  * Docker (& Singularity?) container with CentOS 7 + foss/2020a + Python 3 software stack pre-installed
  * VMs on AWS for tutorial attendees (just to run Docker container)

### Policy on Conda package contributions

* question by Mikael
* example PR: https://github.com/easybuilders/easybuild-easyconfigs/pull/9778

### OpenMPI/UCX/PMIx presentation

* date set: Wed June 24th 2020 (5pm CEST)
  * replaces EasyBuild conf call
* remote presentation (via WebEx), recorded (will be uploaded to YouTube)
* presenters: Jeff Squyres (Cisco, Open MPI) & Ralph Castain (PMIx)
* topics: OpenMPI (MCA, MTL, ...) & related libraries (UCX, PMI, PMIx, PSM, PSM2, verbs, libfabric/OFI), integration with Slurm, CUDA, etc.
  * suggestions for specific topics welcome!

### Q&A

* 