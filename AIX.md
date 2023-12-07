[![GitHub aix issues](https://img.shields.io/github/issues/ansible/ansible/aix.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:aix)
[![GitHub aix PRs](https://img.shields.io/github/issues-pr/ansible/ansible/aix.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:aix)
[![AIX pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/421.svg?label=pinboard+update)](https://github.com/ansible/community/issues/421)
THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# (Archived) AIX Working Group
This WG is no longer active. The following is kept for historical purposes.

*The AIX Working Group collaborates on AIX and AIX-related technologies (incl. PowerHA and HACMP) in Ansible.*

## News
- AIX works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the AIX-specific support in Ansible.**
- We have [an AIX pinboard](https://github.com/ansible/community/issues/421), subscribe to it to stay informed!
- There is no automated testing infrastructure for AIX yet, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every AIX module.

## Community
|Name            |GitHub (+ IRC)                                              |Role      |Affiliation    | HW? |
|:---------------|:-----------------------------------------------------------|:---------|:--------------|-----|
|**Kairo Araujo**|[kairoaraujo](https://github.com/kairoaraujo) / kairo       |Lead      |Independent    | yes |
|Anatoly Pugachev|[mator](https://github.com/mator)                           |Reviewer  |Independent    | yes |
|Adam Morris     |[MorrisA](https://github.com/MorrisA)                       |Reviewer  |               | yes |
|Brian Coca      |[bcoca](https://github.com/bcoca)                           |Reviewer  |Red Hat/Ansible| no  |
|Christian Tremel|[flynn1973](https://github.com/flynn1973)                   |Reviewer  |               | yes |
|David Little    |[d-little](https://github.com/d-little)                     |Reviewer  |Independent    | yes |
|Gabriel Forster |[gforster](https://github.com/gforster)                     |Reviewer  |Independent    | yes |
|Joris Weijters  |[molekuul](https://github.com/molekuul)                     |Reviewer  |               | yes |
|Jurica Zrna     |[marvin-sinister](https://github.com/marvin-sinister) / zem |Reviewer  |               | no  |
|Ramoon Camacho  |[ramooncamacho](https://github.com/ramooncamacho)           |Reviewer  |               | yes |
|Tyler Cross     |[wtcross](https://github.com/wtcross)                       |Reviewer  |Red Hat/Ansible|     |
|Dag Wieers	 |[dagwieers](https://github.com/dagwieers] / dag             |Supporting|Independent    | no  |
|Stu Cunliffe    |[cunlifs](https://github.com/cunlifs)                       |Reviewer  |               | yes |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Ideas
- Add modules to collections
- Add modules from the IBM [AIXOSS community](https://github.com/aixoss/ansible-playbooks/tree/master/library)
- Add **See Also** sections to AIX modules referring related modules and websites
- Add AIX documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)
- Fixes to existing modules to add AIX support
  - Add support for AIX (and */etc/filesystems*) to the **mount** module,
    see [aix_mount](https://github.com/ansible/ansible/pull/49066/files)
- Improvements to AIX-specific facts, see [aix_facts](https://github.com/ansible/ansible/pull/49062/files)
  [aix facts ideas](https://github.com/ansible/ansible/pull/63233) 

## Action plan

### v2.9 release goals 

*[(Ansible Roadmap)](https://docs.ansible.com/ansible/devel/roadmap/ROADMAP_2_9.html)*

**💖 New AIX modules **

| Module | PR # | Status |
|-|-|-|
| | | |

**✨ New Support in Existing modules **

| Module | PR # | Status |
|-|-|-|
| timezone | ![GitHub issue/pull request detail](https://img.shields.io/github/issues/detail/title/ansible/ansible/58838.svg) | ![GitHub issue/pull request detail](https://img.shields.io/github/issues/detail/state/ansible/ansible/58838.svg?label=%20) |



**🐛 bugfixes **

| Issue#/Status | Name | PR#/Status | PR Name |
|-|-|-|-|
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/51754.svg)](https://github.com/ansible/ansible/issues/51754) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/51754.svg?label=%20)](https://github.com/ansible/ansible/issues/51754) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/59112.svg)](https://github.com/ansible/ansible/pull/59112) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/59112.svg?label=%20)](https://github.com/ansible/ansible/pull/59112)
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/51755.svg)](https://github.com/ansible/ansible/issues/51755) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/51755.svg?label=%20)](https://github.com/ansible/ansible/issues/51755) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/59081.svg)](https://github.com/ansible/ansible/pull/59081) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/59081.svg?label=%20)](https://github.com/ansible/ansible/pull/59081)
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/53366.svg)](https://github.com/ansible/ansible/issues/53366) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/53366.svg?label=%20)](https://github.com/ansible/ansible/issues/53366) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/59081.svg)](https://github.com/ansible/ansible/pull/59081) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/59081.svg?label=%20)](https://github.com/ansible/ansible/pull/59081)
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/58522.svg)](https://github.com/ansible/ansible/issues/58522) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/58522.svg?label=%20)](https://github.com/ansible/ansible/issues/58522) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/58651.svg)](https://github.com/ansible/ansible/pull/58651) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/58651.svg?label=%20)](https://github.com/ansible/ansible/pull/58651)
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/58609.svg)](https://github.com/ansible/ansible/issues/58609) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/58609.svg?label=%20)](https://github.com/ansible/ansible/issues/58609) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/58642.svg)](https://github.com/ansible/ansible/pull/58642) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/58642.svg?label=%20)](https://github.com/ansible/ansible/pull/58642)

<!--
<!--
| Issue#/Status | Name | PR#/Status | PR Name |
|-|-|-|-|
{%- for item in items %}
| [![InumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/{{item.issue}}.svg)](https://github.com/ansible/ansible/issues/{{item.issue}}) | [![Iname](https://img.shields.io/github/issues/detail/title/ansible/ansible/{{item.issue}}.svg?label=%20)](https://github.com/ansible/ansible/issues/{{item.issue}}) | [![PRnumStatus](https://img.shields.io/github/issues/detail/state/ansible/ansible/{{item.pr}}.svg)](https://github.com/ansible/ansible/pull/{{item.pr}}) | [![PRname](https://img.shields.io/github/issues/detail/title/ansible/ansible/{{item.pr}}.svg?label=%20)](https://github.com/ansible/ansible/pull/{{item.pr}})
{%- endfor %}

items:
  - issue: 51754
    pr: 59112
  - issue: 51755
    pr: 59081
  - issue: 53366
    pr: 59081
  - issue: 58522
    pr: 58651
  - issue: 58609
    pr: 58642
-->
-->





### v2.8 release notes
*to be cleaned up*
- New AIX modules:
  - aix_chsec -- @flynn1973
    [#49057](https://github.com/ansible/ansible/pull/49057)
  - **aix_devices** -- @kairoaraujo
    ~[#32290](https://github.com/ansible/ansible/pull/32290)~
  - aix_efix -- @molekuul
    [#49058](https://github.com/ansible/ansible/pull/49058)
  - **aix_filesystem** -- @kairoaraujo
    ~[#30810](https://github.com/ansible/ansible/pull/30810)~
  - aix_ipsec -- @molekuul
    [#49065](https://github.com/ansible/ansible/pull/49065)
  - **aix_lvg** -- @kairoaraujo
    ~[#30381](https://github.com/ansible/ansible/pull/30381)~
  - aix_nimclient -- @molekuul
    [#50760](https://github.com/ansible/ansible/pull/50760)
  - aix_update_all -- @molekuul
    [#49068](https://github.com/ansible/ansible/pull/49068)
  - **installp** -- @kairoaraujo
    ~[#30238](https://github.com/ansible/ansible/pull/30238)~
- Add AIX group of subsystems support to service module -- @kairoaraujo
  ~[#33043](https://github.com/ansible/ansible/pull/33043)~
- Add AIX support to reboot module -- @gfoster
  ~[#50353](https://github.com/ansible/ansible/pull/50353)~
- Add support for vstatfs to facts -- @inxonic
  ~[#46759](https://github.com/ansible/ansible/pull/46759)~
- Add `ansible_pkg_mgr: installp` to AIX facts gathering -- @dagwieers
  ~[#51410](https://github.com/ansible/ansible/pull/51410)~
- Move AIX-specific packages into its own sub-directory
- Add missing integration tests to existing modules:
  - [aix_devices](https://docs.ansible.com/ansible/devel/modules/aix_devices_module.html)
  - [aix_filesystem](https://docs.ansible.com/ansible/devel/modules/aix_filesystem_module.html)
  - [aix_inittab](https://docs.ansible.com/ansible/latest/collections/community/general/aix_inittab_module.html)
  - [aix_lvg](https://docs.ansible.com/ansible/devel/modules/aix_lvg_module.html)
  - [aix_lvol](https://docs.ansible.com/ansible/devel/modules/aix_lvol_module.html)
  - [installp](https://docs.ansible.com/ansible/devel/modules/installp_module.html)
  - [mksysb](https://docs.ansible.com/ansible/devel/modules/mksysb_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:aix]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:aix]]

### future
- **TBD**

## Links
- [IBM AIXOSS playbooks](https://github.com/aixoss/ansible-playbooks)
- [AIX PowerVM automation with Ansible](http://kairo.eti.br/aix-powervm-automation-with-ansible.html) by @kairoaraujo
- [Ansible on AIX](https://www.djouxtech.net/posts/ansible-on-aix/) by @adejoux
- [Automate infrastructure updates in a NIM environment](https://github.com/aixoss/ansible-playbooks/blob/master/docs/Ansible_Automate_infrastructure_updates_in_NIM_environment_v1.0.pdf) (PDF)
  - [Installation on AIX and first cookbook](https://www.youtube.com/watch?v=-0PsBTDH7PM) (video)
  - [Ansible SUMA playbook](https://www.youtube.com/watch?v=J_mtUHzo5Io) (video)
  - [FLRTVC playbook](https://www.youtube.com/watch?v=95BvMB_U8A8) (video)
- [Automate VIOS update in a NIM environment](https://github.com/aixoss/ansible-playbooks/blob/master/docs/Ansible_Automate_vios_update_in_NIM_environment_v0.9.pdf) (PDF)