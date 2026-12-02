(back to [[Conference calls]])

Notes on the **307th** EasyBuild conference call, Wednesday 2 Dec 2026 (09:00 UTC / 10:00 CET)

#### Attendees

List of attendees (11):

* Bob Dröge (Univ. of Groningen, The Netherlands)
* Davide Grassano (CECAM, Switzerland)
* Alexander Grund (ZIH, Dresden, Germany)
* Leonardo Honfi (Wageningen University, The Netherlands)
* Kenneth Hoste (HPC-UGent, Belgium)
* Kurt Lust (LUMI User Support Team + UAntwerpen, Belgium)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Jarne Renders (Vrije Universiteit Brussel, Belgium)
* Åke Sandgren (Umeå University, Sweden)
* Alain van Hoof (TU Eindhoven, The Netherlands) 
* Cintia Willemyns (Vrije Universiteit Brussel, Belgium)


#### Agenda

* overview of recent developments
* outlook to next release
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.4.2 (30 Oct 2026)
    * [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v5.4.2)
    * [detailed release notes](https://docs.easybuild.io/release-notes/#release_notes_eb542)
* ETA for next EasyBuild release: Dec'26
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* EUM '27 in Montréal, Mon-Wed 19-21 April 2027:
    * see https://easybuild.io/eum27/
    * Following HPSFcon 2027
        * https://events.linuxfoundation.org/hpsf-conference/
        * also in Montréal, 12-16 April 2027

---

#### Merge sprints

- future easyconfigs merge sprints planned:
    - half day merge sprint focused on ITER PRs, Fri 18 Dec 13:00-17:00 CET
    - Mon 21 Dec 2026
    - Mon 15 Feb 2027
    - Mon 19 Apr 2027
    - Mon 21 Jun 2027
    - Mon 16 Aug 2027
- aiming for semi-fixed schedule every other month: 3rd Monday in even months (with exceptions)
- at some point a sprint to revise & close outdated open issues across different EasyBuild repos

---

#### Merged PRs



* **blog/docs** *(recently merged PRs)*
  - 

* **framework** *(recently merged PRs)*
  * *bug fixes*
    - ...
  * *enhancements*
    - improve error reporting when submitting job with Slurm job backend fails ([PR #5369](https://github.com/easybuilders/easybuild-framework/pull/5369))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...
  * *other*
    - ...

* **easyblocks** *(recently merged PRs)*
  * *bug fixes*
    - determine correct timezone paths for Python builds when using sysroot ([PR #4280](https://github.com/easybuilders/easybuild-easyblocks/pull/4280))
    - enhance `MesonNinja` easyblock to set `$MESON_TESTTHREADS` to control test parallelism ([PR #4289](https://github.com/easybuilders/easybuild-easyblocks/pull/4289))
    - use `clean_dir` instead of `remove_dir` on installation directory in custom easyblock for Python ([PR #4290](https://github.com/easybuilders/easybuild-easyblocks/pull/4290))
  * *enhancements*
    - improve CUDA dependency check in GROMACS easyblock ([PR #4234](https://github.com/easybuilders/easybuild-easyblocks/pull/4234))
    - enhance LAMMPS sanity check to see if test files still exist for newer versions of LAMMPS ([PR #4258](https://github.com/easybuilders/easybuild-easyblocks/pull/4258))
    - Add `offline` option to disable `FetchContent` downloads to `CMakeMake` easyblock ([PR #4265](https://github.com/easybuilders/easybuild-easyblocks/pull/4265))
    - add `max_num_threads` option to OpenBLAS easyblock + print message when default maximum number of threads is used (determined by number of cores in build host) ([PR #4285](https://github.com/easybuilders/easybuild-easyblocks/pull/4285))
        - reported via EESSI, see [support issue  #292](https://gitlab.com/eessi/support/-/work_items/292)
        - Åke: why didn't we opt to enable `BIGNUMA` OpenBLAS configuration option?
            - only relevant when using values > 512?
            - BIGNUMA enabled automatically for recent OpenBLAS versions (if # cores > 256)
    - enhance `PythonPackage` easyblock to cap pytest-xdist parallelism according to value of parallel EasyBuild configuration setting ([PR #4288](https://github.com/easybuilders/easybuild-easyblocks/pull/4288))
  * *updates*
    - ...
  * *changes*
    - change `MesonNinja` generic easyblock to rely on `$EBVERSION*` environment variable to check whether Meson & Ninja are available as (build) dependency ([PR #4284](https://github.com/easybuilders/easybuild-easyblocks/pull/4284))
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently merged PRs)*

  * ***~XXX** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - add upstream wrong SLP detection patch to GCCcore/15.2.0 ([PR #27508](https://github.com/easybuilders/easybuild-easyconfigs/pull/27508))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - AlphaFold3 v3.0.5 w/ `foss/2025b` + CUDA 12.9.1 ([PR #27022](https://github.com/easybuilders/easybuild-easyconfigs/pull/27022))
    - GROMACS v2026.3 w/ `foss/2026.1` + CUDA 13.3.0 ([PR #26762](https://github.com/easybuilders/easybuild-easyconfigs/pull/26762))
    - Single-cell-python-bundle v2026.02 w/ `foss/2024a` ([PR #26664](https://github.com/easybuilders/easybuild-easyconfigs/pull/26664))
    - TensorFlow v2.20.0 w/ `foss/2025a` ([PR #27319](https://github.com/easybuilders/easybuild-easyconfigs/pull/27319)) + CUDA 12.8.0 ([PR #27338](https://github.com/easybuilders/easybuild-easyconfigs/pull/27338))
    - TensorFlow v2.21.0 w/ `foss/20261.1` ([PR #26602](https://github.com/easybuilders/easybuild-easyconfigs/pull/26602))
  * *cleanup*
    - ...
  * *changes (security)*
    - explicitly disable Brotli in cURL/8.x ([PR #27543](https://github.com/easybuilders/easybuild-easyconfigs/pull/27543))
  * *CI/test suite*
    - ...

---

#### Open (active) PRs

* **blog/docs** *(recently active open PRs + issues)*
  * ...
  

* **framework** *(recently active open PRs + issues)*
  * *bugs*
    - `source_deps` are not automatically built ([issue #5365](https://github.com/easybuilders/easybuild-framework/issues/5365))
    - extension hooks are not triggered for parallel installations of extensions ([issue #5364](https://github.com/easybuilders/easybuild-framework/issues/5364))
    - Remove unsupported RISC-V extensions for GCC <= 14.3.0 from the ISA string ([PR #5368](https://github.com/easybuilders/easybuild-framework/pull/5368))
  * *enhancements*
    - Improve Git LFS handling when creating source archives from Git ([PR #5335](https://github.com/easybuilders/easybuild-framework/pull/5335))
    - also bwrap module installpath ([PR #5214](https://github.com/easybuilders/easybuild-framework/pull/5214))
        - tested by Bart & Alexander, so should be good to merge
  * *code cleanup*
    - ...
  * *changes*
    - (Option to) force early removal of an installation directory ([issue #5362](https://github.com/easybuilders/easybuild-framework/issues/5362))
        - should also (temporarily) rename existing module
        - move install dir does affect people using existing installation
        - related PR by Davide: [PR #5038](https://github.com/easybuilders/easybuild-framework/pull/5038)
  * *CI/test suite*
    - ...

* **easyblocks** *(recently active open PRs + issues)*

  * bug fixes/reports
    - fix LLVM easyblock to ensure that also 1st stage runtimes can be RPATHed in a multi-stage build ([PR #4291](https://github.com/easybuilders/easybuild-easyblocks/pull/4291))
        - mostly relevant for ROCm-LLVM, doesn't matter much for LLVM itself, because they don't use the runtimes built in stage 1
  * enhancements
    - Append version to `config.guess` and put into single folder ([PR #4287](https://github.com/easybuilders/easybuild-easyblocks/pull/4287))
        - should maybe also mirror `config.guess` in `sources.easybuild.io`
        - `config.guess` should be downloaded with `eb --fetch`, not the case currently?
        - or vendor it along with `ConfigureMake` easyblock?
            - what's the license on this?
            - what about `--include-easyblocks(-from-pr)`?
        - see also what Spack does:
            - https://github.com/spack/spack-packages/blob/develop/repos/spack_repo/builtin/packages/gnuconfig/package.py
            - https://github.com/spack/gnuconfig
  * *updates*
    - update wxPython easyblock to add support for wxPython 4.3.x ([PR #4292](https://github.com/easybuilders/easybuild-easyblocks/pull/4292))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - ...
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently active open PRs + issues)*
  * **~790 open easyconfig PRs currently**
  * *bug fixes/reports*
    - add patches for Qt6 6.11.2 to enable building for RISC-V ([PR #27365](https://github.com/easybuilders/easybuild-easyconfigs/pull/27365))
  * *enhancements*
    - use local source archive for googletest in LAMMPS easyconfigs ([PR #27339](https://github.com/easybuilders/easybuild-easyconfigs/pull/27339))
  * *(noteworthy) new software*
    - ...
  * software updates
    - rocm-compilers v22.0.0 & co ([PR #27536](https://github.com/easybuilders/easybuild-easyconfigs/pull/27536))
        - HIP 7.2.3 and related easyconfigs ([PR #27531](https://github.com/easybuilders/easybuild-easyconfigs/pull/27531))
        - plus various other related PRs: [#27534](https://github.com/easybuilders/easybuild-easyconfigs/pull/27534), [#27538](https://github.com/easybuilders/easybuild-easyconfigs/pull/27538), [#27532](https://github.com/easybuilders/easybuild-easyconfigs/pull/27532), [#27535](https://github.com/easybuilders/easybuild-easyconfigs/pull/27535), [#27533](https://github.com/easybuilders/easybuild-easyconfigs/pull/27533), [#27539](https://github.com/easybuilders/easybuild-easyconfigs/pull/27539), [#27537](https://github.com/easybuilders/easybuild-easyconfigs/pull/27537)
        - split off from huge [PR #26880](https://github.com/easybuilders/easybuild-easyconfigs/pull/26880)
    - PyTorch v2.13.0 w/ `foss/2025b` ([PR #27505](https://github.com/easybuilders/easybuild-easyconfigs/pull/27505)) + CUDA 12.9.1 ([PR #27288](https://github.com/easybuilders/easybuild-easyconfigs/pull/27288))
        - [`proclimits`](https://github.com/apify/proclimits) could be used to fix memory problems when running in a cgroup
        - brand new Python package
        - or maybe we should just avoid that these large mem tests are being auto-enabled?
    - PyTorch v2.13.0 w/ foss/2026.1 + CUDA 13.3.0 (wheels) ([PR #27556](https://github.com/easybuilders/easybuild-easyconfigs/pull/27556))
        - using wheels for CUDA 13.2, since none are available for CUDA 13.3
  * *changes*
    - rename toil-cwl to toil (with -cwl versionsuffix) + update toil dependency in easyconfig for LINC 5.0 ([PR #27145](https://github.com/easybuilders/easybuild-easyconfigs/pull/27145))
    - use custom easyblock for cURL 8.7.1 and newer ([PR #27426](https://github.com/easybuilders/easybuild-easyconfigs/pull/27426))
  * *CI/test suite*
    - ...

---

### Q&A / other

* Technical Charter to join Linux Foundation being reviewed by Kenneth/Caspar/Adam