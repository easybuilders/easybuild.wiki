# EasyBuild Maintainers Summit 2026

- when:
    - part 0/2: Fri 6 Feb 2026 16:00-17:30 CET
    - part 1/2: Mon 9 Feb 2026 14:00-16:30 CET
    - part 2/2: Thu 12 Feb 2026 14:00-17:00 CET
- via Zoom
- [notes of EasyBuild Maintainers Summit 2025](https://github.com/easybuilders/easybuild/wiki/Notes-from-EasyBuild-maintainer-summit-2025)
- dates for 2027:
    - Fri 5 Feb 2027, 14:00-16:00 CET
    - Mon 8 Feb 2027, 14:00-16:00 CET
    - Thu 11 Feb 2027, 14:00-16:00 CET

-------------------------------------------------------

## Fri 6 Feb 2025 (part 0/2)

attending: Åke, Alan, Davide, Bob, Mikael, Lara, Alex, Bart, Simon, Sam, Adam, Kenneth, Jasper

- Simon can't join on Monday, maybe on Thursday

### AI policy (draft) - Simon

- https://hackmd.io/gXwiTp8IRmCL9xihi-9LpA?view
- Simon seems most critical on AI
    - outright banning it doesn't seem practical
- first discuss internally
    - if maintainers are happy with it, put it up for public feedback through a docs PR
- main stance is to *not* force people to use LLMs in any way
    - using LLMs with EasyBuild should be clearly opt-in
- Adam: policy should have a version (with a changelog)
- contributions done with AI
    - should be declared?
        - will people actually do that?
    - diff. for PRs in easyconfigs and framework
        - impact in framework is way bigger compared to easyconfigs
        - diff. policy for framework in terms of # PRs / month, size/scope of PRs
- having an AI policy is partially about intent, make people think on how they use it
    - not only about the impact that use of AI may have
- should this also cover reviewing of PRs?
    - maintainer is expected to understand a PR when merging it (potentially with the help of AI?)
    - if problem becomes too big, we could start requiring multiple reviews per (framework) PR
        - which has a flip side w.r.t. keeping PRs easy to merge
- only for "significant" contributions
    - not when auto-complete is used
- no cases yet for "bad" contributions to EasyBuild through AI
- different policy for "trusted" contributors?
- concern should be about use of AI to do nefarious things
    - for example by injecting a malicious patch
- examples
    - https://github.com/ghostty-org/ghostty/blob/main/AI_POLICY.md
    - Clang AI policy
    - Gentoo: https://wiki.gentoo.org/wiki/Project:Council/AI_policy
        - issue template to declare use of AI: https://github.com/gentoo/gentoo/blob/master/.github/pull_request_template.md

### Common toolchains: two or one per year?

- pros
    - more focused effort, less PRs
    - several sites already skip either `<year>a` or `<year>b` toolchain
    - less confusion on what the `a` & `b` are about (alpha/beta?)
    - more choice w.r.t. GCC versions to use (decision is now made for us due to release cadence)
- cons
    - "stuck" to specific dependency version for longer due to one-dep-version-per-generation rule
    - problem for software with fast release cycle, like PyTorch?
    - maybe we need to be a little bit more conservative with picking up latest software versions (like Python)
- cadence
    - Åke doesn't care either way
    - Mikael has less of a concern with cadence, more with versioning scheme
        - `foss/2026.02` rather than `foss/2026`
        - leave door open for `foss/2026.12` if there's a need (avoid having to wait for `foss/2027.01`)
            - e.g. Python release which is way better
        - Kenneth: makes sense
        - Sam: agree with the idea, but don't use month
            - `foss/2026.1` (1st common toolchain in 2026), `foss/2026.2`, to keep things predictable
        - Simon: how to go from candidate toolchain to production toolchain?
            - `-dev` in version?
                - generic feature in framework
                - or flag them as experimental (in easyconfig), require option to install them
            - do we need to?
                - we rarely actually change toolchain definition
                - merging in `develop` isn't final, still has freedom to change things before release
- majority of maintainers is in favor for aiming for 1 common toolchain per year
    - 8 in poll in Slack (+ 1 neutral vote)
- majority of community is in favor for aiming for 1 common toolchain per year
    - 40 in poll in Slack (+ 2 neutral votes, 2 don't care, 4 thinking, 3 "other")
- Alex: more flexibility w.r.t. multiple dependency versions
    - easy to do locally, but hard to contribute back
    - done at VUB with PyTorch: users are encouraged to `module swap` between PyTorch versions
    - "generations" concept on top of common toolchain?
    - support for range of versions for dependency
        - like we do OpenSSL, Java
        - should allow for swapping between versions of same software (like PyTorch)
        - introduce more flexibility
        - Adam: lots of pressure to use very latest R/Bioconductor
            - tension with staying to upstream as close as possible
        - Alan: cfr. `depends_on_any` feature in Lmod
            - RPATH linking is a problem there
            - Alex: biggest motivation is for stuff that doesn't link (PyTorch, Python, R, ...)
    - Davide: there is room for loosing things up a bit, we're now quite strict
    - Simon: we don't know which tools researchers are going to combine
        - several sites configure Lmod to not allow auto-swap (UGent, BEAR, UYork, Micket)
- Åke: deeper hierarchical MNS may help?
- Adam: part of answer could be a more organised way of defining a new software stack version
    - wider list of software that we agree on that we should cover first
        - should include R (for Adam)
    - split the work across maintainers/contributors
    - Mikael does a lot of work on bringing up new toolchain versions
        - doesn't care about some stuff, or not familiar enough with some things
    - would also help to populate other toolchains (`intel`, `lfoss`, `NVHPC`)
    - `buildtools` idea (cfr. what Kurt does on LUMI)
        - https://github.com/Lumi-supercomputer/LUMI-SoftwareStack/blob/main/easybuild/easyconfigs/b/buildtools/buildtools-25.09.eb
        - isolate more from host OS (cfr. change in `sed` that broke building stuff on LUMI)
    - Micket's tagbot could mark "essential" `core` tools
        - to help focus reviewing/merging PRs
    - some way of organising the work
        - list in a HackMD
        - revise during EB conf call
- Alan's old PR may be helpful here: [framework #2784](https://github.com/easybuilders/easybuild-framework/pull/2784)

-------------------------------------------------------

## Mon 9 Feb 2025 (part 12)

attendees: Kenneth, Adam, Caspar, Sebastian, Sam, Davide, Åke, Adam, Jasper, Bart, Alex, Lara, Miguel

### Impact of EESSI on EasyBuild (positive & negative)

- positive impact
    - improved/new features
        - RPATH support, CUDA sanity check
        - native support for sysroot (helps The Alliance)
    - some maintainers more active through MultiXscale/EESSI
    - "deep" problem with a build, often has already come up in EESSI
        - different/active community looking into problems
        - are fixes being upstreamed back from EESSI to EasyBuild frequently enough?
            - some things may only be fixed in EESSI (like the custom hooks)
    - more attention to other CPU architectures (like Arm, ...)
- negative impact?
    - some confusion on the side of users
        - due to then naming "clash"
        - counter this with a small docs page
            - "How is EESSI different from EasyBuild" (and vice versa)
        - avoid perception that EESSI is replacing EasyBuild
- maintainers not involved in EESSI don't see any significant negative impact on EasyBuild
- notes
    - inconsistent ways of determining which dependencies are available (taking into account filtered/external dependencies)
        - there should be a clear unique way to check whether a particular dep is used

### Merge sprints

- During last EasyBuild maintainers Summit, we had ~1,000 open easyconfig PRs
    - Now ~600, partially thanks to merge sprints (4 in 2025: June/Aug/Oct/Dec)

### Adopting EESSI bot for testing EasyBuild contributions

- only needs `bot/build.sh` script in easyconfigs repo
- initially on `jsc-zen3`
    - in same configuration as now (Zen3 + A100)
        - can be expanded with some Intel VMs
        - maybe H100 GPUs (in combination with Intel Sapphire Rapids)
        - maybe access to additional hardware via JSC AI Factory (Arm, Blackwell GPUs)
    - later also on dedicated Slurm cluster in AWS
        - using sponsored credits for EESSI
        - can give more people access to manage this bot

### Testing on top of EESSI & on Arm

- testing of easyconfigs PRs on top of EESSI (on Arm CPUs)
    - doesn't need to block easyconfigs PR, but could be an early warning sign
- different tiers of platforms, policy on how to deal with test failures, ...

### Keeping up with contributions

- not much progress w.r.t. cleaning up old issues
    - offputting for potential contributors
- most maintainers filter away GitHub notifications
- dedicated "hackathon" sessions to clean up issue backlog
    - solicit help from community, give more people triage rights
- different types of issues
    - questions
    - problem reports
    - feature requests
    - labelling as partial answer
        - `maintainer` label?
    - separate channel in Slack for maintainers + active contributors?
        - good place to raise issues if you can't handle them yourself?
        - similar to `#merge-sprint` channel
- directing things to specific people won't work, people are busy
- make it clear who focuses and which part of EasyBuild: framework/easyblocks/easyconfigs/...
    - frequent meetings to identify things worth looking into
    - some voting mechanism
        - 'shortlist' label
    - make this part of EasyBuild conf calls?


### Unit tests

- would be better to use `pytest`

### Roadmap to EasyBuild 6.0

- gap between major releases
    - v4.0: Sept'19, v5.0: Mar'25
- ETA: spring 2027
- breaking changes
    - whatever is deprecated now
    - require Python 3.9+
        - maybe even more aggressive, like Python 3.11+
        - `uv` is a very capable escape hatch
            - should update docs to make that a recommended installation procedure
            - also makes use of `rich` easier (`sagecipher`, `GitPython`)
    - reset Slurm environment ([issue #4434](https://github.com/easybuilders/easybuild-framework/issues/4434)), enabled by default (provide a way to opt-out)
        - unset `$SLURM_*` (but keep like `$SBATCH_RESERVATION`)
        - option to keep some things
        - do it *after* `eb --job` does it's job
- deprecate stuff
    - only allow SHA256 checksums, deprecate everything else
    - `source_tmpl` key in extensions
- features
    - consistent naming of easyconfig parameters, configuration options, etc.
        - without breaking changes, only deprecating old names
        - consistent names for easyconfig parameters done (in framework, not easyblocks)
        - consistent naming in configuration options maybe only done in new CLI for EB?
            - tool to convert from old to new
    - alternative modern CLI (based on [Typer](https://pypi.org/project/typer/))
        - install (optional) deps as part of `EasyBuild` easyconfig
        - also supports configuration via environment variables & conf. files
        - subcommands
            - too many configuration options
            - Davide already have a draft implementation of this
            - `eb pr` (or `eb git`)
            - `eb foo.eb` vs `eb install foo.eb`?
            - there should be "global" help (like `eb --help-all`)
            - `eb search` to replace to `eb --search`
        - play hardball, drop old CLI, make this an actual breaking change
        - Davide:
            - CLICK cli wrapping around existing argparse one https://github.com/easybuilders/easybuild-framework/pull/4961
            - CLICK native cli with subcommands WIP https://github.com/easybuilders/easybuild-framework/compare/develop...Crivella:cli2
    - Make generic EasyBlock usable to install software ([framework PR #4531](https://github.com/easybuilders/easybuild-framework/pull/4531))
        - can be done without breaking changes, but very "core" to EasyBuild, so makes sense to do this in major release
    - [idea] Single installdir mode for easystacks (install multiple easyconfigs in the same installation folder)
        - single module file, single install directory, like a bundle of components but with existing easyconfigs;
        - Alex has been prototyping this, motivated by bioinformatics tools;
        - can be done so it's transparant so this module can be used as a dependency;
        - helps to avoid excessively long values in `$PYTHONPATH`, `$PATH`, ... (`$MANPATH` is already a problem);
        - looks simple, but actually needs changes very deep in framework...
        - The Alliance has already been doing this in their compat layer (way more than EESSI does) using Gentoo Prefix
    - [idea] Sandbox mode (stop depending on shit in the host system)
        - recent tools to put AI agents under control could maybe help here
            - https://github.com/lukehinds/nono
            - https://github.com/landlock-lsm/island
        - bootstrap away from OS, starting with GCCcore
            - overlap with EESSI?
            - why not just use a build containers
        - bulk of effort here is in easyconfigs, not in framework?
    - add a little bit of color to trace output
        - requires some shuffling between modules
        - Davide: Maybe https://github.com/easybuilders/easybuild-framework/compare/develop...Crivella:feature-print_colorize
    - Entrypoints ([framework PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918))
        - proper plugins for EasyBuild
        - better way to do hooks & including easyblocks, etc.
        - is basically ready now...
        - `pip install` of hooks to modify EasyBuild
        - see also https://github.com/easybuilders/easybuild-docs/pull/331
        - making it more general would require more work, may required breaking changes
    - A generic way to have `configopts` in easyconfigs override those set by easyblocks (or have `postconfigopts`?)
        - also: easyconfig parameters listed by `eb -a` should also have impact (not silently ignored)
        - avoid "hacking" like:
          ```python
          configopts = '#'
          configure_cmd = "bart goes here"
          ```
        - some easyblocks already have a good mechanism for this, should be moved up into framework
    - bulk `module load` (by default) instead of loading each (build) dependency separately
        - not so easy in HMNS context (for toolchain)
            - can only do bulk load for module naming schemes where it's OK to do so (like `EasyBuildMNS`)
        - `$MODULEPATH` changes are only fully done when Lmod completes
            - especially when user-installed modules are involved
        - does Lmod preserve load order as if the `load`s were done separately?
            - cfr. shadowing of Python packages
        - should work for both Lmod & Environment Modules
    - [idea] `--skip --rebuild` needs a nicer command line option name. (Mikael)
    - [idea] `--skip --rebuild` for Bundles. Keep track of existing "components" via some json file. (Mikael)
    - [idea] Remove global state changes in easyblocks (`chdir`, `os.setenv`) to make them "thread safe" (and possible parallel) (Mikael)
    - [idea] easier way to determine what installed easyconfigs have had bugfixes/enhancements/etc since installation (e.g. extra extensions/components, security patches, ...)?


-------------------------------------------------------

## Thu 12 Feb 2025 (part 2/2)

attendees: Kenneth, Alan, Mikael, Jasper, Åke, Davide, Lara, Sam, Bart, Caspar, Alex, Adam, Sebastian

### Governance

- interim Steering Committee
    - see https://docs.easybuild.io/governance/
- partially inspired by idea to make EasyBuild an HPSF project

### HPSF

- https://hpsf.io
- intention is to make EasyBuild an HPSF project
- requires becoming a Linux Foundation Europe
    - Ghent University would need to hand over trademark to LF
- EasyBuild would a "core" project in HPSF (highest level), just like (only) Spack
    - expectation to join TAC meetings, binding vote

### Roadmap

- how to work towards 6.0 (`6.0.x` branch?)
- score
    - 1: we don't really want this
    - 5: don't care
    - 6: OK I guess
    - 7: yes please
    - 8: really want this
    - 9: we need it yesterday
- set priorities for breaking changes & features we discussed 
  *(`*[...]*` indicates that *implementation* requires v6.0)*
    - `*[breaking]*` require Python 3.9+ `[score: 9]`
        - maybe even Python 3.11+ `[score: 8]`
            - benefits: better type hints, tomllib, performance of Python itself
        - Python 3.12+ would be more trouble (RIP `distutils`)
        - `uv` makes it very easy to adopt a new Python
        - **amount of work required: couple of hours** (incl. docs)
    - `[breaking]` unset `$SLURM_*` environment variables in build environment `[score: 7]`
        - on by default, with opt-out mechanisms, also have `allowlist`
        - our bots should definitely use this
        - main motivator here is running EasyBuild in Slurm interactive job (`srun`)
        - should also apply to interactive debug shell (but that should already be the same)
        - **amount of work required: couple of hours** (unless there's unexpected fallout)
    - `[deprecate]` any type of checksums except for SHA256 `[score: 9]`
        - MD5 is already deprecated (so will no longer be supported in EB6), so are the others?
            - see `compute_checksum`
        - deprecate in EB 6.0, drop support in EB 6.2
    - `[deprecate]` `source_tmpl` in extensions `[score: 9]`
        - deprecate in 5.x, drop support in 6.0
        - and allow `sources` to be a string value
    - `*[feature/breaking?]*` modern CLI based on Click/Typer `[score: 7]`
        - do we drop the old CLI, to make this easier to maintain going forward?
            - would be required when using subcommands
        - **amount of work required:**
            - relatively easy if we only want Click-based CLI with nice auto-completion (see Davide's PR)
            - more work if we want subcommands: **days/weeks of work**
                - designing new CLI
                - implementation
                - working group to get organised: Davide, Kenneth, Alex
            - Typer doesn't bring much extra on top of Click
                - colors with Click also possible via RichClick
    - `[feature]` consistent naming of easyconfig parameters (incl. easyblocks), templates, constants, toolchain options `[score: 9]`
        - framework basically done
        - easyblocks TODO
        - map new names to old names (in 5.x)
            - already start using these in new easyconfigs
            - require that use in easyconfig PRs when whole renaming exercise is done
        - 6.0:
            - map (deprecated) old names to new names
        - tooling to help with renaming in easyconfigs (& easyblocks)
            - make `eb --copy-ec` aware
            - see also `--fix-deprecated-easyconfigs` (?) option
        - **amount of work: weeks/months**
        - toolchain options
            - `cstd` => `c_std`, `cxx_std`
            - `lowopt` & co => `opt_level: 'low', 'medium', 'high'`
        - working group: Jasper, Åke, Kenneth, Davide
    - `*[feature]*` consistent naming of configuration options  `[score: 9]`
        - along with modern CLI (see above)
        - incl. tool to convert from current configuration style
    - `[feature]` consistent naming of other things (templates, constants, ...) `[score: 9]`
        - see https://github.com/easybuilders/easybuild-framework/issues/4464
        - see easyconfig parameters (see above)
    - `*[feature]*` make generic `EasyBlock` usable to install software `[score: 9]`
        - not breaking, but goes into very core of framework, so "risky"
        - effort: PR open already, to be freshened up => limited effort
            - https://github.com/easybuilders/easybuild-framework/pull/4531
        - who: Alex
        - keep PR open until we're in final phase towards EasyBuild 6.0 (early 2027)
    - `[feature]` single install dir mode for easystacks `[score: 6]`
        - owner: Alex
        - opt-in feature
        - similar to `Bundle` easyconfig, but just a bunch of easyconfigs installed in same install directory (single module file)
        - implementation can perhaps be intrusive
        - impact of `postinstallcmds`, like symlinking of dirs
            - some easyconfigs may not be compatible with this "mode"
    - `[fix]` solve problems with easystacks `[score: 7.5]`
        - combination with `--job`
            - having options for specific entries make this difficult
            - maybe collapse entries without options into a single session
            - prevent re-submitting same builds + set dependencies
        - required effort: days
    - `[feature]` create easystack file from existing installation tree `[score: 6]`
        - filter out common dependencies
        - timestamp aware?
        - important things first (like toolchain, Python, ...)
        - unclear how to design/implement this, large effort
        - does not need to be in effort towards EasyBuild 6.0
    - `[feature]` sandbox mode `[score: 4]`
        - avoid that stuff built with EasyBuild picks up stuff from host OS
        - could perhaps lead to not requiring compat layer as EESSI has it
    - `[feature]` color in trace output `[score: 6.5]`
        - request by Sam
        - see [Davide's branch](https://github.com/easybuilders/easybuild-framework/compare/develop...Crivella:easybuild-framework:feature-print_colorize)
        - Åke: support for mapping colors according to different color scheme
    - `[feature]` support for using entrypoints ([framework PR #4918](https://github.com/easybuilders/easybuild-framework/pull/4918)) `[score: 7.5]`
        - doesn't need to wait until 6.0
        - PR already open by Davide, so low effort
    - `[feature]` generic way to let easyconfig parameter values in easyconfigs override those set by easyblocks  `[score: 6]`
        - request by Bart
        - doesn't require 6.0, can be done opt-in at any point in a backwards-compatible way
        - make setting of easyconfig parameters in EasyBlock a no-op
        - ```python
          i_am_in_control_for = ['configopts']
          configopts = ...
          ```
        - dual-purpose nature of `{config,buildopts,install}opts`
            - easyblock should control `self.configure_opts`, not change value of `self.cfg['...']`
            - `configure_opts` easyconfig parameter in easyconfig file
                - so easyblocks don't take into account what's already set, just do a hard update of whatever is already there
            - combo of both being used in the end
        - big effort, maybe even post-6.0 ?
            - needs a proof-of-concept (Bart)
    - `[feature]` bulk module load (improved performance) `[score: 9]`
        - see [framework PR #5114](https://github.com/easybuilders/easybuild-framework/pull/5114), but that's just the very first (small) step
        - real fix would be caching build environments and more quickly restoring (avoiding calls to Lmod)
        - doesn't require 6.0, can be done at any point
        - owners: Kenneth, Mikael
    - `[feature]` nicer CLI option for `--skip --rebuild` `[score: 7]`
        - low effort, can be done at any point
        - `--install-missing-extensions`
        - deprecate `--skip --rebuild` combo in 6.0?
    - `[feature]` `--skip --rebuild` for bundles `[score: 6]`
        - drop some metadata in install dir, use that when requested to install additional components/extensions (even without a module file present)
        - owner: Mikael
    - `[feature]` remove global state changes in easyblocks (`chdir`, `os.setenv`) to make them "thread safe" `[score: 7]`
        - don't use `os.setenv`, build up the environment and pass it into `run_shell_cmd` via `env=`
        - would help to benefit from GIL-less Python?
        - implement blocklist so calls to functions like `chdir`/`setenv` & co would not be allowed
        - enhance `run_shell_cmd` to accept context passed down from easyblock
        - large effort, we can start exploring how difficult it would be to work towards that
        - probably difficult to achieve for EasyBuild 6.0, goal for EasyBuild 7.0?
    - `[feature]` easier way to determine what installed easyconfigs have had bugfixes/enhancements/etc since installation `[score: 8]`
        - keep track of metadata, verify checksum of easyconfigs?
        - naive way would be only looking at easyconfig itself (+ "top" easyblock that was used)
            - flag if extra patches was used
        - ```
          $ eb --what-changed GCC-12.3.0.eb
          {GCC-12.3.0.eb}
          1 extra patch: fixed.patch
          2 extra deps: foo, bar
          easyblock has changed
          hooks have changed
          
          {GCCcore-12.3.0.eb}
          ...
          ```
          - also recursively
          - bump revision in easyconfigs when they're touched
    - `[feature]` a way to mark dependencies as "optional", so that sites can more easily opt to prefer minimal/full installations `[score: 6]`
        - (Jasper)
        - mark dep as optional, still include by default, provide way to opt-out (in case of trouble with installing that dependency)
        - ```python
          deps = [
              ...
          ]
          # these can be excluded, but there may be fallout
          # eb --without-optional-deps=foo (not same as --filter-deps=foo, which is *global*)
          optional_deps = {
              # opt-out via --without-optional-deps
              'True': [
                  ('foo', '1.2.3'),
              ]
              # opt-in via --with-optional-deps
              'False': [
                  ('bar', '2.3.4'),
              ]
          ]
          ```
          - if B has optional dep on C, but A depends on B and only works if B has C as dep => trouble (but through opt-in footgun)
          - sanity check commands may be troublesome
  - `[change]` stop printing environment variables at log info level
      - bug fix in EasyBuild 5.x
      - only when `--debug` is used (or only with `--devel`?)
      - separate `--log-env-changes` configuration setting?
      - very verbose logging also for Perl module installations

### Online EasyBuild tutorial

- most recent is the 1h intro tutorial in EESSI webinar series (May 2025)
    - https://www.eessi.io/docs/training-events/2025/webinar-series-2025Q2/#introduction-to-easybuild
- May-June 2026?
- multiple (short) sessions?


### Containers (Adam)

- Do we still care about support for building containers with EasyBuild?
    - https://docs.easybuild.io/containers/
    - Occasionally a new user appears and wants to use this, usually bumping against problems arising from neglect
    - CI checks this feature, so should still work, but it's not actively developed
    - is it useful? should we deprecate it?
    - add warning that this is not actively maintained (in docs, when `--container` option is used)
        - an issue where people can report that they're still using this
    - The Alliance has a generic easyblock that uses Apptainer for this: https://github.com/ComputeCanada/easybuild-easyblocks/blob/2023/easybuild/easyblocks/generic/apptainer.py, https://github.com/ComputeCanada/easybuild-easyconfigs/blob/computecanada-main/easybuild/easyconfigs/q/QIIME2/QIIME2-2024.10.eb
    - we can have a docs page that explains on how to use EasyBuild in a container image
    - could have feature in EasyBuild to do system-wide installations (in a container)
- Ought we to make the containers provided for building modules with EasyBuild a bit more official?
    - https://github.com/easybuilders/easybuild-containers
    - used by some people to test in specific OS
    - plan is to dogfood these for testing EasyBuild contributions
    - there should be a weekly cron for OS versions that are still "active" to rebuild those images

### Checksums & bundles

- (Micket)
- make checksums always top-level when injected
- proper dict rather than list-of-dicts
    - required code is already there (cfr. support for `checksums.json`)
- sanity check on type of value for `checksums` is getting in the way here
    - if that check is disabled for `checksums`, then it just works?
- we can move on this in EasyBuild 5.x, probably doesn't require EasyBuild 6.0