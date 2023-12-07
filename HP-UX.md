[![GitHub hpux issues](https://img.shields.io/github/issues/ansible/ansible/hpux.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:hpux)
[![GitHub hpux PRs](https://img.shields.io/github/issues-pr/ansible/ansible/hpux.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:hpux)
[![HP-UX pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/429.svg?label=pinboard+update)](https://github.com/ansible/community/issues/429)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).
# HP-UX Working Group
*The HP-UX Working Group collaborates on HP-UX and HP-UX-related technologies in Ansible.*

## News
- HP-UX works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the HP-UX-specific support in Ansible.**
- We have [an HP-UX pinboard](https://github.com/ansible/community/issues/429), subscribe to it to stay informed!
- There is no automated testing infrastructure for HP-UX yet, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every HP-UX module.

## Community
| Name             | GitHub (+ IRC)                                  | Role       | Affiliation     |HW?|
|:-----------------|:------------------------------------------------|:-----------|:----------------|---|
| Brian Coca       | [bcoca](https://github.com/bcoca)               | Reviewer   | Red Hat/Ansible |   |
| David X. Messer  | [davx8342](https://github.com/davx8342)         | Reviewer   |                 |yes|
| Dag Wieers       | [dagwieers](https://github.com/dagwieers) / dag | Supporting | Independent     |no |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Ideas
- Ideas for new HP-UX-specific modules ?
- Fixes to existing modules to add HP-UX support ?
- Improvements to HP-UX facts ?

## Action plan

### v2.8 release
- Add HP-UX documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)
- Add missing integration tests to existing modules:
  - [swdepot](https://docs.ansible.com/ansible/devel/modules/swdepot_module.html) -- @dagwieers
    [#51106](https://github.com/ansible/ansible/pull/51106)
- Add `ansible_pkg_mgr: swdepot` to HP-UX facts gathering
  ~[#51411](https://github.com/ansible/ansible/pull/51411)~
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:hpux]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:hpux]]

## Links
- [Managing HP-UX using Ansible](https://theargo.io/post/ansible_on_hp_ux_11_dot_31/)