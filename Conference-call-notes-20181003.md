(back to [[Conference calls]])

Notes on the **111th** EasyBuild conference call, Wednesday Oct 3rd 2018 (17:00 - 18:00 CEST)

#### Attendees

Alphabetical list of attendees (3):

* Fotis Georgatos (SDSC, Switzerland)
* Davide Vanzo (Vanderbilt University, US)
* Bart Oldeman (Compute Canada)

#### Agenda

* update on upcoming EasyBuild v3.7.1
* Q&A

#### EasyBuild v3.7.1

* framework (https://github.com/easybuilders/easybuild-framework/milestone/59)
  * problems with `Java/1.8` wrapper via `.modulerc` in HMNS setting and with Lmod 6.x
    https://github.com/easybuilders/easybuild-framework/issues/2601
    Good resolution on that by explicitly checking .modulerc{.lua} files.
  * Other issue with Lmod 6 still in Lars' hands.
  * Fotis: add option to skip module tool version check.
  * --try-toolchain overly picky
* easyblocks (https://github.com/easybuilders/easybuild-easyblocks/milestone/51)
  * bug in TensorFlow easyblock
    * https://github.com/easybuilders/easybuild-easyblocks/issues/1536
    * https://github.com/easybuilders/easybuild-easyblocks/pull/1537
    * TensorFlow forum: https://groups.google.com/a/tensorflow.org/forum/#!forum/build
  * configure make issue with --host
* easyconfigs (https://github.com/easybuilders/easybuild-easyconfigs/milestone/54)
  * More TensorFlow:
    * https://github.com/easybuilders/easybuild-easyconfigs/pull/6940

#### Other

* Kenneth:
  * segfaults for Fortran code when using system tap for CVE.
  * SLURM: how well do jobs use resources. Davide: something is in the works.
     https://github.com/nss-data-science-cohort-2/data-question-2-lethal-storm/blob/master/accre-combined.ipynb
  * Fotis: http://renkulab.io (register yourself there, in case you are looking for a jupyterhub instance, for notebook experimentation)