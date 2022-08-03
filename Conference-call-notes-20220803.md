(back to [[Conference calls]])

Notes on the **203rd** EasyBuild conference call, Wednesday 3 August 2022 (15:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Kenneth Hoste (HPC-UGent, Belgium)



* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Jasper Grimm (University of York, UK)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Bart Oldeman (Digital Research Alliance of Canada)
* Jurij Pečar (EMBL, Germany)
* Davide Vanzo (Microsoft Azure)

#### Agenda

* overview of recent developments + outlook to next release
* Q&A

### Recent developments

* `sources.easybuild.io` was down for a while
  * from 23 July'22 until 2 Aug'22
  * fallout:
    * no more automatic fallback source URL for failing downloads in EasyBuild
    * framework test suite broken, since some tests rely on sources.easybuild.io to be available
  * caused by migration of VM by fosshost support team (was planned since Dec'21, but kept being postponed)
  * VM had to be reconfigured after migration due to change in IP, could only be done by Kenneth (who was on summer vacation)
  * maybe better to move sources.easybuild.io to small VM in AWS or Azure, where it can easily be managed by other EB maintainers?
    * could leverage sponsored credits for EESSI project for this?
* release timeline
  * latest release: EasyBuild v4.6.0 (8 July 2022)
  * ETA next release (EasyBuild v4.6.1?): end of Aug'22
* recent changes
    * **framework**
      * *bug fixes*
        * fix code style issues reported by recent flake8 linter ([PR #4049](https://github.com/easybuilders/easybuild-framework/pull/4049))
      * *enhancements*
        * add `findPythonDeps.py` script to find dependencies of Python packages ([PR #3839](https://github.com/easybuilders/easybuild-framework/pull/3839))
      * *changes*
        * ...
    * **easyblocks**
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new software
        * ...
    * **easyconfigs**
      * *~XXX easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * ...
      * *enhancements*
        * ...
      * *(noteworthy) new software*
        * see also overview at https://github.com/easybuilders/easybuild-easyconfigs/issues?q=is%3Amerged+label%3Anew
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * ...
    * **framework**
      * *reported bugs / bug fixes*
        * `--sanity-check-only` runs commands in installation dir ([issue #4044](https://github.com/easybuilders/easybuild-framework/issues/4044))
        * handling of failing `ldd` also required in `sanity_check_rpath` ([PR #4047](https://github.com/easybuilders/easybuild-framework/issues/4047))
          * fixed with: add `get_linked_libs_raw` function, and use it from both `check_linked_shared_libs` and `sanity_check_rpath` ([PR #4051](https://github.com/easybuilders/easybuild-framework/pull/4051))
      * *enhancements*
        * add support for easystack file that contains easyconfig filenames + implement parsing of configuration options ([PR #4021](https://github.com/easybuilders/easybuild-framework/pull/4021))
        * add `easybuild.tools.LooseVersion` (since `distutils` is deprecated in Python 3.10) ([PR #3794](https://github.com/easybuilders/easybuild-framework/pull/3794))
          * see also [issue #3963](https://github.com/easybuilders/easybuild-framework/issues/3963) on stop relying on distutils (will no longer be available in Python 3.12)
        * adding support for the use of `--from-pr` in EasyStack files ([issue #4050](https://github.com/easybuilders/easybuild-framework/issues/4050))
      * *changes*
        * deprecate failure to resolve a template value ([PR #3285](https://github.com/easybuilders/easybuild-framework/pull/3285))
        * run `python` in the same process as `eb` command ([PR #4048](https://github.com/easybuilders/easybuild-framework/pull/4048))
    * **easyblocks**
      * bug reports/fixes
        * fix extension filter for Perl packages ([PR #2699](https://github.com/easybuilders/easybuild-easyblocks/pull/2699))
        * `PythonPackage` is not compatible with `--sanity-check-only` ([issue #2745](https://github.com/easybuilders/easybuild-easyblocks/issues/2745))
      * enhancements
        * ...
      * *updates*
        * ...
      * new software
        * ...
      * *changes*
        * ...
    * **easyconfigs**
      * **close to 700 open easyconfig PRs...**
      * bug fixes
        * ...
      * enhancements
        * support offline installation of Rust (see also [issue #13548](https://github.com/easybuilders/easybuild-easyconfigs/issues/13548))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
        * ...
      * *noteworthy software updates*
        * ...
      * changes
        * suggestion: always use `PythonBundle` instead of `PythonPackage` ([issue #15639](https://github.com/easybuilders/easybuild-easyconfigs/issues/15639))

### Q&A

* ...