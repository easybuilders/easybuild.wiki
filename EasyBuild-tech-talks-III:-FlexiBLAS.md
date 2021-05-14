[*(back to overview of all EasyBuild Tech Talks)*](https://github.com/easybuilders/easybuild/wiki/EasyBuild-Tech-Talks)

* *talk title*: **FlexiBLAS - A BLAS and LAPACK wrapper library with runtime exchangeable backends**
* links:
  * https://www.mpi-magdeburg.mpg.de/projects/flexiblas
  * https://gitlab.mpi-magdeburg.mpg.de/software/flexiblas-release (GitHub mirror: https://github.com/mpimd-csc/flexiblas)
* *speaker*: Martin Köhler (Max Planck Institute Magdeburg)
* *date & time*:
  * Mon Mar 29th 2021 - 3pm UTC (5pm CEST)
* [slides (PDF)](https://easybuilders.github.io/easybuild/files/easybuild-tech-talks/easybuild_tech_talks_003_FlexiBLAS_20210329.pdf)
* **recording ([YouTube](https://www.youtube.com/watch?v=EOp1tofn6DU))**
* abstract
  * The Basic Linear Algebra Subroutines (BLAS) and the Linear Algebra Package 
(LAPACK) are two of the most fundamental libraries in Scientific Computing. 
Since the NETLIB implementation only defines the interfaces and the expected 
behavior, many implementations exist. Most of them are developed by CPU vendors 
or at least supported by them.

    The **FlexiBLAS** framework allows to 
switch between several implementations at runtime without the need to recompile 
any part of the software project. This can either be done before the application 
starts or even at runtime using an additional API. In the talk, the details 
about the implementation of FlexiBLAS will be presented. The design of the library 
allows the integration of further instrumentation tools. This feature is covered 
briefly as well. Using this technique, a bug in Goto/OpenBLAS was found, which stayed 
there for many years. 
* notes:
  * we plan to record this session and make it available via the [EasyBuild YouTube channel](https://www.youtube.com/c/easybuilders) shortly afterwards
  * Q&A:
    * live during the Zoom session
    * via the [#tech-talks channel in the EasyBuild Slack](https://easybuild.slack.com/archives/C016BP8LYJD)