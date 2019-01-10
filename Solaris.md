[![Github solaris issues](https://img.shields.io/github/issues/ansible/ansible/solaris.svg?label=solaris+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:solaris)
[![Github solaris PRs](https://img.shields.io/github/issues-pr/ansible/ansible/solaris.svg?label=solaris+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:solaris)
# Solaris Working Group
*The Solaris Working Group collaborates on Solaris and Solaris-related technology (incl. ZFS, SunOS, Illumos, SmartOS) in Ansible.*

## News
- **We are forming a new Working Group to improve the Solaris support in Ansible.**
- There is no automated testing infrastructure for Solaris yet, individual testing by contributors/users is critical.
  This is why we need integration tests for every Solaris module.

## Community
- 

## Action plan

### v2.8 release
- New Solaris modules:
  - nictagadm -- @Smithx10
    [#35919](https://github.com/ansible/ansible/pull/35919)
  - zpool -- @mudingay
    [#43690](https://github.com/ansible/ansible/pull/43690)
- Add Solaris documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:solaris]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:solaris]]
- Add missing integration tests to existing modules:
  - beadm
  - dladm_etherstub
  - dladm_iptun
  - dladm_linkprop
  - dladm_vlan
  - dladm_vnic
  - flowadm
  - ipadm_addr
  - ipadm_addrprop
  - ipadm_if
  - ipadm_ifprop
  - ipadm_prop
  - imgadm
  - pkg5
  - pkgin
  - smartos_image_facts
  - solaris_zone
  - svr4pkg
  - vmadm
  - zfs
  - zfs_facts
  - zpool_facts

### future
- **TBD**