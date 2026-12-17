(back to [[Conference calls]])

Notes on the **308th** EasyBuild conference call, Wednesday 16 Dec 2026 (15:00 UTC / 17:00 CET)

#### Attendees

List of attendees (12):

* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Davide Grassano (CECAM, Switzerland)
* Jasper Grimm (University of York, UK)
* Alexander Grund (ZIH, Dresden, Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Kurt Lust (LUMI User Support Team + UAntwerpen, Belgium)
* Vladislav Mogilev (Univ. of Birmingham, UK)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill, Calcul Québec, DRAC)
* Jörg Saßmannshausen (Imperial College London, UK)

#### Agenda

* overview of recent developments
* outlook to next release
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.4.2 (30 Oct 2026)
* ETA for next EasyBuild release: Dec'26 (ASAP)
    * framework: [7 merged PRs](https://github.com/easybuilders/easybuild-framework/pulls?q=is%3Apr+is%3Amerged+milestone%3A%22next+release+%285.4.3%3F%29%22+sort%3Aupdated-desc)
    * easyblocks: [17 merged PRs](https://github.com/easybuilders/easybuild-easyblocks/pulls?q=is%3Apr+is%3Amerged+milestone%3A%22next+release+(5.4.3%3F)%22+sort%3Aupdated-desc)
    * easyconfigs: [216 merged PRs](https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+milestone%3A%22next+release+(5.4.3%3F)%22+sort%3Aupdated-desc)
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* EUM '27 in Montréal, Mon-Wed 19-21 April 2027
    * see https://easybuild.io/eum27/
    * venue: École de Technologie Supérieure (ÉTS) in Montréal
    * registration is open!
- EasyBuild User Survey coming soon (Jan'27)

---

#### Merge sprints

- future easyconfigs merge sprints planned:
    - ~~half day merge sprint focused on ITER PRs, Fri 18 Dec 13:00-17:00 CET~~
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
    - Remove unsupported RISC-V extensions for GCC <= 14.3.0 from the ISA string ([PR #5368](https://github.com/easybuilders/easybuild-framework/pull/5368))
    - Honor `no-color` style in `colorize` function ([PR #5351](https://github.com/easybuilders/easybuild-framework/pull/5351)))
  * *enhancements*
    - Show (first) template that failed to resolve ([PR #5353](https://github.com/easybuilders/easybuild-framework/pull/5353))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - Allow changing the GitHub test account via `$EB_GITHUB_TEST_ACCOUNT` ([PR #5354](https://github.com/easybuilders/easybuild-framework/pull/5354))
    - Fix some type hints, e.g. for `assertMultiRegex` ([PR #5371](https://github.com/easybuilders/easybuild-framework/pull/5371))
  * *other*
    - ...

* **easyblocks** *(recently merged PRs)*
  * *bug fixes*
    - ...
  * *enhancements*
    - ...
  * *updates*
    - ...
  * *changes*
    - ...
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently merged PRs)*

  * ***~80** easyconfig PRs were merged since last conf call*
  * *bug fixes*
    - add patch for FlexiBLAS to fix pkgconf files for LAPACKE ([PR #27576](https://github.com/easybuilders/easybuild-easyconfigs/pull/27576))
    - add patch for jax 0.10.x for CPUs with AVX512 features ([PR #27594](https://github.com/easybuilders/easybuild-easyconfigs/pull/27594))
    - add patch for netCDF 4.9.3 to apply upstream fix to speed up opening files ([PR #27596](https://github.com/easybuilders/easybuild-easyconfigs/pull/27596))
  * *enhancements*
    - ...
  * *updates*
    - {bio}[foss/2026.1] GROMACS v2026.4 ([PR #27122](https://github.com/easybuilders/easybuild-easyconfigs/pull/27122))
  * *changes*
    - rename `toil-cwl` to `toil` (with `-cwl` versionsuffix) + update toil dependency in easyconfig for LINC 5.0 ([PR #27145](https://github.com/easybuilders/easybuild-easyconfigs/pull/27145))
    - enable position-independent code for libvori 220621 ([PR #27620](https://github.com/easybuilders/easybuild-easyconfigs/pull/27620))
  * *security*
    - in-place (security) update of Globus-CLI 3.30.1-3.44.0 to version 3.45.0 ([PR #27603](https://github.com/easybuilders/easybuild-easyconfigs/pull/27603))
    - bump all Temurin-based Java easyconfigs to latest release to address java2shell vulnerability ([PR #27675](https://github.com/easybuilders/easybuild-easyconfigs/pull/27675))
    - add patch for nodejs to fix CVE-2026-111497 ([PR #27315](https://github.com/easybuilders/easybuild-easyconfigs/pull/27315))


---

#### Open (active) PRs

* **blog/docs** *(recently active open PRs + issues)*
  * ...
  

* **framework** *(recently active open PRs + issues)*
  * *bugs*
    - `source_deps` are not automatically built ([issue #5365](https://github.com/easybuilders/easybuild-framework/issues/5365))
    - extension hooks are not triggered for parallel installations of extensions ([issue #5364](https://github.com/easybuilders/easybuild-framework/issues/5364))
        - Run per-extension hooks during parallel installs ([PR #5370](https://github.com/easybuilders/easybuild-framework/pull/5370))
    - enhance support for rocm-compilers toolchain compiler: set `$HIP_CLANG_PATH` to path of RPATH compiler wrappers ([PR #5372](https://github.com/easybuilders/easybuild-framework/pull/5372))
  * *enhancements*
    - Improve Git LFS handling when creating source archives from Git ([PR #5335](https://github.com/easybuilders/easybuild-framework/pull/5335))
    - also bwrap module installpath ([PR #5214](https://github.com/easybuilders/easybuild-framework/pull/5214))
        - tested by Bart & Alexander, so should be good to merge
    - Enhance `multi_deps` to support variants with `versionsuffix` ([PR #5373](https://github.com/easybuilders/easybuild-framework/pull/5373))
        - main use case here is using either PyTorch from source or PyTorch from wheels as dependency
        - ```python
          multi_deps = [{
              'PyTorch': [
                  '2.9.1',
                  ('2.9.1', '-whl'),    
              ],
              'foo': [...],
          ]
          ```
        - maybe `any_deps` is better?
            - avoids need for `multi_deps_mode`
  * *code cleanup*
    - ...
  * *changes*
    - (Option to) force early removal of an installation directory ([issue #5362](https://github.com/easybuilders/easybuild-framework/issues/5362))
  * *CI/test suite*
    - ...

* **easyblocks** *(recently active open PRs + issues)*

  * bug fixes/reports
    - fix LLVM easyblock to ensure that also 1st stage runtimes can be RPATHed in a multi-stage build ([PR #4291](https://github.com/easybuilders/easybuild-easyblocks/pull/4291))
        - mostly relevant for ROCm-LLVM, doesn't matter much for LLVM itself, because they don't use the runtimes built in stage 1
    - Let R clean up failed RPackage installations ([PR #4295](https://github.com/easybuilders/easybuild-easyblocks/pull/4295))
    - only use half of available cores for LAMMPS tests ([draft PR #4297](https://github.com/easybuilders/easybuild-easyblocks/pull/4297))
        - ~10x speedup in the LAMMPS test suite, because default is to run tests sequentially
  * enhancements
    - Append version to `config.guess` and put into single folder ([PR #4287](https://github.com/easybuilders/easybuild-easyblocks/pull/4287))
    - add build_target_nvptx / build_target_amdgpu options to LLVM easyblock, only build NVPTX for ROCm-LLVM on request ([PR #4301](https://github.com/easybuilders/easybuild-easyblocks/pull/4301))
    - Add HIP support to GROMACS easyblock ([PR #4303](https://github.com/easybuilders/easybuild-easyblocks/pull/4303))
  * *updates*
    - update wxPython easyblock to add support for wxPython 4.3.x ([PR #4292](https://github.com/easybuilders/easybuild-easyblocks/pull/4292))
    - update LLVM and ROCm-LLVM easyblocks to add support for ROCm 7.2.3+ and therock-10.2 (LLVM 24) ([PR #4299](https://github.com/easybuilders/easybuild-easyblocks/pull/4299))
  * *changes*
    - change OpenBLAS easyblock to use CMake ([draft PR #4296](https://github.com/easybuilders/easybuild-easyblocks/pull/4296))
        - motivation here was ILP64 support
        - could use same trick as in QuantumESPRESSO easyblock
    - discussion on CP2K easyblock vs `CMakeNinja` generic easyblock for recent CP2K versions ([issue #4236](https://github.com/easybuilders/easybuild-easyblocks/issues/4236))
        - pure easyconfig using `CMakeNinja` easyblock for CP2K 2025.2 (WIP): https://github.com/vscentrum/vsc-software-stack/blob/wip/297_CP2K/new/cp2k-2025.2-2025b-CMakeNinja.eb
  * *code cleanup*
    - ...
  * *new easyblocks*
    - add custom easyblock for cURL to use CA bundle from sysroot ([PR #4281](https://github.com/easybuilders/easybuild-easyblocks/pull/4281))
    - Add custom easyblock for DBCSR ([PR #4300](https://github.com/easybuilders/easybuild-easyblocks/pull/4300))
    - new easyblock for Q-Chem ([PR #4302](https://github.com/easybuilders/easybuild-easyblocks/pull/4302))
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently active open PRs + issues)*
  * **~over 800 open easyconfig PRs currently**
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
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
    - use custom easyblock for cURL 8.7.1 and newer ([PR #27426](https://github.com/easybuilders/easybuild-easyconfigs/pull/27426))
  * *CI/test suite*
    - ...

---

### Q&A / other

* some (limited) annoyance due to requirement for having `offline` set in easyconfigs, now required by CI in easyconfigs repo
    * worth adopting `offline = True` in already merged PRs, and see if offline build works
    * to help mitigate the impact of requiring this in CI
* Jörg: exception being added in [PR #27560](https://github.com/easybuilders/easybuild-easyconfigs/pull/27560) to let it accept Trilinos/ParMETIS w/ `-double` versionsuffix
* Jörg: AMReX [PR #26459](https://github.com/easybuilders/easybuild-easyconfigs/pull/26459) is ready for another review