# Ansible-core release overview
Our work for an upcoming release starts when a new stable branch is created for the upcoming `ansible-core` release. Since we have to touch multiple releases, this means that:
* Most changes start in the `devel` branch and get backported to the new stable branch for the upcoming release.
* Some changes to support the version switcher have to be backported to all maintained releases.
* One set of changes has to happen in the newly EOL’d branch.

To make this clear in the instructions below, we’ll use the following conventions:
* `stable-NEW` - reflects the newly created stable branch for the upcoming release.
* `stable-NEW-1` and `stable-NEW-2` - reflects the two prior releases that will continue to be maintained.
* `stable-EOL` - the release before stable-NEW-2 that will go EOL once stable-NEW is released.

So for example, for `ansible-core 2.14` release:
* `stable-NEW` is `stable-2.14`(the newly created branch)
* `stable-NEW-1` is `stable-2.13`, and `stable-NEW-2` is `stable-2.12`
* `stable-EOL` is `stable-2.11`.

# Checklist
- [ ] Review changelogs in new branch (stable-z) for ansible-core
- [ ] Review ansible-core porting guide and ensure it links to new core (stable-z) changelogs
- [ ] include ansible-core in Release Status Grid and ensure maintenance/eol releases listed accurately. Include links to changelogs. Typically, the oldest maintained release goes EOL.

## See also
[Ansible documentation release checklists](https://github.com/ansible/community/wiki/Ansible-documentation-release-checklists)
[Return to docs wiki](https://github.com/ansible/community/wiki/Docs)




