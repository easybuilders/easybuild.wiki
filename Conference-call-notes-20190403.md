(back to [[Conference calls]])

Notes on the **122nd** EasyBuild conference call, Wednesday Apr 3rd 2019 (17:00 - 18:00 CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Damian Alvarez (JSC, Germany)
* Fotis Georgatos (SDSC, Switzerland)
* Alan O'Cais (JSC, Germany)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Åke Sandgren (Umeå University, Sweden)
* Bart Oldeman (ComputeCanada)

#### Agenda

* outlook to EasyBuild v3.9.0
* update on progress towards support for "eb --remove"
* the road towards EasyBuild 4.0
* Q&A

#### Outlook to EasyBuild v3.9.0

* support for `multi_deps` is merged into framework
  * used by `SciPy-bundle` easyconfigs to install for both Python 2.7.15 & 3.7.2 in a single directory
  * also required changes to `PythonPackage` & `PythonBundle`
  * broke `--check-conflicts` and `--dep-graph` checks in easyconfig PRs
    * fixed soon after that popped up
      * https://github.com/easybuilders/easybuild-framework/pull/2826
      * https://github.com/easybuilders/easybuild-framework/pull/2827

* pending/blocking release:
  * framework:
    * https://github.com/easybuilders/easybuild-framework/milestone/65
    * loading first version listed in `multi_deps` by default
      * cfr. https://github.com/easybuilders/easybuild-framework/pull/2828
      * required to limit impact on end users for `Python`/`SciPy-bundle` split
         * since `SciPy-bundle` requires `Python` to be loaded to actually work...
    * minor bugs for which PRs are already open can hopefully be squashed before the release as well...

  * easyblocks
    * https://github.com/easybuilders/easybuild-easyblocks/milestone/56
    * no blockers?
    * maybe https://github.com/easybuilders/easybuild-easyblocks/pull/1618 should be squeezed in (after tackling Alan's remark)

  * easyconfigs
    * https://github.com/easybuilders/easybuild-easyconfigs/milestone/59
    * would be nice to have an easyconfig for TensorFlow 1.13.1 using `foss/2019a`
      * to prove that `Python`/`SciPy-bundle` split & multi-Python installations work as intended...
    * any important (open) bug fix PRs that should be bumped to 3.9.0 milestone?

#### Update on progress towards support for "eb --remove"

* first step for a (safe) implementation of "eb --remove" is to be able to determine reverse dependencies
  * cfr. https://github.com/easybuilders/easybuild-framework/pull/2783
  * turns out that's not so trivial if you consider both flat & hierarchical modules names schemes...

* will not be ready for EasyBuild v3.9.0 (hopefully by EasyBuild 4.0)

#### The road to EasyBuild v4.0

* overview of planned changes: https://github.com/easybuilders/easybuild/issues/447

* porting framework/easyblocks/easyconfigs repos to also support Python 3 is considered done (no known issues)
  * only in separate `4.x` branch, not (yet) in `develop` (which is still for 3.x for now)
  * cfr. https://github.com/easybuilders/easybuild-framework/issues?q=label%3Apython3+is%3Aclosed

* next up is getting rid of `setuptools` as required dependency
  * WIP
  * cfr. https://github.com/easybuilders/easybuild-framework/compare/4.x...boegel:pkgutil_namespace?expand=1
  * needs to be revisited/updated/synced with current `develop`/`4.x`

* other planned 'major' changes:
  * rename `dummy` toolchain to `system` toolchain
  * easyblock for `OpenMPI`
  * stable `--containerize` support (https://easybuild.readthedocs.io/en/latest/Containers.html)

* ETA is (still) by summer 2019...

#### Q&A

* 