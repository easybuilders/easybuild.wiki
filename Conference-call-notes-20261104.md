(back to [[Conference calls]])

Notes on the **305th** EasyBuild conference call, Wednesday 4 Nov 2026 (09:00 UTC / 10:00 CET)

#### Attendees

List of attendees (14):

* ALex Domingo (Vrije Universiteit Brussel, Belgium)
* Åke Sandgren (Umeå University, Sweden)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Kurt Lust (UAntwerpen & LUST)
* Cintia Willemyns (Vrije Universiteit Brussel, Belgium)
* Georgios Kafanas (University of Luxembourg)
* Jarne Renders (Vrije Universiteit Brussel, Belgium))
* Davide Grassano (CECAM)
* Jörg Saßmannshausen (Imperial College London, UK)
* Jorge Delgado Guerrero (University of Luxembourg)
* Jasper Grimm (University of York, UK)
* Alain van Hoof (TU Eindhoven, Netherlands)
* Alexander Grund (ZIH, Dresden, Germany)
* Bob Dröge (Univ. of Groningen, The Netherlands)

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

---

#### Merge sprints

- most recent: Mon 19 Oct 2026
    - went from 781 open easyconfig PRs to 683 during merge sprint (so roughly 100 PRs less)
    - currently at ~660 open PRs, so cleanup push continues...
    - 90+ PRs were merged since Monday + ~58 old/stale PRs were closed
- future easyconfigs merge sprints planned:
    - Mon 21 Dec 2026 (or a week earlier at 14 Dec)
    - Mon 15 Feb 2027
    - Mon 19 Apr 2027
    - Mon 21 Jun 2027
    - Mon 16 Aug 2027
- aiming for semi-fixed schedule every other month: 3rd Monday in even months (with exceptions)
- at some point a sprint to revise & close outdated open issues across different EasyBuild repos

---

#### Merged PRs


* Recent realese v5.4.2 ships all merged PRs

* **blog/docs** *(recently merged PRs)*
  - 

* **framework** *(recently merged PRs)*
  * *bug fixes*
    - ...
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

  * ***> 120** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - 
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - ...
  * *cleanup*
    - ...
  * *changes*
    - ...
  * *CI/test suite*
    - ...

---

#### Open (active) PRs

* **blog/docs** *(recently active open PRs + issues)*
  * ...
  

* **framework** *(recently active open PRs + issues)*
  * *bugs*
    - ...
  * *enhancements*
    - Make `join_path_var` accept paths as separate arguments ([PR #5324](https://github.com/easybuilders/easybuild-framework/pull/5324))
    - Accept `Path` instances for main/parse_options args ([PR #5325](https://github.com/easybuilders/easybuild-framework/pull/5325))
    - Add `sanity_check_cuda` easyconfig parameter to skip CUDA sanity checks ([PR #5326](https://github.com/easybuilders/easybuild-framework/pull/5326))
    - Improve Git LFS handling when creating source archives from Git ([PR #5335](https://github.com/easybuilders/easybuild-framework/pull/5335))
    - add support for configuring test mode to use in easyblocks (minimal, standard, exhaustive) ([draft PR #5337](https://github.com/easybuilders/easybuild-framework/pull/5337))
    - Cache GitHub token ([PR #5338](https://github.com/easybuilders/easybuild-framework/pull/5338))
    - add `cuda_cc_gencode` template ([PR #5339]())
    - Add `%(extension_name)s` templates and use them in `PYPI_*` constants ([PR #5340](https://github.com/easybuilders/easybuild-framework/pull/5340))
  * *code cleanup*
    - ...
  * *changes*
    - EasyBuild should reset the environment before the sanity-check step ([issue #5342](https://github.com/easybuilders/easybuild-framework/issues/5342))
  * *CI/test suite*
    - Reuse `setup_fake_binary` in tests ([PR #5343](https://github.com/easybuilders/easybuild-framework/pull/5343))

* **easyblocks** *(recently active open PRs + issues)*

  * bug fixes/reports
    - ...
  * enhancements
    - improve CUDA dependency check in GROMACS easyblock ([PR #4234](https://github.com/easybuilders/easybuild-easyblocks/pull/4234))
    - enhance LAMMPS easyblock to check if test files still exist for newer versions of LAMMPS ([PR #4258](https://github.com/easybuilders/easybuild-easyblocks/pull/4258))
        - motivated by https://github.com/lammps/lammps/issues/5248
  * *updates*
    - ...
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *new easyblocks*
    - add custom easyblock for PsN ([PR #4137](https://github.com/easybuilders/easybuild-easyblocks/pull/4137))
    - add custom easyblock for PMIx ([PR #4214](https://github.com/easybuilders/easybuild-easyblocks/pull/4214))
    - custom EasyBlock for Slicer ([PR #4218](https://github.com/easybuilders/easybuild-easyblocks/pull/4218))
    - add custom easyblock for eOn ([PR #4240](https://github.com/easybuilders/easybuild-easyblocks/pull/4240))
    - add custom easyblock for SeisSol ([PR #4241](https://github.com/easybuilders/easybuild-easyblocks/pull/4241))
  * *CI/test suite*
    - ...

* **easyconfigs** *(recently active open PRs + issues)*
  * **~660 open easyconfig PRs currently**
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * software updates
    - ...
  * *changes*
    - ...
  * *CI/test suite*
    - ...

---

### Q&A / other

* Jorg: ADIOS2 gives trouble to build WarpX
    * Davide: also had issues with flacky tests in ADIOS2, raised the issue upstream but not much reaction
    * Mickael: tests are complicated, tests a lot of weird conditions such as race conditions. Maybe you can ignore those tests
    * Jorg: how can I build it with boegelbot?
    * Mickael: use option to ignore tests
    * Davide: you can add any easyconfig in the comment to boegelbot, not just those changed in the PR
    * Alex: depending on the support in ADIOS2, maybe some specific tests can be skipped/ignored
    * Davide: made a PR with some skips

* Jorg: PR for Wannier90 v4 open and being worked with Ake
    * Ake: not all test are being run, it runs pytest but not the whole suite in cmake
    * Davide: checking their CI, they use a cmake action to run the tests
    * Ake: wip

* Jorg: any news about the EUM?
    * Alexander: it might be difficult to get approval, would be interesting to have information about cheaper accomodation or business trip
    * Alex: no information with arrangements made with the Alliance, we will share more information when it is available
    * Alexander: no recommended hotels on the event page; would be nice to have this information asap 

* Mikael: making a presentation on Wayland app for OpenOndemand with 3D accelation
    * Alex: when is that presentation? is it online?
    * Mikael: Thursday 5th Nov, event might need registration
              https://openondemand.connectci.org/events/9097