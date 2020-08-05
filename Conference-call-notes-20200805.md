(back to [[Conference calls]])

Notes on the **153rd** EasyBuild conference call, Wednesday August 5th 2020 (08:00 UTC - 10:00 CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Simon Branford (Univ. of Birmingham, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Lev Lafayette
* Alan O'Cais (Jülich Supercomputing Centre, Germany)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)


* Alexandre Strube (JSC, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Leo Rojas (University of Sussex, UK)

#### Agenda

* recent developments to be included in next EasyBuild release
* 2020b update for common toolchains
* compiler toolchain for AMD Rome systems
* Q&A

### Recent developments

* next release will most likely be v4.2.3
* ETA: end of August
* recent changes
    * framework
      * *(nothing significant)*
    * easyblocks
      * TensorFlow easyblock:
        * fix issue with NCCL versions including revision in version ([PR #2085](https://github.com/easybuilders/easybuild-easyblocks/pull/2085))
        * also set $GCC_HOST_COMPILER_PREFIX to specify binutils location ([PR #2110](https://github.com/easybuilders/easybuild-easyblocks/pull/2110))
          * allows dropping the `TensorFlow-*_remove_usrbin_from_linker_bin_path_flag.patch` patches from TensorFlow easyconfigs
      * minor fixes/updates for CUDA ([PR #2097](https://github.com/easybuilders/easybuild-easyblocks/pull/2097)), ELPA ([PR #2107](https://github.com/easybuilders/easybuild-easyblocks/pull/2107)), MotionCor2 ([PR #2100](https://github.com/easybuilders/easybuild-easyblocks/pull/2100)), netcdf4-python ([PR #2106](https://github.com/easybuilders/easybuild-easyblocks/pull/2106)), SLEPc ([PR #2101](https://github.com/easybuilders/easybuild-easyblocks/pull/2101))
    * easyconfigs
      * stop testing easyconfig PRs with Travis, only use GitHub Actions from now on ([PR #11055](https://github.com/easybuilders/easybuild-easyconfigs/pull/11055))
      * fixes for failing installations on CentOS 8:
        * add missing Python dependency to PETSc 3.12.x easyconfigs ([PR #10908](https://github.com/easybuilders/easybuild-easyconfigs/pull/10908))
        * add patch to FFTW 3.3.8 to avoid use of `-no-gcc` compiler option ([PR #11050](https://github.com/easybuilders/easybuild-easyconfigs/pull/11050)): 
        * add missing Python build dep to recent ELPA easyconfigs ([PR #11011](https://github.com/easybuilders/easybuild-easyconfigs/pull/11011))
       * move intervaltree and sortedcontainers to main Python easyconfigs ([PR #10969](https://github.com/easybuilders/easybuild-easyconfigs/pull/10969), [PR #10970](https://github.com/easybuilders/easybuild-easyconfigs/pull/10970))
       * NAMD ([PR #10971](https://github.com/easybuilders/easybuild-easyconfigs/pull/10971)), OpenFOAM 8 ([PR #11022](https://github.com/easybuilders/easybuild-easyconfigs/pull/11022))

* to merge soon:
    * framework
      * add templates for CUDA compute capabilities ([PR #3382](https://github.com/easybuilders/easybuild-framework/pull/3382))
      * escape backslashes in `quote_py_str()` ([PR #3386](https://github.com/easybuilders/easybuild-framework/pull/3386))
      * use one argument 'module swap' statements in Tcl modulefiles (required by Modules 4.2.3+) ([PR #3397](https://github.com/easybuilders/easybuild-framework/pull/3397))
      * `gcccudacore` toolchain ([PR #3385](https://github.com/easybuilders/easybuild-framework/pull/3385))
    * easyblocks
      * updates/fixes to Tinker easyblock ([PR #2102](https://github.com/easybuilders/easybuild-easyblocks/pull/2102))
      * add missing 'lib' symlink in tbb installation ([PR #2103](https://github.com/easybuilders/easybuild-easyblocks/pull/2103))
      * custom easyblock for `PyTorch` ([PR #2104](https://github.com/easybuilders/easybuild-easyblocks/pull/2104))
      * handle GNUInstallDirs `/opt` special case in CMakeMake easyblock ([PR #2105](https://github.com/easybuilders/easybuild-easyblocks/pull/2105))
      * update `Python` easyblock to take into account pip & setuptools that a included with Python 3.4+ ([PR #2108](https://github.com/easybuilders/easybuild-easyblocks/pull/2108))
    * easyconfigs
      * TensorFlow 2.3.0 w/ fosscuda/2019b ([PR #11040](https://github.com/easybuilders/easybuild-easyconfigs/pull/11040))
      * GCC 10.2 + binutils 2.35 ([PR #11056](https://github.com/easybuilders/easybuild-easyconfigs/pull/11056))
      * CUDA 11.0.2 & related easyconfigs ([PR #10935](https://github.com/easybuilders/easybuild-easyconfigs/pull/10935))

### 2020b update of common toolchains

* GCC 10.2 is available now (see [PR #10935](https://github.com/easybuilders/easybuild-easyconfigs/pull/10935), combined with binutils 2.35)
  * base for foss/2020b and intel/2020b toolchains?
* `foss`:
  * OpenMPI 4.1.0 (RC is available, final release soon)
  * OpenBLAS 0.3.10 (updated from 0.3.9 in 2020a)
  * FFTW 3.3.8 (no updates)
* `intel`:
  * compilers: 2020 update 2
  * MPI: 2019 update 8
  * MKL: 2020 update 2
  * is GCC 10.x supported officially as base compiler?

### Compiler toolchain for AMD Rome systems

* good experiences with recent `foss` toolchains by several people (Adam, Miguel)
* `intel` also works, but only `intel/2019b` gives good performance (AVX2 in MKL)
  * requires `export MKL_DEBUG_CPU_TYPE=5` to get good performance (use of AVX2)
  * Miguel: `export MKL_CBWR=COMPATIBLE` is also required with MKL >= 2019 to avoid failing tests with some software
  * defining `$MKL_DEBUG_CPU_TYPE` no longer works in `intel/2020a` (MKL uses only AVX, no AVX2)
* Miguel has looked into AMD forks of BLIS and FFTW, little gain over standard OpenBLAS and FFTW in `foss`

### Q&A

* 