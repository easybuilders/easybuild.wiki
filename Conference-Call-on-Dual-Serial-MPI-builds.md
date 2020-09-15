Following the proposal ([Issue #11112](https://github.com/easybuilders/easybuild-easyconfigs/issues/11112)) to introduce new packages that are serial builds of existing packages, we have received several comments about its implementation in EasyBuild. Therefore, it will be convenient that all interested parties discuss all open options in a conference call.

### Project Goal

Several packages sit in high-level toolchains with MPI but cannot use any of the MPI features. That is caused by a few dependencies that currently are built with their full array of features (including MPI). The goal is to make new packages for such dependencies in lower toolchains without MPI (serial builds) in a way that
1. serial builds can be used as dependencies and hence, lower the toolchain of those packages that cannot use MPI
2. serial builds should be loadable alongside their _regular_ counterparts in higher toolchains

### Talking Points

* Agreement on project goals
* Packages that should have a _serial_ build
  * `Boost` ([PR #11145](https://github.com/easybuilders/easybuild-easyconfigs/pull/11145))
  * `HDF5` ([PR #11155](https://github.com/easybuilders/easybuild-easyconfigs/pull/11155))
  * Others used by ComputeCanada: `fftw`, `netcdf-c++4`, `netcdf-c++`, `netcdf-fortran`, `netcdf`, `iq-tree`, `vtk`, `libgridxc`, `etsf_io`
* Packages that can potentially be moved to lower toolchains by using _serial_ dependencies
  * Candidates: `BLAST+`, `BLASR`, `Libint`, `MariaDB`, `netCDF`, `ncbi-vdb`, `OpenBabel`, `PCMSolver`, `Salmon`, `SRA-Toolkit` ([PR #11161](https://github.com/easybuilders/easybuild-easyconfigs/pull/11161)), ...
* Implementation of the dual packages with _serial_ and _MPI_ builds:
  * Naming scheme: packages with suffixes, packages with default name
  * Bundle modules: package with default name that bundles the _serial_ and _MPI_ builds
  * Visibility of modules: _serial_ packages used only as dependencies could be hidden by default
  * Toolchain for _serial_ packages: `GCC`/`iccifort` or `GCCcore`?

### Practical

The conference calls are done by means of a zoom.us conference call.

To join the conference calls, use this link: https://tiny.cc/eb_conf_call (which redirects to https://umu.zoom.us/j/561463243).

### Schedule

* Date: Monday, September 14th 2020
* Time:
  * 18:00 CEST (UTC +2)
  * 12:00  EDT (UTC -4)  
  * 09:00  PDT (UTC -7)  


### Participants

Anybody interested in this project is welcomed to join the meeting.

Confirmed participants:
* Kenneth Hoste (@boegel) 
* Maxime Boissonneault (@mboisson)
* Bart Oldeman (@bartoldeman)
* Alex Domingo (@lexming)

### Notes

Conference call on [September 14th, 2020](https://github.com/easybuilders/easybuild/wiki/Notes-on-Conference-Call-on-Dual-Serial-MPI-builds) 