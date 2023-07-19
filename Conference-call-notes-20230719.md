(back to [[Conference calls]])

Notes on the **225th** EasyBuild conference call, Wednesday 19 July 2023 (08:00 UTC)

#### Attendees

List of attendees (15):

* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* John Dey (Fred Hutch, Seattle, US
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Thomas Hayward-Schneider (Max Planck Institute for Plasma Physics (IPP))
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Kurt Lust (UAntwerpen, Belgium + LUMI User Support Team)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jörg Saßmannshausen (Imperial College London, UK)
* Alexandre Strube (JSC, Germany
* Davide Vanzo (Microsoft)

#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* EasyBuild v4.8.0 is released!
    * 2023a toolchains are here
    * new PerlBundle and Cargo easyblocks
    * many fixes
* progress on EasyBuild 5.0
    * see updates in https://github.com/easybuilders/easybuild/wiki/EasyBuild-5.0-working-group
* recent changes
    * **docs** *(merged PRs)*
        * ...
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * remove support for 32-bit targets ([PR #4272](https://github.com/easybuilders/easybuild-framework/pull/4272))
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * use checkMCR.sh to determine if we have the correct MCR for FreeSurfer ([PR #2962](https://github.com/easybuilders/easybuild-easyblocks/pull/2962))
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new easyblocks
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyconfigs** *(merged PRs)*
      * ***over 30** easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * ...
      * *(noteworthy) new software*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Anew
        * HOOMD-blue v4.0.1 ([PR #18218](https://github.com/easybuilders/easybuild-easyconfigs/pull/18218))
        * segment-anything v1.0 ([PR #18290](https://github.com/easybuilders/easybuild-easyconfigs/pull/18290))
        * HDF-EOS2 v3.0 ([PR #18297] https://github.com/easybuilders/easybuild-easyconfigs/pull/18297))
      * *noteworthy software updates*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Aupdate+
        * Horovod w/ TensorFlow ([PR #18265](https://github.com/easybuilders/easybuild-easyconfigs/pull/18265))
        * Horovod w/ PyTorch ([PR #18266](https://github.com/easybuilders/easybuild-easyconfigs/pull/18266))
        * Z3 w/ Python bindings ([PR #18284](https://github.com/easybuilders/easybuild-easyconfigs/pull/18284))
      * changes
        * allow multiply dependency variants of ncbi-vdb for SRA-Toolkit per easyconfigs generation, as long as versions match ([PR #18098](https://github.com/easybuilders/easybuild-easyconfigs/pull/18098))
        * use custom easyblock for Rust 1.65.0 ([PR #18174](https://github.com/easybuilders/easybuild-easyconfigs/pull/18174))
        * bump OpenSSL 1.1 wrapper fallback to 1.1.1u ([PR #18188](https://github.com/easybuilders/easybuild-easyconfigs/pull/18188))
        * use patch to make ncbi-vdb 2.11.2 compatible with HDF5 1.12.2 ([PR #18236](https://github.com/easybuilders/easybuild-easyconfigs/pull/18236))
    * **docs** *(open PRs + issues)*
        * project board to perform yearly review cycle of all documentation pages: https://github.com/orgs/easybuilders/projects/17/views/1
        * ...
    * **framework** *(open PRs + issues)*
      * *reported bugs / bug fixes*
        * re-initializing easyblocks modifies easyconfig input parameter ([issue #4289](https://github.com/easybuilders/easybuild-framework/issues/4289))
        * nested temporary directories for easystack items ([issue #4291](https://github.com/easybuilders/easybuild-framework/issues/4291))
      * *enhancements*
        * suggest default title in `--review-pr` ([PR #4287](https://github.com/easybuilders/easybuild-framework/pull/4287))
      * *changes*
        * ...
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * initial implementation of `run` function (WIP) ([PR #4284](https://github.com/easybuilders/easybuild-framework/pull/4284), see also [issue #4252](https://github.com/easybuilders/easybuild-framework/issues/4252))
        * small PRs to clean up deprecated stuff:
            * remove support for 32-bit targets ([PR #4272](https://github.com/easybuilders/easybuild-framework/pull/4272))
            * remove deprecated `desc` option for `simple_option` ([PR #4273](https://github.com/easybuilders/easybuild-framework/pull/4273))
            * remove deprecated `Toolchain.add_dependencies` ([PR #4274](https://github.com/easybuilders/easybuild-framework/pull/4274))
            * remove deprecated functionality from `filetools` ([PR #4275](https://github.com/easybuilders/easybuild-framework/pull/4275))
            * remove deprecated `log_error` option from `which` command ([PR #4276](https://github.com/easybuilders/easybuild-framework/pull/4276))
            * remove deprecated `skip_lower` option from `template_constant_dict` ([PR #4277](https://github.com/easybuilders/easybuild-framework/pull/4277))
            * removed deprecated `mod_exists_regex_template` to exist ([PR #4279](https://github.com/easybuilders/easybuild-framework/pull/4279))
            * remove deprecated options from `easyconfig.py` ([PR #4278](https://github.com/easybuilders/easybuild-framework/pull/4278))
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * fixes issue in sympy test step when tmpdir is a symlink ([PR #2949](https://github.com/easybuilders/easybuild-easyblocks/pull/2949))
            * awaiting test report to confirm the fix + accompanying PR for `sympy` easyconfigs to make them use the new custom easyblock
        * disable disk space check in STAR-CCM+ installer ([PR #2956](https://github.com/easybuilders/easybuild-easyblocks/pull/2956))
      * enhancements
        * improve cpu-arch optimization settings for OpenCV ([PR #2954](https://github.com/easybuilders/easybuild-easyblocks/pull/2954))
      * *updates*
        * update MXNet easyblock + don't try to install R extension by default ([PR #2955](https://github.com/easybuilders/easybuild-easyblocks/pull/2955))
      * new easyblocks
        * ...
      * *changes*
        * drop unnecessary CUDA stub libraries from `$LIBRARY_PATH` ([PR #2793](https://github.com/easybuilders/easybuild-easyblocks/pull/2793))
    * **easyconfigs** *(open PRs + issues)*
      * **still over 800 open easyconfig PRs...**
      * bug fixes/reports
        * ...
      * enhancements
        * improve check for multi-variant dependencies per generation of easyconfigs ([PR #12687](https://github.com/easybuilders/easybuild-easyconfigs/pull/12687))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * PyTorch 1.13.1 ([PR #17155](https://github.com/easybuilders/easybuild-easyconfigs/pull/17155) + [PR #17156](https://github.com/easybuilders/easybuild-easyconfigs/pull/17156))
            * Are these good to go?
                * Probably just missing some patches that were added recently in existing PyTorch easyconfigs
            * Is anyone working on PyTorch 2.x?
                * Simon has briefly looked into this
                * CPU version is pretty much a copy of PyTorch 1.13.1
                * GPU distributed tests were failing, related to NCCL
                    * BEAR is currently falling back to binary wheel for PyTorch 2.0
      * changes
        * ...

### 2023a update of common toolchains

* `foss/2023a` and `intel/2023a` toochains should be included in EasyBuild v4.7.3 release
    * `foss/2023.05` can be promoted in-place to `foss/2023a` ([PR #18264](https://github.com/easybuilders/easybuild-easyconfigs/pull/18264))
        * GCC 12.3.0 *(latest, except for GCC 13.1.0)*
        * OpenMPI 4.1.5 *(latest)*
        * OpenBLAS 0.3.23 + FlexiBLAS 3.3.1 *(latest)*
        * FFTW 3.3.10 *(latest)*
        * ScaLAPACK 2.2.0 *(latest)*
    * `intel-compilers` 2023 update 1 is still altest release, so `intel/2023.03` can be copied to `intel/2023a` only after `GCCcore` base compiler is changed to `12.3.0` first ([PR #18263](https://github.com/easybuilders/easybuild-easyconfigs/pull/18263))
        * `GCCcore/12.3.0` as base
        * Intel oneAPI compilers 2023.1.0 *(latest)*
        * Intel MPI 2021.9.0 *(latest)*
        * Intel MKL 2023.1.0 *(latest)*
* see [PRs marked with `2023a` label](https://github.com/easybuilders/easybuild-easyconfigs/labels/2023a)
* open PRs
    * bundles for Python extensions ([PR #18208](https://github.com/easybuilders/easybuild-easyconfigs/pull/18208))
        * `cryptography` should be in a stand-alone easyconfig to have full control over installation using `CargoPythonPackage`?
        * will most likely not be included yet in EasyBuild v4.7.3 release
* CUDA version for 2023a?
    * CUDA 12.1.x should be compatible with GCC 12.x, so OK
    * support for sm35 (K40) + sm37 (K80) were dropped (since CUDA 11.7)
    * easyconfig for CUDA 12.1.1 merged ([PR #18092](https://github.com/easybuilders/easybuild-easyconfigs/pull/18092))

### Q&A

* ...