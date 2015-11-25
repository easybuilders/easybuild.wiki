(back to [[Conference calls]])

Notes on the 40th EasyBuild conference call, Wednesday November 25th 2015 (5.15pm - 5.45pm CEST)

#### Attendees

Alphabetical list of attendees (??):

* Kenneth Hoste (HPC-UGent, Belgium)
* Alan O'Cais (JSC, Germany)
* Benjamin McGough (Fred Hutch)
* Damian
* Lumir
* Martin
* Fotis


#### Agenda

* report on 10th EasyBuild hackathon and SC15 news/activities
* discussing the issues related to supporting the 2016 versions of the Intel compilers/libraries
* open Q&A

#### Notes

##### report on 10th EasyBuild hackathon and SC15 news/activities

* EasyBuild & Spack
  * depdag
  * YAML
  * rpath
  * LGPL relicensing of EB?
* OpenHPC: EasyBuild + Lmod
* issues with getting Intel tools installed
  * discussion started with Intel
  * Lumir has looked into problems too
  * problems when combining recent Intel compilers with GCC v5.x
  * problems due to repackaging, fat installs
  * set up separate conf call on this
* problems with system GCC being picked up rather than GCC included in toolchain? (Lumir, Martin)
  * seems related to previous problems with Intel MPI compiler wrappers not picking up the right compiler (icc vs gcc, etc.)
  * an issue should be opened to figure out the problems and work out solutions
* future EasyBuild events
  * EasyBuild User Meeting in Ghent (Jan'16) + FOSDEM HPC & Big Data devroom
  * EasyBuild hackathon @ CSCS (Lugano) March'16?
  * EasyBuild a Cray User Group (London) May'16?
  * EasyBuild @ ISC'16?
* interest by both Intel and Cray, conf calls (being) planned
* adoption of EasyBuild & Lmod by Bright