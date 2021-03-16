(back to [[Conference calls]])

Notes on the **168th** EasyBuild conference call, Wednesday March 17th 2021 (09:00 UTC)

#### Attendees

Alphabetical list of attendees (XXX):

* Alan O'Cais Achilles (Jülich Supercomputing Centre, Germany)

* Sebastian Achilles (Jülich Supercomputing Centre, Germany)
* Simon Branford (University of Birmingham, UK)
* Fotis Georgatos (SDSC, Switzerland)
* Victor Holanda (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Terje Kvernes (University of Oslo, Norway)
* Kurt Lust (Univ. of Antwerp, Belgium + LUMI User Support Team)
* Robert Mijakovic (LuxProvide)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Bart Oldeman (Compute Canada)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Åke Sandgren (Umeå University, Sweden)
* Davide Vanzo (Microsoft HPC)

#### Agenda

* update on recent developments
* revamp of EasyBuild documentation
* Q&A

### Recent developments

* next release: some time in the coming weeks
  * project for next release: https://github.com/orgs/easybuilders/projects/12
    * to maintainers: **add issues/PRs you consider important there!**
* recent changes
    * **framework**
      * *bug fixes*
        * fix for `--merge-pr`: ignore undismissed 'changes requested' review if there is an 'approved' review by the same user ([PR #3607](https://github.com/easybuilders/easybuild-framework/pull/3607))
      * *enhancements*
        * add support for using fallback '`arch=*`' key in dependency version specified as arch->version mapping ([PR #3600](https://github.com/easybuilders/easybuild-framework/pull/3600))
        * enhancement for `--merge-pr`: also check for pending change requests and `mergeable_state` in `check_pr_eligible_to_merge` ([PR #3604](https://github.com/easybuilders/easybuild-framework/pull/3604))
        * enhance '`eb`' command to ensure that `easybuild.main` can be imported before settling on python* command to use ([PR #3610](https://github.com/easybuilders/easybuild-framework/pull/3610))
        * sort output of `eb --search` in natural order (respecting numbers) ([PR #3609](https://github.com/easybuilders/easybuild-framework/pull/3609))
      * *changes*
        * *(none)*
    * **easyblocks**
      * *bug fixes*
        * *(none)*
      * *enhancements*
        * *(none)*
      * *changes*
        * *(none)*
    * **easyconfigs**
      * over 50 merged easyconfig PRs since last conf call
      * *bug fixes*
        * *(none)*
      * *enhancements*
        * *(none)*
      * *new software*
        * *(none)*
      * *software updates*
        * *(none)*
      * *changes*
        * *(none)*
* to merge/fix/tackle soon
    * **framework**
      * *bug fixes*
        * downloading of large files fails with `urllib.request` with recent Python 3.x ([issue #3455](https://github.com/easybuilders/easybuild-framework/issues/3455))
        * performance improvements for easyconfig parsing ([PR #3555](https://github.com/easybuilders/easybuild-framework/pull/3555))
        * avoid `module use` in Lmod if possible to allow faster execution ([PR #3557](https://github.com/easybuilders/easybuild-framework/pull/3557))
      * *enhancements*
        * support additional features in easystack files
    * **easyblocks**
      * *bug fixes*
        * *(nothing new worth highlighting?)*
      * *enhancements*
        * *(nothing new worth highlighting?)*
      * *changes*
        * *(nothing)*
      * *new software*
        * *(nothing new worth highlighting?)*
    * **easyconfigs**
      * *bug fixes*
        * *(nothing major?)*        
      * *enhancements*
        * *(nothing major?)*
      * *new software*
        * *(nothing major?)*
      * *software updates*
        * *(nothing major?)*# 

### Revamp of EasyBuild documentation

* 

### Q&A

* 