[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)

More information about Sprints is available from: https://github.com/ansible/community/tree/master/SPRINTS.md

The scope of these Sprints is currently based on [open module issues, excluding features or PRs](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+label:module+-label:needs_info+-label:feature_idea).

# Sprint 2
**2017-09-19 19:00 UTC**
## Collaborators
- Jon Hawkesworth (@jhawkesworth)
- Dag Wieers ([[@dagwieers]])
- Bob Tanner (@basictheprogram)
- Noah Sparks (@nwsparks)
- hdms@Freenode
## Location
On the #ansible-windows IRC channel, but we plan to use BlueJeans !
## Scope
- Issues to review (picked to be easyish to test and likely of interest to many users)
  - **[win_acl](https://github.com/ansible/ansible/issues?q=is:issue+is:open+win_acl) -- 1**
    - ~[issue #25475](https://github.com/ansible/ansible/issues/25475) by @philicious --
      *wontfix*~
  - **[win_nssm](https://github.com/ansible/ansible/issues?q=is:issue+is:open+win_nssm) -- 3**
    - [issue #25265](https://github.com/ansible/ansible/issues/25265) by @5f6b3fb8 --
      *[[@dagwieers]] will refactor*
    - [issue #20625](https://github.com/ansible/ansible/issues/20625) by @strangeman --
      *[[@dagwieers]] will refactor*
    - [issue #20032](https://github.com/ansible/ansible/issues/20032) by @caveman-dick --
      *[[@dagwieers]] will refactor*
  - **[win_service](https://github.com/ansible/ansible/issues?q=is:issue+is:open+win_service) -- 2**
    - [issue #24098](https://github.com/ansible/ansible/issues/24098) by @sm4rk0 --
      *needs_contributor*
    - ~[issue #20505](https://github.com/ansible/ansible/issues/20505) by [[@dagwieers]] --
      fixed by [#30588](https://github.com/ansible/ansible/pull/30588)~
  - **[win_user](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_user) -- 2**
    - [issue #24884](https://github.com/ansible/ansible/issues/24884) by @garymcwilliams --
      *needs_info, cannot reproduce*
    - ~[issue #20369](https://github.com/ansible/ansible/issues/20369) by [[@dagwieers]] --
      *resolved_by [#28402](https://github.com/ansible/ansible/issues/28402)*~
  - **[win_chocolatey](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+-label:needs_info+-label:feature_idea+win_chocolatey) -- 6**
    - ~[issue #29072](https://github.com/ansible/ansible/issues/29072) by @basictheprogram --
      *closed (fixed by using become or a scheduled task)*
    - [issue #27155](https://github.com/ansible/ansible/issues/27155) by @lioramilbaum --
      *@jhawkesworth documentation PR: [#31085](https://github.com/ansible/ansible/pull/31085)*
    - [issue #26385](https://github.com/ansible/ansible/issues/26385) by @CFSworks --
      *@jhawkesworth documentation PR: [#31085](https://github.com/ansible/ansible/pull/31085)*
    - [issue #23863](https://github.com/ansible/ansible/issues/23863) by @yop190 --
      *needs_info*
    - [issue #22660](https://github.com/ansible/ansible/issues/22660) by @johnboy2 --
      *@jhawkesworth documentation PR: [#31085](https://github.com/ansible/ansible/pull/31085)*
    - [issue #22272](https://github.com/ansible/ansible/issues/22272) by @basictheprogram --
      *needs_info, @basictheprogram reports this as fixed now*

## Post mortem  [Windows Sprint 2 Post Mortem](https://github.com/ansible/community/wiki/Windows---Sprint-2-post-mortem)

# Sprint 1
**2017-07-04 19:00 UTC**
## Collaborators
- Jon Hawkesworth (@jhawkesworth)
- Trond Hindenes (@trondhindenes)
- Dag Wieers ([[@dagwieers]])
- John Barker (@gundalow)
- Richard Levenberg (@richardcs)
- Jordan Borean (@jborean93)
- Bob Tanner (@basictheprogram)
## Location
On the #ansible-windows IRC channel, but we plan to use BlueJeans !
## Scope
- Review easy-to-test issues
  - **[win_regedit](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_regedit) -- 6**
    - ~[issue #26409](https://github.com/ansible/ansible/issues/26049) by @trigger305 --
      fixed by [#26415](https://github.com/ansible/ansible/pull/26415)~
    - ~[issue #23677](https://github.com/ansible/ansible/issues/23677) by @xingshao-ye --
      fixed in [#20599](https://github.com/ansible/ansible/pull/20599)~
    - [issue #20123](https://github.com/ansible/ansible/issues/20123) by @you-n-g --
      *needs_contributor*
    - ~[issue #19213](https://github.com/ansible/ansible/issues/19213) by @chrwen-omicron --
      fixed by [#26468](https://github.com/ansible/ansible/pull/26468)~
    - ~[issue #18883](https://github.com/ansible/ansible/issues/18883) by @jmighion --
      fixed by [#26468](https://github.com/ansible/ansible/pull/26468)~
    - ~[issue #18880](https://github.com/ansible/ansible/issues/18880) by @jmighion --
      fixed by [#26468](https://github.com/ansible/ansible/pull/26468)~
  - **[win_shortcut](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_shortcut) -- 1**
    - ~[issue #24494](https://github.com/ansible/ansible/issues/24494) by @dagwieers --
      fixed by [#26533](https://github.com/ansible/ansible/issues/26533)~
  - **[win_chocolatey](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_chocolatey) -- 10**
    - ~[issue #25516](https://github.com/ansible/ansible/issues/25516) by @nmulvihill --
      fixed by [#26523](https://github.com/ansible/ansible/pull/26523)~
    - ~[issue #25393](https://github.com/ansible/ansible/issues/25393) by @maxim0r  --
      fixed by [#26416](https://github.com/ansible/ansible/pull/26416)~
    - ~[issue #15018](https://github.com/ansible/ansible/issues/25018) by @basictheprogram --
      fixed by [#26417](https://github.com/ansible/ansible/pull/26417)~
    - [issue #24569](https://github.com/ansible/ansible/issues/24569) by @ferventcoder --
      *needs_contributor*
    - ~[issue #24333](https://github.com/ansible/ansible/issues/24333) by @chrisvire --~
    - ~[issue #22892](https://github.com/ansible/ansible/issues/22892) by @basictheprogram --
      *closed*~
    - ~[issue #21886](https://github.com/ansible/ansible/issues/21886) by @ptemplier --
      fixed by [#22515](https://github.com/ansible/ansible/pull/22515)~
    - ~[issue #21873](https://github.com/ansible/ansible/issues/21873) by @basictheprogram --
      bug_resolved~
    - ~[issue #21538](https://github.com/ansible/ansible/issues/21538) by @mvleandro --
      *needs_info*~
    - ~[issue #19725](https://github.com/ansible/ansible/issues/19725) by @leynos --
      fixed by [#19725](https://github.com/ansible/ansible/pull/27812)~
  - **[win_robocopy](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_robocopy) -- 2**
    - [issue #25302](https://github.com/ansible/ansible/issues/25302) by @davidhulick -- 
      may need retesting with [#25410](https://github.com/ansible/ansible/pull/25410)
    - ~[issue #23183](https://github.com/ansible/ansible/issues/23183) by @leonidlee --
      fixed by [#25410](https://github.com/ansible/ansible/pull/25410)~
  - **[win_file](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_file) -- 1**
    - ~[issue #25278](https://github.com/ansible/ansible/issues/25278) by @suryajak --
      fixed by [updating docs](https://github.com/ansible/community/wiki/Windows:-documentation)~