(back to [[Conference calls]])

Notes on the **101st** EasyBuild conference call, Wednesday May 9th 2018 (5pm - 6pm CEST)

#### Attendees

Alphabetical list of attendees (XXX):
* Damian Alvarez (JSC, Germany)
* Pablo Escobar (UniBas/SciCORE, Switzerland)
* Fotis Georgatos (Illumina, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, University of Oxford)
* Bart Oldeman (ComputeCanada)
* Alan O'Cais (JSC, Germany)
* Åke Sandgren (Umeå University, Sweden)
* Shahzeb Siddiqui (Pfizer)
* Davide Vanzo (Vanderbilt University)

#### Agenda

* outlook to EasyBuild v3.6.1
* to AVX512 or not to AVX512?
  * discussion on trade-offs for building software using AVX-512 instructions or not on Intel Skylake
* Q&A

#### EasyBuild v3.6.1

* ETA: end of May (or earlier?)
* merged PRs for EB v3.6.1
  * https://github.com/easybuilders/easybuild-framework/milestone/56?closed=1
  * https://github.com/easybuilders/easybuild-easyblocks/milestone/48?closed=1
  * https://github.com/easybuilders/easybuild-easyconfigs/milestone/51?closed=1
* noteworthy open PRs to go in (hopefully) soon
  * `lib64` fallback in sanity check: https://github.com/easybuilders/easybuild-framework/pull/2477
  * auto-download detection in `PythonPackage`: https://github.com/easybuilders/easybuild-easyblocks/pull/1377 
  * Bioconductor archive URLs: https://github.com/easybuilders/easybuild-easyconfigs/pull/6311

#### To AVX-512 or not to AVX-512

* AVX-512 frequency scaling: https://blog.cloudflare.com/on-the-dangers-of-intels-frequency-scaling/
  * https://www.intel.com/content/www/us/en/processors/xeon/scalable/xeon-scalable-spec-update.html
  * example of frequency scaling on Intel Xeon Gold 6140: ![](http://users.ugent.be/~kehoste/AVX512_freq_scaling_Skylake_kehoste_20180507.png)

* AVX-512 vs FFTW (with a simple benchmark)
  * https://github.com/FFTW/fftw3/issues/143
  * unclear whether this issue is relevant for actual applications
    * to benchmark with CP2K, GROMACS, ...

* discussion from GROMACS mailing list:
  * https://www.mail-archive.com/gromacs.org_gmx-users@maillist.sys.kth.se/msg30147.html

#### Other

* 