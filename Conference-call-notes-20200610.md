(back to [[Conference calls]])

Notes on the **149th** EasyBuild conference call, Wednesday June 10 2020 (08:00 UTC - 10:00 CEST)

#### Attendees

Alphabetical list of attendees (XXX):

* Simon Branford (University of Birmingham, UK)
* Victor Holanda Rusu (CSCS, Switzerland)
* Kenneth Hoste (HPC-UGent, Belgium)
* Mikael Öhman (Chalmers University of Technology, Sweden)


* Fotis Georgatos (SDSC, Switzerland)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Terje Kvernes (University of Oslo, Norway)
* Alan O'Cais (JSC, Germany)

* Bart Oldeman (ComputeCanada)

* Åke Sandgren (Umeå University, Sweden)
* Jörg Saßmannshausen (NIHR Biomedical Research Centre, UK)
* Alexandre Strube (JSC, Germany)
* Lars Viklund (Umeå University, Sweden)

#### Agenda

* recent developments (merged PRs)
* update on EasyBuild tutorial on Tue June 23rd
* OpenMPI/UCX/PMIx presentation on Wed June 24th
* Q&A

### Recent developments

* ETA for next release (probably EasyBuild v4.2.2): end of June/early July
* project to track issues/PRs that should be tackled for this release: https://github.com/orgs/easybuilders/projects/6
  * **to maintainers: please add important issues/PRs into this project (bug fixes, specific enhancements/updates)**
* recent changes
    * framework
      * support for using `self.cfg.update` for dict-valued easyconfig parameters ([#3356](https://github.com/easybuilders/easybuild-framework/pull/3356))
    * easyblocks
      * custom easyblock for installing XALT ([PR #1942](https://github.com/easybuilders/easybuild-easyblocks/pull/1942))
        * Victor: impossible to upgrade XALT in place with this approach (`--with-siteControlledPrefix=yes`)
        * which you really want to do to ensure binaries that hardcode location to XALT get bug fixes + enhancements
        * see also https://github.com/eth-cscs/production/blob/master/easybuild/easyblocks/xalt.py
        * please open an issue for this, tag Scott + Robert in it
      * bug fix + enhancement for Trilinos easyblock ([PR #2071](https://github.com/easybuilders/easybuild-easyblocks/pull/2071))
      * fix for `PythonBundle` when using system Python ([PR #2075](https://github.com/easybuilders/easybuild-easyblocks/pull/2075))
    * easyconfigs
      * remove hardcoded for x86 in LLVM easyconfigs ([PR #10677](https://github.com/easybuilders/easybuild-easyconfigs/pull/10677))
      * ReFrame 3.0 ([PR #10754](https://github.com/easybuilders/easybuild-easyconfigs/pull/10754))
      * XALT 2.8.4 ([PR #9792](https://github.com/easybuilders/easybuild-easyconfigs/pull/9792))
      * Trilinos with `foss/2019b` ([PR #10718](https://github.com/easybuilders/easybuild-easyconfigs/pull/10718))
      * IPython 7.15.0 with `foss/2020a` ([PR #19727](https://github.com/easybuilders/easybuild-easyconfigs/pull/10727))
* PRs/issues of interest (hopefully to be merged soon)
  * framework
    * support for using `sources` (incl. `git_config`) for extensions ([PR #3294](https://github.com/easybuilders/easybuild-framework/pull/3294), fixes [issue #3251](https://github.com/easybuilders/easybuild-framework/issues/3251)) + accompanying docs update ([PR #617](https://github.com/easybuilders/easybuild/pull/617))
    * fixes for `--try-update-deps` (PRs [#3353](https://github.com/easybuilders/easybuild-framework/pull/3353), [#3350](https://github.com/easybuilders/easybuild-framework/pull/3350))
    * hang triggered by easyconfigs index? ([issue #3360](https://github.com/easybuilders/easybuild-framework/issues/3360))
  * easyblocks
    * fix for OpenCV to support non-Intel builds ([PR #2056](https://github.com/easybuilders/easybuild-easyblocks/pull/2056))
    * fix issues with latest Qt5 ([issue #2076](https://github.com/easybuilders/easybuild-easyblocks/issues/2076))
  * easyconfigs
    * avoid excessive parallelism during PyTorch installation ([PR #10772](https://github.com/easybuilders/easybuild-easyconfigs/pull/10772))
    * FEniCS with `foss/2019b` ([PR #10719](https://github.com/easybuilders/easybuild-easyconfigs/pull/10719))
    * CP2K 7.1 ([PR #10714](https://github.com/easybuilders/easybuild-easyconfigs/pull/10714))
* we should also clean up the `2020a` branch, and get it completely collapsed into `develop`
  * something for MotW to look into?
  * see also [issue #10753](https://github.com/easybuilders/easybuild-easyconfigs/issues/10753)

### EasyBuild tutorial

* Tue June 23rd 2020, 1pm-6pm CEST
* remote tutorial (remote)
  * pretty much what was accepted for ISC'20 (postponed to ISC'21)
* tutorial is still being prepared
  * preview at https://boegel.github.io/easybuild-tutorial
  * plan is to move this to `easybuilders` GitHub org later
  * also integrate it with EasyBuild documentation
* Docker container has been prepared for hands-on
  * includes small `foss/2020a`-based software stack in `/easybuild`, incl. EasyBuild, Python 3, SciPy-bundle, HDF5
  * see https://hub.docker.com/repository/docker/easybuilders/tutorial/general
  * using Docker: `docker run -ti --rm easybuilders/tutorial:isc20-haswell`
  * using Singularity: `singularity run --cleanenv --home /tmp/$USER/isc20 docker://easybuilders/tutorial:isc20-haswell`
* **registration via https://webappsx.ugent.be/eventManager/events/ebtutorial**
* which platform?
  * Zoom in webinar?
  * Zoom supports streaming to YouTube (20sec delay)
    * Alan could get delay down to ~3s by streaming via OBS

### OpenMPI/UCX/PMIx presentation

* Wed June 24th 2020 at 5pm CEST (replaces next EasyBuild conf call)
* see [EasyBuild Tech Talks I: Open MPI](https://github.com/easybuilders/easybuild/wiki/EasyBuild-tech-talks-I:-Open-MPI) for more information

### Q&A

* Terje: Are the Intel compiler licenses becoming very expensive for people?