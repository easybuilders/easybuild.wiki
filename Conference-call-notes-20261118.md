(back to [[Conference calls]])

Notes on the **306th** EasyBuild conference call, Wednesday 18 Nov 2026 (16:00 UTC / 17:00 CET)

#### Attendees

List of attendees (9):

* Jorge Delgado Guerrero (University of Luxembourg)
* Adam Huffman (University of Oxford, UK)
* Georgios Kafanas (University of Luxembourg)
* Kurt Lust (UAntwerpen & LUST)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (McGill, Calcul Québec, DRAC)
* Jörg Saßmannshausen (Imperial College London, UK)
* Cintia Willemyns (Vrije Universiteit Brussel, Belgium)

#### Agenda

* overview of recent developments
* outlook to next release
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.4.2 (30 Oct 2026)
    * [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v5.4.2)
    * [detailed release notes](https://docs.easybuild.io/release-notes/#release_notes_eb542)
* next (stable) EasyBuild release: TBD
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* EasyBuild joined [HPSF](https://hpsf.io/) as a Core project!
    * see announcement https://blog.easybuild.io/2026/10/30/easybuild-hpsf/
* EUM '27 in Montréal, 19-21 April 2027:
    * see https://easybuild.io/eum27/
    * location should be clear by the end of November, which will also give
      clarity about the best located hotels. This [list](https://www.mcgill.ca/accommodations/mohp/downtown)
      has several in the order of CAD $200 per night (~135 EUR), in case you need to estimate
      a budget.
    * Following HPSFcon: https://events.linuxfoundation.org/hpsf-conference/, also in
      Montréal, 12-16 April 2027.


---

#### Merge sprints

- most recent: Mon 19 Oct 2026
    - went from 781 open easyconfig PRs to 683 during merge sprint (so roughly 100 PRs less)
    - currently at ~660 open PRs, so cleanup push continues...
    - 90+ PRs were merged since Monday + ~58 old/stale PRs were closed
- future easyconfigs merge sprints planned:
    - Mon 21 Dec 2026, after a half day merge sprint focused on ITER PRs, 17 Dec 13:00-17:00 CET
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
    - findPythonDeps: cope with latest pipdeptree ([PR #5363](https://github.com/easybuilders/easybuild-framework/pull/5363))
  * *enhancements*
    - ...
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
    - Fix EasyBuild parallelism not taking effect in in CargoPythonPackage and CargoPythonBundle builds ([PR #4279](https://github.com/easybuilders/easybuild-easyblocks/pull/4279))
  * *enhancements*
    - skip .mod file check when using Datasets easyblock ([PR #4282](https://github.com/easybuilders/easybuild-easyblocks/pull/4282))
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

  * ***~ 50** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - OSU-Micro-Benchmarks 7.5.2: fix -m with a single value ([PR #27354](https://github.com/easybuilders/easybuild-easyconfigs/pull/27354))
    - Avoid cairomm picking up system boost at install time ([PR #27359](https://github.com/easybuilders/easybuild-easyconfigs/pull/27359)), fixes [issue #27358](https://github.com/easybuilders/easybuild-easyconfigs/issues/27358)
    - Avoid cairomm-1.19.1-GCCcore-15.2.0.eb from picking up system Boost ([PR #27388](https://github.com/easybuilders/easybuild-easyconfigs/pull/27388))
    - Funannotate 1.8.17: apply upstream fix for incorrect script location ([PR #27266](https://github.com/easybuilders/easybuild-easyconfigs/pull/27266))
    - configure CheMPS2 with -DENABLE_XHOST=OFF to avoid -march=native overriding --optarch ([PR #27329](https://github.com/easybuilders/easybuild-easyconfigs/pull/27329))
    - add patch for libwebsockets 4.5.8 to fix build with glibc 2.43 ([PR #27166](https://github.com/easybuilders/easybuild-easyconfigs/pull/27166))
    - add maxparallel = 4 to dlb 3.8.0 easyconfig to avoid race condition with Fortran modules ([PR #27361](https://github.com/easybuilders/easybuild-easyconfigs/pull/27361))
    - fix copying of xvfb-run script in Xvfb easyconfigs ([PR #27314](https://github.com/easybuilders/easybuild-easyconfigs/pull/27314))
    - update homepage and source URL for libaio ([PR #27343](https://github.com/easybuilders/easybuild-easyconfigs/pull/27343))
    - correct homepage for numsa ([PR #27416](https://github.com/easybuilders/easybuild-easyconfigs/pull/27416))
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - ...
  * *cleanup*
    - ...
  * *changes (security)*
    - uv 0.10.9 - Patch for eMudhra CA incident ([PR #27356](https://github.com/easybuilders/easybuild-easyconfigs/pull/27356))
    - uv 0.7.13 - Patch for eMudhra CA incident ([PR #27372](https://github.com/easybuilders/easybuild-easyconfigs/pull/27372))
    - bump to Go 1.26.10 as build dependency for ollama 0.5.12 and 0.6.0 ([PR #27366](https://github.com/easybuilders/easybuild-easyconfigs/pull/27366))
    - ...
  * *CI/test suite*
    - ...

---

#### Open (active) PRs

* **blog/docs** *(recently active open PRs + issues)*
  * ...
  

* **framework** *(recently active open PRs + issues)*
  * *bugs*
    - source_deps are not automatically built ([issue #5365](https://github.com/easybuilders/easybuild-framework/issues/5365))
    - extension hooks are not triggered for parallel installations of extensions ([issue #5364](https://github.com/easybuilders/easybuild-framework/issues/5364))
  * *enhancements*
    - also bwrap module installpath ([PR #5214](https://github.com/easybuilders/easybuild-framework/pull/5214))
    - feature reqest: live output of extension tests ([issue #5366](https://github.com/easybuilders/easybuild-framework/issues/5366))
  * *code cleanup*
    - ...
  * *changes*
    - ...
  * *CI/test suite*
    - ...

* **easyblocks** *(recently active open PRs + issues)*

  * bug fixes/reports
    - determine correct timezone paths for Python builds when using sysroot ([PR #4280](https://github.com/easybuilders/easybuild-easyblocks/pull/4280))
    - MesonNinja: the full output of a failing meson test is lost with the build directory ([issue #4283](https://github.com/easybuilders/easybuild-easyblocks/issues/4283))
  * enhancements
    - add custom easyblock for cURL to use CA bundle from sysroot ([PR #4281](https://github.com/easybuilders/easybuild-easyblocks/pull/4281))
    - improve CUDA dependency check in GROMACS easyblock ([PR #4234](https://github.com/easybuilders/easybuild-easyblocks/pull/4234))
    - enable rocm-llvm build for 7.2.3 release ([PR #4229](https://github.com/easybuilders/easybuild-easyblocks/pull/4229))
    - Add offline option to disable FetchContent downloads to CMakeMake easyblock ([PR #4265](https://github.com/easybuilders/easybuild-easyblocks/pull/4265))
  * *updates*
    - Update absl_py config in TensorFlow easyblock for v2.20.0 ([PR #4276](https://github.com/easybuilders/easybuild-easyblocks/pull/4276))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - Add custom easyblock for tmpi ([PR #4278](https://github.com/easybuilders/easybuild-easyblocks/pull/4278))
    - add custom easyblock for SeisSol ([PR #4241](https://github.com/easybuilders/easybuild-easyblocks/pull/4241)
    - add custom easyblock for QMCPACK ([PR #4253](https://github.com/easybuilders/easybuild-easyblocks/pull/4253))
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently active open PRs + issues)*
  * **~769 open easyconfig PRs currently**
  * *bug fixes/reports*
    - Patch gettext-0.25 to build with glibc 2.43 ([PR #27362](https://github.com/easybuilders/easybuild-easyconfigs/pull/27362))
    - OVITO is completely closed source now. Easyconfigs won't work anymore. ([issue #27434](https://github.com/easybuilders/easybuild-easyconfigs/issues/27434)) Mikael: perhaps make the tarball available on the mirror.
  * *enhancements*
    - Qt6 6.11.2, enable RISC-V builds ([PR #27365](https://github.com/easybuilders/easybuild-easyconfigs/pull/27365))
    - add a submission checklist and other hints to a GitHub Pull Request Template ([issue #27430](https://github.com/easybuilders/easybuild-easyconfigs/issues/27430))
  * *(noteworthy) new software*
    - ...
  * software updates
    - Add VTST support to VASP 6.5.0 ([PR #27373](https://github.com/easybuilders/easybuild-easyconfigs/pull/27373))
    - add lmpt extension to recent R-bundle-CRAN easyconfigs (and fix failing tkrplot in R-bundle-CRAN 2026.07) ([PR #27390](https://github.com/easybuilders/easybuild-easyconfigs/pull/27390))
  * *changes*
    - add backported patch to make Python 2.7's ssl module distrust compromised root certificates ([PR #27364](https://github.com/easybuilders/easybuild-easyconfigs/pull/27364))
    - use custom easyblock for cURL 8.7.1 and newer ([#27426](https://github.com/easybuilders/easybuild-easyconfigs/pull/27426))
    - Use static lib in CMake configs of Catch2 ([#27456](https://github.com/easybuilders/easybuild-easyconfigs/pull/27456))
  * *CI/test suite*
    - Simplify EC param retrieval in test_pr_python_packages and fix lint issues ([PR #27464](https://github.com/easybuilders/easybuild-easyconfigs/pull/27464)), closes [issue #27206](https://github.com/easybuilders/easybuild-easyconfigs/issues/27206)

---

### Q&A / other

* Jorg: 
    * {phys}[foss/2025b] AMReX v26.06, Ascent v0.9.5, conduit v0.9.5, .. ([PR #26459](https://github.com/easybuilders/easybuild-easyconfigs/pull/26459))
    * Mikael: `cmakepythonpackage` easyblock may or may not work, but upstream instructions to use CMake are not inherently useful, as embedded `pip install` can download all sorts of things. It's worth the extra time to make the easyconfig for conduit reproduceable.
    * Also ran into an issue with parallel I/O, but available patch fixed it.