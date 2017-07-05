More information about Sprints is available from: https://github.com/ansible/community/tree/master/SPRINTS.md

# 2017-07-04 19:00 UTC: Sprint 1
## Collaborators
- Jon Hawkesworth (@jhawkesworth)
- Trond Hindenes (@trondhindenes)
- Dag Wieers (@dagwieers)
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
       [#26412](https://github.com/ansible/ansible/pull/26412)
       [#26415](https://github.com/ansible/ansible/pull/26415)~
    - ~[issue #23677](https://github.com/ansible/ansible/issues/23677) by @xingshao-ye --
      fixed in [#20599](https://github.com/ansible/ansible/pull/20599)~
    - [issue #20123](https://github.com/ansible/ansible/issues/20123) by @you-n-g --
      (*needs_contributor*)
    - [issue #19213](https://github.com/ansible/ansible/issues/19213) by @chrwen-omicron --
      [#26412](https://github.com/ansible/ansible/pull/26412)
    - [issue #18883](https://github.com/ansible/ansible/issues/18883) by @jmighion --
      (jborean93 will also integrate a fix for this in his rewrite)
    - [issue #18880](https://github.com/ansible/ansible/issues/18880) by @jmighion --
      [#26412](https://github.com/ansible/ansible/pull/26412)
  - **[win_shortcut](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_shortcut) -- 1**
    - [issue #24494](https://github.com/ansible/ansible/issues/24494) by @dagwieers --
      (dagwieers will implement option 2)
  - **[win_chocolatey](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_chocolatey) -- 9**
    - ~https://github.com/ansible/ansible/issues/25393
      (dagwieers) -- [#26416](https://github.com/ansible/ansible/pull/26416)~
    - ~https://github.com/ansible/ansible/issues/25018
      (dagwieers) -- [#26417](https://github.com/ansible/ansible/pull/26417)~
    - https://github.com/ansible/ansible/issues/24569 (*needs_contributor*)
    - https://github.com/ansible/ansible/issues/24333
    - https://github.com/ansible/ansible/issues/22892 (*needs_info*)
    - https://github.com/ansible/ansible/issues/21886 (*needs_contributor*)
    - https://github.com/ansible/ansible/issues/21873 (can be closed ?)
    - https://github.com/ansible/ansible/issues/21538 (*needs_info*)
    - https://github.com/ansible/ansible/issues/19725 (*needs_contributor*, **easy_fix**)
  - **[win_robocopy](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_robocopy) -- 2**
    - https://github.com/ansible/ansible/issues/25302
      (may need retesting with [#25410](https://github.com/ansible/ansible/pull/25410))
    - ~https://github.com/ansible/ansible/issues/23183 --
      fixed in [#25410](https://github.com/ansible/ansible/pull/25410)~
  - **[win_file](https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:windows+win_file) -- 1**
    - https://github.com/ansible/ansible/issues/25278
      (dagwieers will document this)