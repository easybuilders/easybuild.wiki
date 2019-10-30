(back to [[Conference calls]])

Notes on the **135th** EasyBuild conference call, Wednesday Oct 30th 2019 (17:00 - 17:30 CET)

#### Attendees

Alphabetical list of attendees (3):

* Markus Geimer (JSC)
* Mikael Öhman (Chalmers, Sweden)
* Bart Oldeman (McGill University, Compute Canada)


* Fotis Georgatos (SDSC, Switzerland)
* Åke Sandgren (Umeå University, Sweden)

#### Agenda

* update on last release (EasyBuild v4.0.1)
* update on recently merged PRs
* Q&A

### Update on last release (EasyBuild v4.0.1)

* Released two weeks ago on Oct 17.

### PRs for next release (EasyBuild v4.0.2?)

* framework: https://github.com/easybuilders/easybuild-framework/milestone/73
* easyblocks: https://github.com/easybuilders/easybuild-easyblocks/milestone/62
* easyconfigs https://github.com/easybuilders/easybuild-easyconfigs/milestone/65
  * Unlimited R expansion: https://github.com/easybuilders/easybuild-easyconfigs/pull/9184
  * CUDA toolchains with HMNS
    * avoiding duplicates
    * allowing GCCcore + CUDA for certain things (UCX, gcc+openacc, cudnn) -- alternative: Markus: use CUDA as dependency instead and CUDA as suffix to OpenMPI?

### Q&A

Markus: v4 of easybuild, no longer setuptools. https://github.com/easybuilders/easybuild-framework/pull/3028
