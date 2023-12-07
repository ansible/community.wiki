[![GitHub OpenStack issues](https://img.shields.io/github/issues/ansible/ansible/openstack.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:openstack)
[![GitHub OpenStack PRs](https://img.shields.io/github/issues-pr/ansible/ansible/openstack.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:openstack)
[![OpenStack pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/447.svg?label=pinboard+update)](https://github.com/ansible/community/issues/447)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).
# OpenStack Working Group
*The OpenStack Working Group collaborates on OpenStack and OpenStack-related technologies in Ansible.

## News
- **We formed a Working Group to improve the OpenStack-specific support in Ansible.**
- We have [an OpenStack pinboard](https://github.com/ansible/community/issues/447), subscribe to it to stay informed!
- There is an [IRC channel](https://docs.ansible.com/ansible/devel/community/communication.html#irc-channels) `#openstack-ansible-sig`.

## Community
|Name                 |GitHub (+ IRC)                                             |Role      |Affiliation   |
|:--------------------|:----------------------------------------------------------|:---------|:-------------|
|Monty Taylor         |[emonty](https://github.com/emonty)                        |Reviewer  |Red Hat       |
|Julia Kreger         |[juliakreger](https://github.com/juliakreger)              |Reviewer  |Red Hat       |
|Ricardo Carrillo Cruz|[rcarrillocruz](https://github.com/rcarrillocruz)          |Reviewer  |Ansible       |
|David Shrewsbury     |[Shrews](https://github.com/Shrews)                        |Reviewer  |              |
|Davide Agnello       |[dagnello](https://github.com/dagnello)                    |Reviewer  |Teradata      |
|Mohammed Naser       |[mnaser](https://github.com/mnaser)                        |Reviewer  |              |
|Jesse Pretorius      |[odyssey4me](https://github.com/odyssey4me)                |Reviewer  |Red Hat       |
|Jean-Philippe Evrard |[evrardjp](https://github.com/evrardjp)                    |Reviewer  |SuSE          |
|Kevin Carter         |[cloudnull](https://github.com/cloudnull)                  |Reviewer  |Red Hat       |
|James Cassell        |[jamescassell](https://github.com/jamescassell) / cyberpear|Reviewer  |              |
|Lars Kellogg-Stedman |[larsks](https://github.com/larsks)                        |Reviewer  |Red Hat       |
|Lingxian Kong        |[lingxiankong](https://github.com/lingxiankong)            |Reviewer  |Catalyst Cloud|
|Artem Goncharov      |[gtema](https://github.com/gtema)                          |Reviewer  |T-Systems     |
|David Medberry       |[medberry](https://github.com/medberry) / med_             |Reviewer  |Red Hat       |
|Luis Rueda           |[userlerueda](https://github.com/userlerueda)              |Reviewer  |Cisco         |
|Mark Goddard         |[markgoddard](https://github.com/markgoddard)              |Member    |StackHPC      |
|Chenjun Shen         |[pshen](https://github.com/pshen) / cshen                  |Member    |METRONOM      |
|Erol Guzoğlu         |[erolg](https://github.com/erolg)                          |Reviewer  |Kartaca       |
|Christian Berendt    |[berendt](https://github.com/berendt)                      |Reviewer  |Betacloud     |
|Jiri Stransky        |[jistr](https://github.com/jistr)                          |Reviewer  |Red Hat       |
|Jill Rouleau         |[jillr](https://github.com/jillr)                          |Reviewer  |Red Hat       |
|Gonéri Le Bouder     |[goneri](https://github.com/goneri)                        |Member    |Red Hat       |
|Jeffrey Terrill      |[jeterril](https://github.com/jeterril)                    |Member    |Red Hat       |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*


## Ideas
- Add **See Also** sections to OpenStack modules referring related modules and websites
- Create an OpenStack guide in Ansible documentation

## Action plan

### v2.8 release
- New OpenStack modules:
  - os_tempest_parse_results -- @TalShafir
    [#24153](https://github.com/ansible/ansible/pull/24153)
  - os_tempest_run -- @TalShafir
    [#24173](https://github.com/ansible/ansible/pull/24173)
  - os_security_group_facts -- @Durburz
    [#28717](https://github.com/ansible/ansible/pull/28717)
  - os_nova_service -- @mnaser
    [#45701](https://github.com/ansible/ansible/pull/45701)
  - os_stack_facts.py -- @xinau
    [#47748](https://github.com/ansible/ansible/pull/47748)
  - os_server_tag -- @gtema
    [#48086](https://github.com/ansible/ansible/pull/48086)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:openstack]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:openstack]]
- Add missing integration tests to existing modules:
  - **TBD**

### future
- **TBD**

## Links
- **TBD**
