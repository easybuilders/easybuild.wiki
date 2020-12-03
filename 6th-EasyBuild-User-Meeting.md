Collecting ideas for next EasyBuild User Meeting, to be held online some time early 2021.

## Practical info

* online meeting (Zoom + YouTube)
* dates: week of Jan 25-29 2021 (multiple sessions spread over the week)

## Talks

### Confirmed

* **EasyBuild: State of the Union** (Kenneth Hoste, HPC-UGent)
* **CernVM-FS talk + tutorial** (Jakob Blomer (CERN) & co)
* **ReFrame talk + tutorial** (Vasileios Karakasis, CSCS)

### Ideas

*(if you add an idea for a talk topic, mention name as "source"; suggestions for speakers are welcome!)*

* [EESSI](https://eessi.github.io/docs) *[Kenneth]*
  * speaker (to invite): Bob Droge (Groningen Univ.)
* [OpenHPC 2.0](https://openhpc.community/) *[Kenneth]*
  * speaker (to invite): [Karl Schultz](https://github.com/koomie)
* [ReFrame 3.x](https://reframe-hpc.readthedocs.io) *[Kenneth]*
  * speaker (to invite): Vasileios Karakasis (CSCS)
  * **hands-on tutorial?**
* [Cluster in the cloud](https://cluster-in-the-cloud.readthedocs.io) *[Kenneth]*
  * speaker (to invite): [Matt Williams (Univ. of Bristol)](https://github.com/milliams)
    * OK, 45min (incl demo + Q&A) would be good
    * pref for afternoon + earlier in the week
  * also Magic Castle (Maxime), AWS (Christian), Azure (Davide)?
* [XALT 3](https://github.com/xalt/xalt) *[Kenneth]*
  * speaker (to invite): Robert McLay (TACC)
* workshop on building Singularity container images with EasyBuild *[Jörg]*
  * doodle poll to assess interest (Jörg)
* talk on Gentoo Prefix (Fabian Groffen)
  * status: *invited by Kenneth*
* talk on PRACE Best Practice Guide by Ole Saastad (UiO)
  * status: *invited by Kenneth*


## Discussion topics

* EasyBuild on AMD
  * speaker(s): Sebastian Achilles (JSC)?
  * toolchain & libraries, experiences, ...
* EasyBuild on `aarch64`/Arm64
  * speaker(s): ???
    * maybe Terje?
  * current status of support in EasyBuild, what (doesn't) work, etc.
* restructuring common toolchains in diamond DAG (Mikael)
  * compiler-only subtoolchain
  * compiler + MPI subtoolchain
  * compiler + BLAS/LAPACK subtoolchain
  * full toolchain
  * see also https://github.com/easybuilders/easybuild/wiki/Conference-call-notes-20201028#qa
* better error reporting in EasyBuild