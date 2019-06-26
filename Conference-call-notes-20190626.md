(back to [[Conference calls]])

Notes on the **127th** EasyBuild conference call, Wednesday June 26th 2019 (17:00 - 18:00 CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent)


* Adam Huffman (Big Data Institute, Oxford)
* Damian Alvarez (Jülich Supercomputing Centre)
* Davide Vanzo (Vanderbilt University)
* Fotis Georgatos (SDSC, Switzerland)


#### Agenda

* update on next release (EasyBuild v3.9.3)
* update on progress towards to EasyBuild 4.0
* 2019b update of common toolchains
* Q&A


#### Next release (EasyBuild v3.9.3)

* ETA: 1st week of July
* mostly to get release out with software updates, minor bug fixes, etc.


#### Progress towards EasyBuild 4.0

* ETA: 
  * alpha early July?
  * final 4.0.0 release by end of August'19
* current status:
  * port to Python 3 is considered complete (no known issues), but more testing is needed
  * building OpenFOAM from scratch with `eb` running on top of `python3` works
* blockers
  * PR to warn about incorrectly named (non-single-letter) local variables in easyconfigs + enhanced --fix-deprecated-easyconfigs to rename `foo` to `local_foo`
  * changes to default configuration settings
    * cfr. https://github.com/easybuilders/easybuild-framework/issues/2927
    * `fixed-installdir-naming-scheme`
    * installdir as read-only? (https://github.com/easybuilders/easybuild-framework/issues/123)

#### 2019b update of common toolchains

* https://easybuild.readthedocs.io/en/latest/Common-toolchains.html
* foss/2019b
  * GCC 8.3 or 9.1 (+ latest binutils)? [was GCC 8.2]
  * OpenMPI 3.1.4 or 4.0.1? [was OpenMPI 3.1.3]
  * OpenBLAS 0.3.6 + ScaLAPACK 2.0.2 (latest) [was OpenBLAS 0.3.5 + patches]
  * FFTW 3.3.8 (latest, no updates)
* intel/2019b
  * GCC 8.3 or 9.1 + (latest binutils) as base [was GCC 8.2]
  * Intel compilers 2019 update 4 [was 2019 update 1]
  * **Intel MPI 2019 update 4 [was 2018 update 4**
  * Intel MKL 2019 update 4 [was 2019 update 1]


#### Q&A

* 