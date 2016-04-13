(back to [[Conference calls]])

Notes on the 49th EasyBuild conference call, Wednesday April 13th 2016 (5pm - 5.30pm CEST)

#### Attendees

Alphabetical list of attendees (7):

* Damian Alvarez Mallon (JSC, Germany)
* Markus Geimer (JSC, Germany)
* Kenneth Hoste (HPC-UGent)
* Alan O'Cais (JSC, Germany)
* Bart Oldeman (McGill University, Canada)
* Jean-Guillaume Piccinali (CSCS, Switzerland)
* Robert Schmidt (OHRI, Canada)


#### Agenda

* extensive amount of module use leading to slowdowns
  * cfr. https://github.com/hpcugent/easybuild-framework/issues/1661
* support for hiding toolchains
  * https://github.com/hpcugent/easybuild-framework/pull/1683
* update on RPATH support + options for configuration interface
  * cfr. https://github.com/hpcugent/easybuild-framework/issues/651
* update of support for PGI as toolchain compiler
  * https://github.com/hpcugent/easybuild-framework/pull/1342

#### Notes

###### module use

https://github.com/hpcugent/easybuild-framework/pull/946#issuecomment-203850217
on the radar for 2.8.0

###### RPATH

* WIP PR @ https://github.com/hpcugent/easybuild-framework/pull/1613
* interface(s) for enabling RPATH?
  * CLI option `--rpath` => use RPATH to link to dependencies
  * easyconfig parameter: `rpath = True` => use RPATH to link to dependencies
  * also through environment? `$EBRPATHLIBX11=yes` defined by libX11 module?
* concerns about making environment too big
  * e.g. for libX11 (& co)
* do a mock up of the implementation to see how the generated module would look like
* RPATH would make a lot of sense for e.g. Qt: X11 libs become *build* dependencies
* make this a recurring item on conf call


###### Support for hiding toolchains

* cfr. WIP PR: https://github.com/hpcugent/easybuild-framework/pull/1683
  * also support `hidden_toolchain = True`?
* use case: hiding GCCcore, only GCC visible
* also support `hidden = True`
* `--consider-hidden-modules` to resolve deps/toolchains

###### PGI-based toolchains

* missing PRs for PGI-based toolchains
* Bart: PGI+OpenMPI(+BLAS/LAPACK?)
* JSC: PGI+MVAPICH2+MKL
* issues with OpenBLAS
* upcoming PR for PGI 16.3
* target for EB 2.8

###### Q&A

* update for Score-P/Scalasca, update for easyblock
  * detection "I'm on a Cray" => through toolchain family & `CRAYPE` constant