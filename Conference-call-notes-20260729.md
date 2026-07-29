(back to [[Conference calls]])

Notes on the **298th** EasyBuild conference call, Wednesday 29 July 2026 (15:00 UTC / 17:00 CEST)

#### Attendees

List of attendees (12):

* Simon Branford (Univ. of Birmingham, UK)
* Jasper Grimm (University of York, UK)
* Alexander Grund (ZIH, Dresden, Germany)
* Kenneth Hoste (HPC-UGent)
* Georgios Kafanas (University of Luxembourg)
* Kurt Lust (University of Antwerp, LUMI)
* Hugo Meiland (Microsoft HPC)
* Vladislav Mogilev (Univ. of Birmingham, UK)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sébastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Jurij Pečar (EMBL, Germany) 
* Jörg Saßmannshausen (Imperial College London, UK)


#### Agenda

* overview of recent developments
* Q&A

### Recent developments

* latest EasyBuild release: EasyBuild v5.3.1 (19 June 2026)
    * [highlights](https://github.com/easybuilders/easybuild/releases/tag/easybuild-v5.3.1)
    * [detailed release notes](https://docs.easybuild.io/release-notes/#release_notes_eb531)
* next (stable) EasyBuild release: in next 2 weeks...
* ETA for EasyBuild 6.0: spring 2027
    * milestones: [framework](https://github.com/easybuilders/easybuild-framework/milestone/115)

---

#### News

* ...

---

#### Merge sprints

- future easyconfigs merge sprints planned:
    - Mon **10** Aug 2026
    - Mon 19 Oct 2026
    - Mon 21 Dec 2026
    - Mon 15 Feb 2027
- aiming for semi-fixed schedule every other month: 3rd Monday in even months (with exceptions)
- at some point a sprint to revise & close outdated open issues across different EasyBuild repos

---

#### Merged PRs

*(changed made in PRs marked with `*` are included latest EasyBuild stable release)*

* **blog/docs** *(merged PRs)*
  - ...

* **framework** *(merged PRs)*
  * *bug fixes*
    - Use correct module in sanity check of extensions ([PR #5185](https://github.com/easybuilders/easybuild-framework/pull/5185))
    - Fix `lfbf` toolchain description ([PR #5217](https://github.com/easybuilders/easybuild-framework/pull/5217))
  * *enhancements*
    - prefer `bsdtar` for unpacking ISO files, keep `7z` as fallback ([PR #5213](https://github.com/easybuilders/easybuild-framework/pull/5213))
  * *changes*
    - ...
  * *code cleanup*
    - ...
  * *CI/test suite*
    - remove CI workflow for Hound style checker ([PR #5175](https://github.com/easybuilders/easybuild-framework/pull/5175))
  * *other*
    - ...

* **easyblocks** *(merged PRs)*
  * *bug fixes*
    - fix indentation in sanity check of custom easyblock for AEDT ([PR #4181](https://github.com/easybuilders/easybuild-easyblocks/pull/4181))
  * *enhancements*
    - enhance GROMACS easyblock to improve control over PLUMED support (native vs. patching) ([PR #3984](https://github.com/easybuilders/easybuild-easyblocks/pull/3984))
  * *updates*
    - ...
  * *changes*
    - ...
  * *new*
    - ...
  * *code cleanup*
    - ...
  * *CI*
    - remove CI workflow for Hound style checker ([PR #4185](https://github.com/easybuilders/easybuild-easyblocks/pull/4185))

* **easyconfigs** *(merged PRs)*

  * ***~XXX** easyconfig PRs were merged since last conf call*
  * *bug fixes/reports*
    - ...
  * *enhancements*
    - ...
  * *(noteworthy) new software*
    - ...
  * *noteworthy software updates*
    - numba w/ `foss/2026.1` ([PR #26383](https://github.com/easybuilders/easybuild-easyconfigs/pull/26383))
    - R 4.6.1 + R-bundle-CRAN 2026.07 ([PR #26415](https://github.com/easybuilders/easybuild-easyconfigs/pull/26415))
    - R-bundle-Bioconductor v3.23 ([PR #26416](https://github.com/easybuilders/easybuild-easyconfigs/pull/26416))
  * *cleanup*
    - ...
  * *changes*
    - ...
  * *CI*
    - ...

---

#### Open (active) PRs

* **blog/docs** *(open PRs + issues)*
  * ...
  

* **framework** *(open PRs + issues)*
  * *bugs*
    - Don't check for `lib` and `bin` paths in sanity check step for each extension ([PR #5221](https://github.com/easybuilders/easybuild-framework/pull/5221))
  * *enhancements*
    - format extension names in module files with `exts_formatter` function ([PR #5186](https://github.com/easybuilders/easybuild-framework/pull/5186))
    - reduce number of module load commands used to set up build environment ([WIP PR #5211](https://github.com/easybuilders/easybuild-framework/pull/5211))
        - will result in significant speedup for easyconfigs that have a lot of extensions...
    - also bwrap module installpath ([PR #5214](https://github.com/easybuilders/easybuild-framework/pull/5214))
  * *code cleanup*
    - ...
  * *changes*
    - deprecate passing `extension` option to `sanity_check_step` & `sanity_check_load_module` methods in `EasyBlock` class ([PR #5220](https://github.com/easybuilders/easybuild-framework/pull/5220))
  * *CI/test suite*
    - ...


* **easyblocks** *(open PRs + issues)*

  * bug fixes/reports
    - add back removed `dirs` in sanity check of custom easyblock for TensorRT ([PR #4170](https://github.com/easybuilders/easybuild-easyblocks/pull/4170))
    - fix OpenMPI and UCX easyblocks w.r.t. ROCm support ([PR #4173](https://github.com/easybuilders/easybuild-easyblocks/pull/4173))
    - LAMMPS: workarround for ARM builds with CUDA and ARM ([PR #4175](https://github.com/easybuilders/easybuild-easyblocks/pull/4175))
  * enhancements
    - Add PTX code for (highest) CUDA compute capability in PyTorch & torchvision ([PR #4129](https://github.com/easybuilders/easybuild-easyblocks/pull/4129))
    - Rework of the `JuliaPackage` easyblock ([PR #4146](https://github.com/easybuilders/easybuild-easyblocks/pull/4146))
    - enhance custom easyblock for OpenFOAM to addd support for new intel compilers (icx) ([PR #4177](https://github.com/easybuilders/easybuild-easyblocks/pull/4177))
    - Add ignore patterns for tests on RISC-V to custom easyblock for LLVM ([PR #4178](https://github.com/easybuilders/easybuild-easyblocks/pull/4178))
    - Update `cuda_cc` flags for newer ELPA versions ([PR #4186](https://github.com/easybuilders/easybuild-easyblocks/pull/4186))
    - Add `.pyi` files for easyblocks to support LSPs ([PR #4183](https://github.com/easybuilders/easybuild-easyblocks/pull/4183))
  * *updates*
    - refactor Score-P easyblock and prepare for v10.0 ([PR #4133](https://github.com/easybuilders/easybuild-easyblocks/pull/4133))
  * *changes*
    - Do not pass extension to sanity_check_load_module ([PR #4184](https://github.com/easybuilders/easybuild-easyblocks/pull/4184))
        - companion to [framework PR #5220](https://github.com/easybuilders/easybuild-framework/pull/5220)
    - adapt `NvidiaBase` generic easyblock for removal of test examples in hpcx v2.50 ([PR #4174](https://github.com/easybuilders/easybuild-easyblocks/pull/4174))
  * *code cleanup*
    - ...
  * *new easyblocks*
    - ...
  * *CI/test suite*
    - Add test for correct import of other easyblocks ([PR #4182](https://github.com/easybuilders/easybuild-easyblocks/pull/4182))

* **easyconfigs** *(open PRs + issues)*
  * **over 770 open easyconfig PRs currently**
      * up from ~680 mid June'26
      * easyconfigs merge sprint coming soon: Mon 10 Aug'26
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
    - improve analyzer for tagbot to avoid trouble with long diffs ([PR #26544](https://github.com/easybuilders/easybuild-easyconfigs/pull/26544))

---

### Q&A / other

* `PythonPackage` vs `PythonBundle` discussion (cfr. Slack thread started by Alexander)
    * came up in discussion with Davide recently
    * "decision" that single Python packages should use `PythonBundle` (with a single extension)
        * Alexander is not a fan of this, style issue with being forced to use `exts_list`
        * also can only use a single source file for extension, which is hard to fix in framework without breaking something
    * some Python package gets included as extension in a bundle because it's required, but not actually related to the Python package that requires it (example: `meson-python`)
        * stuff like `meson-python` *should* be in a separate easyconfig
        * but we can only "detect" this post-hoc
    * not actually decided (not enforced by CI)
    * Sam proposed this, mostly so the Python packages pop up in list of extension (via `module` command)
    * use of `PythonBundle` still makes sense for large things like `Python-bundle-PyPI` or `PyTorch` (many related Python pkgs)
    * hard to come up with a clear policy that we can enforce through CI?
    * new check for `pip list` can't be fully controlled via `PythonPackage` (it can be for extensions)
        * new `python_pkg_name` (or `extension_name`) easyconfig parameter could be introduced?
            * `extension_name` could imply a "ghost" extension (single-item `exts_list`)
            * current common `modulename` is very confusing, should be fixed (`module` should be reserved for environment modules)
    * CI should not allow single-item `exts_list` + `PythonBundle`
        * and to not allow Python pkgs being installed as extension that are only a build dependency (like `meson-python`)
            * could use metadata in `pyproject.toml` that specifies whether it's a runtime dependency or not...?
* Hugo is working on RISC-V and AMD ROCm related stuff
    * how to get (quicker) feedback to PRs?
    * raise question in Slack, talk to people directly who are known to be interested (e.g. Caspar for ROCm, Bob for RISC-V)
* status update on new bot for testing contributions
    * see it in action @ https://github.com/easybuilders/easybuild-easyconfigs/pull/26309#issuecomment-4750580470
    * new bot is event-based (based on EESSI bot), so faster reponse to request for testing
    * idea is to eventually test in multiple environments (same as currently in `jsc-zen3`, EESSI, ...)
    * not fully on par yet with old bot (for example, no way to specify extra options to be passed to `eb`)
* (Mikael) `pkg-config` is blocked to pick up OS dependencies, but we still rely on OS pkgs sometimes
    * `pkgconf --libs libinput` is broken, because `libudev.pc` in system is not found...
        * currently trying to get rid of those OS deps, like using [`libudev-zero`](https://github.com/illiliti/libudev-zero) instead
        * we could make this opt-in somehow, with some kind of allowlist?
    * Meson always uses `pkgconf` when looking for stuff, not easy to patch out
* (Jörg) problem with `gWidgets2tcltk` R package, which requires OS package providing fonts to be installed (`xvfb-run` is not enough)
    * see [easyconfigs issue #11917](https://github.com/easybuilders/easybuild-easyconfigs/issues/11917)
* question w.r.t. PETSc
    * Firedrake uses two PETSc versions per year
        * ABI is changing between PETSc versions?
        * but that shouldn't directly dictate which PETSc version EasyBuild uses?
    * would statically linking to a PETSc (build) dependency make sense?
    * there's some interest from Firedrake in EESSI
    * question was raised why we don't use pre-built wheels for `FEniCS-UFL`
        * generally speaking, we install from source, because that gives us more control
            * Python version being used, performance optimizations for non-Python code, etc.
            * in the case of `FEniCS-UFL` specifically, we could use the available (generic `py3`) wheel ([from PyPI](https://pypi.org/project/fenics-ufl/#files)), but there's no significant downside for us in not doing so
* Jurij: interest in latest R bundles (Bioconductor)
    * merged earlier today, see [PR #26416](https://github.com/easybuilders/easybuild-easyconfigs/pull/26416)
    * when would this be available in EESSI?
        * will get installed in new EESSI version (2026.06), compat layer for that is in place, but installing stuff in software layer is yet to be started (is currently being prepared)