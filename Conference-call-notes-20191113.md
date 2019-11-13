(back to [[Conference calls]])

Notes on the **136th** EasyBuild conference call, Wednesday Nov 13th 2019 (17:00 - 18:00 CET)

#### Attendees

Alphabetical list of attendees (XXX):

* Markus Geimer (Jülich Supercomputing Centre (JSC), Germany)
* Kenneth Hoste (HPC-UGent, Belgium)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Davide Vanzo ()

#### Agenda

* update on recent developments for next release (EasyBuild v4.1.0)
* pros & cons of GitHub Actions vs Travis CI for running test suite
* EasyBuild @ SC19
* Q&A

### Update on recent developments

* next release (EasyBuild v4.1.0) planned for end of Nov'19
* intention is to let Miguel take care of the actual release (with support from @boegel)

* significant changes in framework (https://github.com/easybuilders/easybuild-framework/milestone/73)

  * significant speedup in easyconfig test suite
    * thanks to https://github.com/easybuilders/easybuild-framework/pull/3074 + https://github.com/easybuilders/easybuild-framework/pull/3073 (latter only relevant for Python 3.x)
    * test suite now runs in 7-8 mins, used to be 1.5h with Python 3.x...

  * deprecating use of:
    * Lmod 6.x (https://github.com/easybuilders/easybuild-framework/pull/3077)
    * Python 2.6 (https://github.com/easybuilders/easybuild-framework/pull/3076)
    * mostly motivated by wanting to trim test configurations in Travis/GitHub a bit

  * fixed minor compatibility issues with using EasyBuild on top of Python 3.8
    * https://github.com/easybuilders/easybuild-framework/pull/3078

  * better integration with modules provided via packages in OpenHPC
    * first step: https://github.com/easybuilders/easybuild-framework/pull/3075
      * OpenHPC maintainers are planning to include a metadata files per RPM which EasyBuild can pick up on
    * more minor changes needed in order to use OpenHPC-provided modules as toolchain components

* significant changes in easyblocks (https://github.com/easybuilders/easybuild-easyblocks/milestone/62) 

  * also run easyconfigs test suite in GitHub Actions
    * https://github.com/easybuilders/easybuild-easyblocks/pull/1844

* significant changes in easyconfigs (https://github.com/easybuilders/easybuild-easyconfigs/milestone/65)

  * fixed definition of `fosscuda/2019b` for use in hierarchical module naming scheme
    * w.r.t. location of `CUDA` in module hierarchy (from `Core/` to `Compiler/*`) + correct subtoolchain (not `GCCcore`)

  * also run easyconfigs test suite in GitHub Actions
    * https://github.com/easybuilders/easybuild-easyconfigs/pull/9231 + https://github.com/easybuilders/easybuild-easyconfigs/pull/9255
    * minor problem: closing/re-opening triggers a new batch of tests, old batch of (broken) tests in GitHub CI stays in place
     * can be dealt with by implementing support for `eb --sync-pr-with-develop`?

### GitHub Actions vs Travis CI for running test suite

* Travis
  * pros
    * 
  * cons
    * 
* GitHub Actions
  * pros
    * 
  * cons
    * 


### EasyBuild @ SC19

* (Davide)

### Q&A

* 