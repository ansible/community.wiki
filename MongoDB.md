## [community.mongodb](https://github.com/ansible-collections/community.mongodb/)

[![GitHub mongodb issues](https://img.shields.io/github/issues/ansible-collections/community.mongodb.svg)](https://github.com/ansible-collections/community.mongodb/issues?q=is:open+is:issue)
[![GitHub mongodb PRs](https://img.shields.io/github/issues-pr/ansible-collections/community.mongodb.svg)](https://github.com/ansible-collections/community.mongodb/issues?q=is:open+is:pr)
[![MongoDB pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/442.svg?label=pinboard+update)](https://github.com/ansible/community/issues/442)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# MongoDB Working Group
*The MongoDB Working Group collaborates on MongoDB-related functionality in Ansible.*

## News
- **We formed a Working Group to improve the MongoDB-specific support in Ansible.**
- We have [a MongoDB pinboard](https://github.com/ansible/community/issues/442), subscribe to it to stay informed!

## Community
|Name                     |GitHub (+ IRC)                                   |Role      |Affiliation           |
|:------------------------|:------------------------------------------------|:---------|:---------------------|
|Rhys Campbell            |[rhysmeister](https://github.com/rhysmeister)    |Reviewer  |Independent           |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Ideas
- Add **See Also** sections to MongoDB modules referring related modules and websites
- Add specific MongoDB documentation to documentation website

## Action plan

### v2.8 release
- New MongoDB modules:
  - mongodb_replicaset -- @rhysmeister
    ~[#49690](https://github.com/ansible/ansible/pull/49690)~ *ships with v2.8*
  - mongodb_role -- @jkramarz 
    [#45488](https://github.com/ansible/ansible/pull/45488)
  - mongodb_role -- @Lujeni
    [#19686](https://github.com/ansible/ansible/pull/19686)
- Add missing integration tests to existing modules:
  - [mongodb_parameter](https://docs.ansible.com/ansible/devel/modules/mongodb_parameter_module.html)
  - [mongodb_shard](https://docs.ansible.com/ansible/devel/modules/mongodb_shard_module.html)
  - [mongodb_user](https://docs.ansible.com/ansible/devel/modules/mongodb_user_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:mongodb]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:mongodb]]

### future
- **TBD**

## Links
- **TBD**