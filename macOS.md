[![GitHub macos issues](https://img.shields.io/github/issues/ansible/ansible/macos.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:macos)
[![GitHub macos PRs](https://img.shields.io/github/issues-pr/ansible/ansible/macos.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:macos)
[![macOS pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/432.svg?label=pinboard+update)](https://github.com/ansible/community/issues/432)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# macOS Working Group
*The macOS Working Group collaborates on macOS and macOS-related technologies in Ansible.*

## News
- macOS works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the macOS-specific support in Ansible.**
- We have [a macOS pinboard](https://github.com/ansible/community/issues/432), subscribe to it to stay informed!

## Community
|Name                |GitHub (+ IRC)                                            |Role      |Affiliation     |
|:-------------------|:---------------------------------------------------------|:---------|:---------------|
|Abhijeet Kasurde    |[akasurde](https://github.com/akasurde)                   |Reviewer  |Red Hat/Ansible |
|Kyle Benson         |[kyleabenson](https://github.com/kyleabenson) / kbenson   |Reviewer  |Red Hat         |
|Chris Short         |[chris-short](https://github.com/chris-short) / ChrisShort|Member    |Red Hat         |
|Martin Migasiewicz  |[martinm82](https://github.com/martinm82)                 |Reviewer  |Independent     |
|Gijs Key            |[gmkey](https://github.com/gmkey)                         |Reviewer  |Independent     |
|Jeff Geerling       |[geerlingguy](https://github.com/geerlingguy)             |Member    |Red Hat/Ansible |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Ideas
- Add **See Also** sections to macOS modules referring related modules and websites
- Add macOS documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)
- Fixes to existing modules to add macOS support
- Improvements to macOS-specific facts
- Move macOS-specific modules to its own directory structure (e.g. *system/macos/* and *packaging/macos/*)

## Action plan

### v2.8 release
- New macOS modules:
  - **homebrew_bundle** -- @danieljaouen
    [#46401](https://github.com/ansible/ansible/pull/46401)
  - **launchd** -- @martinm82
    [#45541](https://github.com/ansible/ansible/pull/45541)
  - ~**macos_pref** -- @kinglouie
    [#35683](https://github.com/ansible/ansible/pull/35683)~
- Add missing integration tests to existing modules:
  - [macports](https://docs.ansible.com/ansible/devel/modules/macports_module.html)
  - [homebrew](https://docs.ansible.com/ansible/devel/modules/homebrew_module.html)
  - [homebrew_cask](https://docs.ansible.com/ansible/devel/modules/homebrew_cask_module.html)
  - [homebrew_tap](https://docs.ansible.com/ansible/devel/modules/homebrew_tap_module.html)
- Review open pull-requests --
  - [[open PRs macports|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:macports]]
  - [[open PRs macos|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:macos]]

- Review open issues --
  - [[open issues macports|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:macports]]
  - [[open issues macos|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:macos]]


### future
- **TBD**

## Links
- [Managing your Macbook with Ansible](https://dzone.com/articles/managing-your-macbook-with-ansible)
- [Mac Development Ansible Playbook](https://github.com/geerlingguy/mac-dev-playbook)
- [Role to manage your Mac with Ansible](https://github.com/superlumic/superlumic-config)