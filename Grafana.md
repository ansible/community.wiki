## [community.grafana](https://github.com/ansible-collections/community.grafana/)

[![GitHub grafana issues](https://img.shields.io/github/issues/ansible-collections/community.grafana.svg)](https://github.com/ansible-collections/community.grafana/issues?q=is:open+is:issue)
[![GitHub grafana PRs](https://img.shields.io/github/issues-pr/ansible-collections/community.grafana.svg)](https://github.com/ansible-collections/community.grafana/issues?q=is:open+is:pr)

[![Grafana pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/498.svg?label=pinboard+update)](https://github.com/ansible/community/issues/498)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# Grafana Working Group
The Grafana Working Group collaborates on Grafana in Ansible.

## News
- Created the [Module development guidelines Wiki](https://github.com/ansible/community/wiki/Grafana-Module-Guidelines)
- **A total of [3 dedicated Grafana modules](https://docs.ansible.com/ansible/devel/modules/list_of_monitoring_modules.html) ship with Ansible v2.9 !**
- We have [a Grafana pinboard](https://github.com/ansible/community/issues/498), subscribe to them to stay informed!

## Community
|Name                   |GitHub (+ IRC)                                          |Role      |Affiliation    |
|:----------------------|:-------------------------------------------------------|:---------|:--------------|
|**Rémi Rey**           |[rrey](https://github.com/rrey)                         |Lead      |Independent    |
|**Thierry Sallé**      |[seuf](https://github.com/seuf)                         |Lead      |Independent    |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*


## Additional resources
- Use this to list other bits of documentation or information that maybe useful to others.

## Plans for Ansible 2.10

* Review PRs:
  * [48315](https://github.com/ansible/ansible/pull/48315) Add monitoring/grafana_folder module
* [Full list of Grafana issues & PRs](https://github.com/ansible/ansible/labels/grafana)

## Plans for the future

* Add integration tests coverage.
* Build a `grafana.py` library in `module_utils` to centralize the code handling interaction with Grafana.