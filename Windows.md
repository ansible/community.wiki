THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

## [ansible.windows](https://github.com/ansible-collections/ansible.windows/)

[![GitHub ansible.windows issues](https://img.shields.io/github/issues/ansible-collections/ansible.windows.svg)](https://github.com/ansible-collections/ansible.windows/issues?q=is:open+is:issue)
[![GitHub ansible.windows PRs](https://img.shields.io/github/issues-pr/ansible-collections/ansible.windows.svg)](https://github.com/ansible-collections/ansible.windows/issues?q=is:open+is:pr)



## [community.windows](https://github.com/ansible-collections/community.windows/)

[![GitHub community.windows issues](https://img.shields.io/github/issues/ansible-collections/community.windows.svg)](https://github.com/ansible-collections/community.windows/issues?q=is:open+is:issue)
[![GitHub community.windows PRs](https://img.shields.io/github/issues-pr/ansible-collections/community.windows.svg)](https://github.com/ansible-collections/community.windows/issues?q=is:open+is:pr)

[![Windows agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/644.svg?label=agenda+update)](https://github.com/ansible/community/issues/644)
[![Windows pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/208.svg?label=pinboard+update)](https://github.com/ansible/community/issues/208)

# Windows Working Group
*The Windows Working Group collaborates on Windows and Windows-related technologies in Ansible.*

## News
- We have [[a list of ideas|Windows: community plan]] and [[a progress tracker|Windows: progress tracker]] on this Wiki.
- From time to time we do [[sprints|Windows: sprints]] to help fight the growing issue and PR queue.
- Regularly-scheduled IRC meetings for the Windows Working Group have been discontinued. Join project discussions at https://forum.ansible.com/ and on individual issues/PRs for the projects linked above.


## Community
|Name                   |GitHub (+ IRC)                                              |Role      |Affiliation     |
|:----------------------|:-----------------------------------------------------------|:---------|:---------------|
|**Jordan Borean**      |[jborean93](https://github.com/jborean93)                   |Lead      |Red Hat/Ansible |
|**Matt Davis**         |[nitzmahone](https://github.com/nitzmahone)                 |Lead      |Red Hat/Ansible |
|Brian Scholer          |[briantist](https://github.com/briantist)                   |Member    |Independent     |
|Igor Turovsky          |[iturovsky](https://github.com/iturovsky)                   |Member    |Independent     |
|John Hawkesworth       |[jhawkesworth](https://github.com/jhawkesworth)             |Emeritus  |Independent     |
|Trond Hindenes         |[trondhindenes](https://github.com/trondhindenes)           |Emeritus  |Independent     |
|Shachaf Goldstein      |[ShachafGoldstein](https://github.com/ShachafGoldstein)     |Emeritus  |Independent     |
|Dag Wieers             |[dagwieers](https://github.com/dagwieers) / dag             |Emeritus  |Independent     |
|Klaus Frank            |[agowa338](https://github.com/agowa338)                     |Emeritus  |Independent     |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Meetings
If you want to bring up an issue, a review-request or a PR to discuss on the meeting, just put it on [the meeting agenda](https://github.com/ansible/community/labels/windows).

Archived meeting minutes and logs are available
[by channel](https://meetbot.fedoraproject.org/sresults/?type=channel&group_id=ansible-windows) or
[by team](https://meetbot.fedoraproject.org/sresults/?type=team&group_id=windows_working_group).


## Community effort (help welcome !)
- Help with Windows issues in [ansible-core](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows), [ansible.windows](https://github.com/ansible-collections/ansible.windows/issues?q=is:open+is:issue), or [community.windows](https://github.com/ansible-collections/community.windows/issues?q=is:open+is:issue)  --  *reproduce, interact, fix/close*
- Review Windows Pull Requests in [ansible-core](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:windows), [ansible.windows](https://github.com/ansible-collections/ansible.windows/pulls?q=is:open+is:pr), or [community.windows](https://github.com/ansible-collections/community.windows/pulls?q=is:open+is:pr)  --  *review, feedback*
- Add integration tests to all Windows modules --
  [progress](https://github.com/ansible/community/wiki/Windows:-progress-tracker#missing-integration-tests)
- Add idempotency and check-mode to all Windows modules  --
  [progress](https://github.com/ansible/community/wiki/Windows:-progress-tracker#missing-idempotency)
- Windows feature parity with equiv. Python modules  --
  [progress](https://github.com/ansible/community/wiki/Windows:-progress-tracker#feature-parity-with-python-modules)
- Add diff support to Windows modules  --
  [progress](https://github.com/ansible/community/wiki/Windows:-progress-tracker#missing-diff-support)

## TODO
- Implement WinRM connection parameters (and general Windows options) to Ansible config --
  [#153 (comment)](https://github.com/ansible/community/issues/153#issuecomment-303340639)
- List new/missing facts from win_setup and make a plan --
  [#153 (comment)](https://github.com/ansible/community/issues/153#issuecomment-312738930)
- Implement a solution for updating facts from modules in a more granular fashion.

## Roadmap
You can find roadmaps at [Roadmaps](https://github.com/ansible/ansible-documentation/blob/devel/docs/docsite/rst/roadmap/).
