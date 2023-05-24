(back to [[Conference calls]])

Notes on the **222nd** EasyBuild conference call, Wednesday 23 May 2023 (08:00 UTC)

#### Attendees

List of attendees (13):

* Sebastian Achilles (JSC, Germany)
* Simon Branford (Univ. of Birmingham, UK)
* Alex Domingo (Vrije Universiteit Brussel, Belgium)
* Jasper Grimm (University of York, UK)
* Kenneth Hoste (HPC-UGent, Belgium)
* Adam Huffman (Big Data Institute, Oxford, UK)
* Kurt Lust (UAntwerpen, Belgium + LUMI User Support Team)
* Sam Moors (Vrije Universiteit Brussel, Belgium)
* Sebastien Moretti (SIB, Switzerland)
* Mikael Öhman (Chalmers University of Technology, Sweden)
* Lara Peeters (HPC-UGent, Belgium)
* Åke Sandgren (Umeå University, Sweden)
* Lars Viklund (Ume å University, Sweden


#### Agenda

* overview of recent developments + outlook to next release
* progress on 2023a update of common toolchains
* Q&A

### Recent developments

* release timeline
  * latest release: EasyBuild v4.7.1 (20 Mar 2023)
  * ETA next release (EasyBuild v4.7.2?): ASAP
      * current status:
          * framework: rien-ne-va-plus
              * `4.7.x` branch has been updated with current `develop` in preparation of 4.7.2 release)
          * easyblocks: 1 PR left in the running to get merged for 4.7.2 release:
              * [PR #2921 (GCC sysroot fix)](https://github.com/easybuilders/easybuild-easyblocks/pull/2921)
          * easyconfigs: only handful of PRs left to merge:
              * [PR #17908](https://github.com/easybuilders/easybuild-easyconfigs/pull/17908) which adds patch to fix test for PyTorch 1.12.1
              * [PR #17893](https://github.com/easybuilders/easybuild-easyconfigs/pull/17893) to fix old texlive easyconfigs
              * PRs using `Cargo*` generic easyblocks:
                  * [PR #17595 (bamtofastq)](https://github.com/easybuilders/easybuild-easyconfigs/pull/17595)
                  * [PR #17666 (Longshot)](https://github.com/easybuilders/easybuild-easyconfigs/pull/17666)
                  * [PR #17831 (Evcxr-REPL)](https://github.com/easybuilders/easybuild-easyconfigs/pull/17831)
                  * [PR #17959 (ripunzip)](https://github.com/easybuilders/easybuild-easyconfigs/pull/17959)
                  * [PR #17959 (rustworkx)](https://github.com/easybuilders/easybuild-easyconfigs/pull/17959)
* recent changes
    * **docs** *(merged PRs)*
        * terminology page review: fix EasyBuild version, remove ancient paragraph ([PR #133](https://github.com/easybuilders/easybuild-docs/pull/133))
        * review of "Backup modules" page ([PR #147](https://github.com/easybuilders/easybuild-docs/pull/147))
        * review & update "Common Toolchains" page + add graph for `foss`/`intel` common toolchains and their subtoolchains ([PR #149](https://github.com/easybuilders/easybuild-docs/pull/149))
            * see https://docs.easybuild.io/common-toolchains/#toolchains_diagram
        * review of "Workflow example" page ([PR #152](https://github.com/easybuilders/easybuild-docs/pull/152))
        * use `"1"` rather than `1` in easystack files, since `1` is treated as a boolean in YAML ([PR #153](https://github.com/easybuilders/easybuild-docs/pull/153))
    * **framework** *(merged PRs)*
      * *bug fixes*
        * ...
      * *enhancements*
        * add `make_extension_string` and `_make_extension_list` methods to `EasyBlock` class, so easyblocks can customize them ([PR #3697](https://github.com/easybuilders/easybuild-framework/pull/3697))
        * make the RPATH section check with `readelf -d` in sanity check optional ([PR #4249](https://github.com/easybuilders/easybuild-framework/pull/4249))
      * *changes*
        * change `github_*` template descriptions to be somewhat clearer ([PR #4251](https://github.com/easybuilders/easybuild-framework/pull/4251))
        * print potential errors after running a command only once ([PR #4065](https://github.com/easybuilders/easybuild-framework/pull/4065))
        * remove workflow to test bootstrap script ([PR #4255](https://github.com/easybuilders/easybuild-framework/pull/4255))
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyblocks** *(merged PRs)*
      * *bug fixes*
        * use custom RPATH sanity check for Go packages that doesn't actually check for an RPATH section in the binary  ([PR #2913](https://github.com/easybuilders/easybuild-easyblocks/pull/2913))
        * force building torchvision with CUDA support if CUDA is included as dependency by setting `$FORCE_CUDA` ([PR #2931](https://github.com/easybuilders/easybuild-easyblocks/pull/2931))
        * fix exec permission on files in arch bindir for COMSOL ([PR #2932](https://github.com/easybuilders/easybuild-easyblocks/pull/2932))
      * *enhancements*
        * ...
      * *updates*
        * ...
      * *changes*
        * ...
      * new software
        * add 2 generic easyblocks for installing Rust crates with cargo: `Cargo` and `CargoPythonPackage` ([PR#2902](https://github.com/easybuilders/easybuild-easyblocks/pull/2902))
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyconfigs** *(merged PRs)*
      * *>50 easyconfig PRs were merged since last conf call*
      * *bug fixes*
        * Add egg file to OpenCV 4.6.0 python package for pip + pkgconfig file ([PR #17779](https://github.com/easybuilders/easybuild-easyconfigs/pull/17779))
        * add Doxygen build dependency to X11 ([PR #17842](https://github.com/easybuilders/easybuild-easyconfigs/pull/17842))
        * add checksum for arm64 source tarball for Go 1.18.3 ([PR #17903](https://github.com/easybuilders/easybuild-easyconfigs/pull/17903))
        * add make 4.3 as build dependency for recent OpenBLAS versions ([PR #17924](https://github.com/easybuilders/easybuild-easyconfigs/pull/17924))
            * required because make >= 4.4 picked up from OS results in failing installation...
      * *enhancements*
        * symlink FastTreeMP to FastTree binary for FastTree 2.1.11 ([PR #17897](https://github.com/easybuilders/easybuild-easyconfigs/pull/17897))
      * *(noteworthy) new software*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Anew
      * *noteworthy software updates*
        * see also https://github.com/easybuilders/easybuild-easyconfigs/pulls?q=is%3Apr+is%3Amerged+label%3Aupdate+
      * changes
        * ...
* work in progress
    * **docs** *(open PRs + issues)*
        * project board to perform yearly review cycle of all documentation pages: https://github.com/orgs/easybuilders/projects/17/views/1
        * add page with overview of changes in EasyBuild v5.0 ([WIP PR #137](https://github.com/easybuilders/easybuild-docs/pull/137))
    * **framework** *(open PRs + issues)*
      * *reported bugs / bug fixes*
        * Python packages are being installed to `local/lib/python*/dist-packages` due to tweaks to `sysconfig.py` in OS ([issue #4128](https://github.com/easybuilders/easybuild-framework/issues/4128))
        * fix error message when checksums set to `[None]` ([PR #4261](https://github.com/easybuilders/easybuild-framework/pull/4261))
      * *enhancements*
        * change `tar` command used in `get_source_tarball_from_git` to get reproducible tarballs ([PR #4248](https://github.com/easybuilders/easybuild-framework/pull/4248))
            * includes some pretty intrusive changes like resetting timestamps and ownership of files - perhaps a bridge too far for us?
        * `--from-pr has` the potential for malicious use by nefarious actors ([issue #4259](https://github.com/easybuilders/easybuild-framework/issues/4259))
      * *changes*
        * Use version suffixes in PR title instead of Python versions when using `--new-pr` ([WIP PR #4253](https://github.com/easybuilders/easybuild-framework/pull/4253))
      * *EasyBuild 5.0* (to `5.0.x` branch)
        * ...
    * **easyblocks** *(open PRs + issues)*
      * bug reports/fixes
        * avoid warnings being treated as errors when installing imkl-FFTW with Intel OneAPI compilers and RPATH linking ([PR #2912](https://github.com/easybuilders/easybuild-easyblocks/pull/2912), see also [issue #2910]([2910](https://github.com/easybuilders/easybuild-easyblocks/issues/2910)))
        * update GCC easyblock to ensure that `--sysroot` is passed to linker ([PR #2921](https://github.com/easybuilders/easybuild-easyblocks/pull/2921))
        * fix creation of symlink for libraries in TBB easyblock ([PR #2927](https://github.com/easybuilders/easybuild-easyblocks/pull/2927))
      * enhancements
        * use proxy in sanity check of EB_OpenSSL_wrapper ([PR #2922](https://github.com/easybuilders/easybuild-easyblocks/pull/2922))
        * add external pio option for ESMF versions greater than 8.4.0 ([PR #2923](https://github.com/easybuilders/easybuild-easyblocks/pull/2923))
      * *updates*
        * update CP2K easyblock for compatibility wiht CP2K v2023.1 release (GCC only) + fix GPU support ([PR #2918](https://github.com/easybuilders/easybuild-easyblocks/pull/2918))
        * update Score-P easyblock to use --with-nocross-compiler-suite=nvhpc for recent software versions + unset `$CPPFLAGS`, `$LDFLAGS`, `$LIB` which may interfere with configure magic ([PR #2928]()https://github.com/easybuilders/easybuild-easyblocks/pull/2928)
        * update Clang easyblock for versions >= 16 + run tests only for final stage of bootstrap build ([PR #2929](https://github.com/easybuilders/easybuild-easyblocks/pull/2929))
      * new software
        * custom easyblock for TURBOMOLE ([PR #2930](https://github.com/easybuilders/easybuild-easyblocks/pull/2930))
      * *changes*
        * ...
    * **easyconfigs** *(open PRs + issues)*
      * **still over 800 open easyconfig PRs...**
      * bug fixes/reports
        * ...
      * enhancements
        * switch bamtofastq to Cargo easyblock ([PR #17595](https://github.com/easybuilders/easybuild-easyconfigs/pull/17595))
        * update easyconfig for Longshot 0.4.5 to use Cargo easyblock ([PR #17666](https://github.com/easybuilders/easybuild-easyconfigs/pull/17666))
      * *new software*
        * see https://github.com/easybuilders/easybuild-easyconfigs/labels/new
      * *noteworthy software updates*
        * AlphaPulldown ([PR #17774](https://github.com/easybuilders/easybuild-easyconfigs/pull/17774))
        * CP2K v9.1 & v2022.1 for foss 2022a ([PR #16007](https://github.com/easybuilders/easybuild-easyconfigs/pull/16007))
        * PyTorch 1.13.1 ([PR #17155](https://github.com/easybuilders/easybuild-easyconfigs/pull/17155) + [PR #17156](https://github.com/easybuilders/easybuild-easyconfigs/pull/17156))
      * changes
        * ...

### 2023a update of common toolchains

* see [PRs marked with `2023a` label](https://github.com/easybuilders/easybuild-easyconfigs/labels/2023a)
* using GCC 12.3.0 as a base
* [29 merged easyconfig PRs for easyconfigs using `GCCcore/12.3.0` as toolchain](https://github.com/easybuilders/easybuild-easyconfigs/pulls?page=1&q=is%3Apr+is%3Amerged+sort%3Aupdated-desc+12.3.0)
* Perl 5.36.1 with minimal set of extensions in [PR #17946](https://github.com/easybuilders/easybuild-easyconfigs/pull/17946)
    * extensions currently included in `Perl` can be moved to a new `Perl-bundle-CPAN` easyconfig?
* Python 3.11.3 with minimal set of extensions in [PR #17955](https://github.com/easybuilders/easybuild-easyconfigs/pull/17955)
  * currently also includes `virtualenv`, which maybe should be in a separate easyconfig?
    * extensions currently included in `Python` can be moved to a new `Perl-bundle-PyPI` easyconfig?
    * build tools like `poetry`, `hatchling`, etc. should be split off into separate easyconfigs, so they can be included only as build dependency?
* see also notes in https://github.com/easybuilders/easybuild/wiki/EasyBuild-5.0-working-group + https://hackmd.io/K1QhWGfdQWa2ZtlXlWVCCA
* we'll stay away from OpenMPI 5.0 for foss/2023a, and go with latest OpenMPI 4.x

### Q&A

* Åke: looking into Sagemath, large effort