[![GitHub f5 issues](https://img.shields.io/github/issues/ansible/ansible/f5.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:f5)
[![GitHub f5 PRs](https://img.shields.io/github/issues-pr/ansible/ansible/f5.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:f5)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# Ansible modules for managing F5 products

## Community
- [[Tim Rupp|https://github.com/caphrim007]] (@caphrim007)

## Main repository
- https://github.com/F5Networks/f5-ansible

## Free flow of ideas

Ideas and issues should be filed at the `f5-ansible` repo first

* https://github.com/F5Networks/f5-ansible/issues

And in the Ansible core issues page secondarily.

**Note:**

If you do file in Ansible core though, @caphrim007 is usually called out in the issue, so it will come to the F5 developer's attention. The standard procedure is,

- Clone the Ansible issue into the F5Networks repository
- Make mention of the F5Networks issue in the Ansible issue
- Close the Ansible issue
- Ongoing development continues in F5Networks repository
- Once complete, code is upstreamed into Ansible core

## Progress

### Waiting to upstream
Refer to the `upstream` tag of each project in the projects list here

* https://github.com/F5Networks/f5-ansible/projects

### To do
* https://github.com/F5Networks/f5-ansible/issues

Additionally, please reference the `Todo` column of the `f5-ansible` project for each release of Ansible. Those projects are found here

* https://github.com/F5Networks/f5-ansible/projects

### Needed
* https://github.com/F5Networks/f5-ansible/issues

Any functionality that is missing from the above modules can be implemented using the **bigip_command** module which gives access to anything available in `tmsh`.

If you feel up to it, you can implement your own F5 modules by looking at the existing ones.

## Important development links
- [[F5 Python SDK docs|http://f5-sdk.readthedocs.io/en/latest/]]
- [[F5 Ansible module docs|https://f5-ansible.readthedocs.io/en/devel/]]