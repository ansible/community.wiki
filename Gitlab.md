[![Github gitlab issues](https://img.shields.io/github/issues/ansible/ansible/gitlab.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:gitlab)
[![Github gitlab PRs](https://img.shields.io/github/issues-pr/ansible/ansible/gitlab.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:gitlab)
[![Gitlab pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/431.svg?label=pinboard+update)](https://github.com/ansible/community/issues/431)

# Gitlab Working Group
*The Gitlab Working Group collaborates on Gitlab-related functionality in Ansible.*

## News
- Created the [Module development guidelines Wiki](https://github.com/ansible/community/wiki/Gitlab-Module-Guidelines)
- **We formed a Working Group to improve the Gitlab-specific support in Ansible.**
- We have [a Gitlab pinboard](https://github.com/ansible/community/issues/431), subscribe to it to stay informed!
- There is no automated testing infrastructure for Gitlab, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every Gitlab module.

## Community
|Name                     |GitHub (+ IRC)                                   |Role    |Affiliation     |
|:------------------------|:------------------------------------------------|:-------|:---------------|
|**Guillaume Martinez**   |[Lunik](https://github.com/Lunik)                |Lead    |Independent     |
|**Andrea Tartaglia**     |[Shaps](https://github.com/Shaps) / shaps        |Lead    |Independent     |
|Marcus Watkins           |[marwatk](https://github.com/marwatk)            |Reviewer|Independent     |
|Waheed Barghouti         |[waheedi](https://github.com/waheedi)            |Reviewer|Independent     |
|Werner Dijkerman         |[dj-wasabi](https://github.com/dj-wasabi)        |Reviewer|Independent     |
|Dag Wieers               |[dagwieers](https://github.com/dagwieers) / dag  |Member  |Independent     |
|Jonathan Lozada D.       |[jlozadad](https://github.com/jlozadad)          |Member  |Red Hatter      |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Process
- We have [Gitlab module guidelines](https://github.com/ansible/community/wiki/Gitlab-Module-Guidelines)

## Ideas
- Add **See Also** sections to Gitlab modules referring related modules and websites
- Add specific Gitlab  documentation to documentation website
- Determine which upstream library (if any) to use for all modules

## Action plan

### v2.8 release
- New Gitlab modules to review:
  - gitlab_service -- @dzraf
    [#40053](https://github.com/ansible/ansible/pull/40053)
  - gitlab_webhook -- @dzraf
    [#39991](https://github.com/ansible/ansible/pull/39991)
- Gitlab runners dynamic inventory
  [#42664](https://github.com/ansible/ansible/pull/42664)
- Add missing integration tests to existing modules:
  - [gitlab_deploy_key](https://docs.ansible.com/ansible/devel/modules/gitlab_deploy_key_module.html)
  - [gitlab_group](https://docs.ansible.com/ansible/devel/modules/gitlab_group_module.html)
  - [gitlab_hooks](https://docs.ansible.com/ansible/devel/modules/gitlab_hooks_module.html)
  - [gitlab_project](https://docs.ansible.com/ansible/devel/modules/gitlab_project_module.html)
  - [gitlab_runner](https://docs.ansible.com/ansible/devel/modules/gitlab_runner_module.html)
  - [gitlab_user](https://docs.ansible.com/ansible/devel/modules/gitlab_user_module.html)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:gitlab]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:gitlab]]

### future
- **TBD**

## Links
- [Galaxy Gitlab roles](https://galaxy.ansible.com/search?keywords=Gitlab&page_size=100)