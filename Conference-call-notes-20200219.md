(back to [[Conference calls]])

Notes on the **142nd** EasyBuild conference call, Wednesday Feb 19th 2020 (10:00 - 11:00 CET)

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

* next release ETA: 1st week of March
* v4.1.2 or v4.2.0, not clear yet...
* project for next release: https://github.com/orgs/easybuilders/projects/1
  * helps to keep overview of "important" things that should definitely go in for next releases
  * bug fixes, major enhancements, etc.
* significant recent changes:
  * framework (https://github.com/easybuilders/easybuild-framework/milestone/75?closed=1)
    * significantly speed up -D/--dry-run by avoiding useless 'module show' ([#3203](https://github.com/easybuilders/easybuild-framework/pull/3203))
    * make bootstrap script work with Python 3 ([#3186](https://github.com/easybuilders/easybuild-framework/pull/3186))
    * also update $CMAKE_PREFIX_PATH and $CMAKE_LIBRARY_PATH in generated module file ([#3176](https://github.com/easybuilders/easybuild-framework/pull/3176))
  * easyblocks (https://github.com/easybuilders/easybuild-easyblocks/milestone/64?closed=1)
    * catch OpenBLAS test failures ([#1952](https://github.com/easybuilders/easybuild-easyblocks/pull/1952))
    * don't update $LIBRARY_PATH for iccifort installation ([#1904](https://github.com/easybuilders/easybuild-easyblocks/pull/1904))
      * not required since `icc` & `ifort` know how to find their own libraries
    * custom easyblock for installing CMake ([#1936](https://github.com/easybuilders/easybuild-easyblocks/pull/1936))
    * new software-specific easyblocks: [ELSI (#1883)](https://github.com/easybuilders/easybuild-easyblocks/pull/1883), [BerkeleyyGW](https://github.com/easybuilders/easybuild-easyblocks/pull/1951)
  * easyconfigs (https://github.com/easybuilders/easybuild-easyconfigs/milestone/67?closed=1)
    * don't overwrite configopts in BLAST+ easyconfigs, append to it ([#9875](https://github.com/easybuilders/easybuild-easyconfigs/pull/9875))
    * fixed checksums for various R packages ([#9789](https://github.com/easybuilders/easybuild-easyconfigs/pull/9789)) (and again for LaplacesDemon ([#9879](https://github.com/easybuilders/easybuild-easyconfigs/pull/9879)))
      * downgrade error to warning?
    * OpenBLAS 0.3.8 easyconfig ([#9852](https://github.com/easybuilders/easybuild-easyconfigs/pull/9852)) + patch to fix issue on Skylake ([#9867](https://github.com/easybuilders/easybuild-easyconfigs/pull/9867))
    * GROMACS 2020 with [foss/2019b](https://github.com/easybuilders/easybuild-easyconfigs/pull/9670) and [fosscuda/2019b](https://github.com/easybuilders/easybuild-easyconfigs/pull/9677)
    * new software: [units](https://github.com/easybuilders/easybuild-easyconfigs/pull/9682), [dtcwt](https://github.com/easybuilders/easybuild-easyconfigs/pull/9695), [JupyterLab](https://github.com/easybuilders/easybuild-easyconfigs/pull/9746), [SECAPR](https://github.com/easybuilders/easybuild-easyconfigs/pull/9721), [MedPy](https://github.com/easybuilders/easybuild-easyconfigs/pull/9748), [autopep8](https://github.com/easybuilders/easybuild-easyconfigs/pull/9626), [pycodestyle](https://github.com/easybuilders/easybuild-easyconfigs/pull/9626), [stpipeline](https://github.com/easybuilders/easybuild-easyconfigs/pull/9736), [python-weka-wrapper3](https://github.com/easybuilders/easybuild-easyconfigs/pull/9704), [inferCNV](https://github.com/easybuilders/easybuild-easyconfigs/pull/9686), [spatialreg](https://github.com/easybuilders/easybuild-easyconfigs/pull/9767), [scikit-build](https://github.com/easybuilders/easybuild-easyconfigs/pull/9762), [medaka](https://github.com/easybuilders/easybuild-easyconfigs/pull/9705), [GenomeTools](https://github.com/easybuilders/easybuild-easyconfigs/pull/9797), [gsport](https://github.com/easybuilders/easybuild-easyconfigs/pull/9821), [BUStools](https://github.com/easybuilders/easybuild-easyconfigs/pull/9838), [SLATEC](https://github.com/easybuilders/easybuild-easyconfigs/pull/7529), [ntEdit](https://github.com/easybuilders/easybuild-easyconfigs/pull/9836), [ntHits](https://github.com/easybuilders/easybuild-easyconfigs/pull/9833), [Groovy](https://github.com/easybuilders/easybuild-easyconfigs/pull/9809), [Monocle](https://github.com/easybuilders/easybuild-easyconfigs/pull/9825), [rclone](https://github.com/easybuilders/easybuild-easyconfigs/pull/7934), [aNCI](https://github.com/easybuilders/easybuild-easyconfigs/pull/9885), [Red](https://github.com/easybuilders/easybuild-easyconfigs/pull/9856), [scVelo](https://github.com/easybuilders/easybuild-easyconfigs/pull/9805)
* TODO:
  * framework
    * Alan's PR for `--try-update-deps` ([#2599)](https://github.com/easybuilders/easybuild-framework/pull/2599))
    * Victor's PR for better integration with Cray PE ([#3174](https://github.com/easybuilders/easybuild-framework/pull/3174))
  * easyblocks
    * custom easyblock for LAMMPS ([#1964](https://github.com/easybuilders/easybuild-easyblocks/pull/1964))
    * update config.guess for building R packages ([#1949](https://github.com/easybuilders/easybuild-easyblocks/pull/1949))
    * custom easyblock for Mesa (to make build arch-aware) ([#1892](https://github.com/easybuilders/easybuild-easyblocks/pull/1892))
  * easyconfigs
    * check for redefined easyconfig parameters in easyconfig tests ([#9876](https://github.com/easybuilders/easybuild-easyconfigs/pull/9876))


### 2020a common toolchains

* see project dashboard: https://github.com/orgs/easybuilders/projects/2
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