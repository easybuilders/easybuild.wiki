(back to [[Conference calls]])

Notes on the **143st** EasyBuild conference call, Wednesday Mar 4th 2020 (16:00 - 17:00 CET)

#### Attendees

Alphabetical list of attendees (7):

* Miguel Dias Costa (Univ. of Singapore)
* Victor Holanda Rusu (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)
* Thekla Loizou (Cyprus Institute)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Alexander Strube (JSC, Germany)
* Caspar Van Leeuwen (SURFsara, Netherlands)


#### Agenda

* overview of recent changes, outlook to next release
* update on 2020a update for common toolchains
* Q&A

### Overview of recent changes

* next release ETA: sometime during the week of Mar 9-13
* probably v4.2.0 because of changes in framework

### 2020a common toolchains

* see project dashboard: https://github.com/orgs/easybuilders/projects/2
  see 2020a branch/project/milestone
* `foss/2020a`
  * [x] GCC 9.2.0 + binutils 2.32 *(maybe bump to GCC 9.3 if it's available soon?)*
  * [ ] OpenMPI 4.0.3 (soon, see https://github.com/open-mpi/ompi/milestone/52)
  * [x] OpenBLAS 0.3.8
  * [x] ScaLAPACK 2.1.0
  * [x] FFTW 3.3.8
* `intel/2020a`
  * [x] based on GCC 9.2.0 + binuutils 2.32 *(maybe GCC 9.3?)*
  * [x] iccifort 2020.0.166 (a.k.a. 2020 initial, v19.1)
  * [x] impi 2019.6.199
  * [x] imkl 2020.0.166
* merge sprint to kickstart 2020a generation of easyconfigs using temporary version of `foss/2020a` and `intel/2020a` (using release candidate for OpenMPI 4.0.3?)
  * to be planned (doodle), maybe 1st week of March?

### Q&A

* Caspar: working on PR for CLI option to print easyblock documentation
  * simple mode: configure/build/install
  * detailed mode, also step mode
* Mikael: planning to make CP2K easyblock aware of `--cuda-compute-capabilities` configuration option
  * Caspar: CP2K v7.0 seems to be migrating to a newer build procedure
  * Mikael: issues with getting tests to pass, avoiding incorrect results
* Miguel: PR for making `--new-pr` support easyblocks/framework mostly works
  * https://github.com/easybuilders/easybuild-framework/pull/3189
* Thekla: working on NAMD, some feedback later