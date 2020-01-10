[![Github solaris issues](https://img.shields.io/github/issues/ansible/ansible/solaris.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:solaris)
[![Github solaris PRs](https://img.shields.io/github/issues-pr/ansible/ansible/solaris.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:solaris)
[![Solaris pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/422.svg?label=pinboard+update)](https://github.com/ansible/community/issues/422)

# Solaris Working Group
*The Solaris Working Group collaborates on Solaris and Solaris-related technologies (incl. Illumos, Nexenta, OmniOSce, OpenIndiana, SmartOS, ZFS) in Ansible.*

## News
- Solaris works out of the box with most of the standard Unix modules.
- **We formed a Working Group to improve the Solaris-specific support in Ansible.**
- We have [a Solaris pinboard](https://github.com/ansible/community/issues/422), subscribe to it to stay informed!
- There is no automated testing infrastructure for Solaris yet, individual testing by contributors/users is critical.
  This is why we need [integration tests](https://docs.ansible.com/ansible/latest/dev_guide/testing_integration.html) for every Solaris module.

## Community
| Name                      | GitHub (+ IRC)                                        | Role       | Affiliation     |HW?|
|:--------------------------|:------------------------------------------------------|:-----------|:----------------|---|
| Anatoly Pugachev          | [mator](https://github.com/mator)                     | Reviewer   | Independent     |yes|
| Brian Coca                | [bcoca](https://github.com/bcoca)                     | Reviewer   | Red Hat/Ansible |   |
| Jasper Lievisse Adriaanse | [jasperla](https://github.com/jasperla)               | Reviewer   | Independent     |   |
| Julian Dasmarinas         | [jpdasma](https://github.com/jpdasma)                 | Reviewer   | Independent     |   |
| Reza Jelveh               | [fishman](https://github.com/fishman)                 | Reviewer   | Independent     |   |
| Dag Wieers                | [dagwieers](https://github.com/dagwieers) / dag       | Supporting | Independent     |no |
| Daniel Poggenpohl         | [danowar2k](https://github.com/danowar2k) / danowar   | Supporting | Independent     |?  |
| Jevgeni Ugolkov           | [jevgeniug](https://github.com/jevgeniug)             | Supporting | Independent     |yes| 
| Guillermo Adrián Molina   | [guillermomolina](https://github.com/guillermomolina) | Reviewer   | Independent     |yes|
| Patrick Vander Linden     | [noengo](https://github.com/noengo)                   | Reviewer   | Independent     |yes|

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

HW? - hardware access available

## Ideas
- Add **See Also** sections to BSD modules referring related modules and websites
- Add Solaris documentation (cfr. [intro_bsd](https://docs.ansible.com/ansible/devel/user_guide/intro_bsd.html))
  [#16178](https://github.com/ansible/ansible/issues/16178)

## Action plan

### v2.8 release
- New Solaris modules:
  - zpool -- @mudingay
    [#43690](https://github.com/ansible/ansible/pull/43690)
  - nictagadm -- @Smithx10
    ~[#35919](https://github.com/ansible/ansible/pull/35919)~
  - zfs_delegate_admin -- @natefoo
    ~[#19240](https://github.com/ansible/ansible/pull/19240)~
- Fix Solaris support in reboot module -- @jpdasma
  ~[#48986](https://github.com/ansible/ansible/pull/48986)~
- Add RBAC support to user module -- @jpdasma
  ~[#48409](https://github.com/ansible/ansible/pull/48409)~
- Review open pull-requests --
  [[open PRs|https://github.com/ansible/ansible/pulls?q=is:pr+is:open+label:solaris]]
- Review open issues --
  [[open issues|https://github.com/ansible/ansible/issues?q=is:issue+is:open+label:solaris]]
- Add missing integration tests to existing modules:
  - [beadm](https://docs.ansible.com/ansible/devel/modules/beadm_module.html)
  - [dladm_etherstub](https://docs.ansible.com/ansible/devel/modules/dlam_etherstub_module.html)
  - [dladm_iptun](https://docs.ansible.com/ansible/devel/modules/dlam_iptun_module.html)
  - [dladm_linkprop](https://docs.ansible.com/ansible/devel/modules/dlam_linkprop_module.html)
  - [dladm_vlan](https://docs.ansible.com/ansible/devel/modules/dladm_vlan_module.html)
  - [dladm_vnic](https://docs.ansible.com/ansible/devel/modules/dladm_vnic_module.html)
  - [flowadm](https://docs.ansible.com/ansible/devel/modules/flowadm_module.html)
  - [ipadm_addr](https://docs.ansible.com/ansible/devel/modules/ipadm_addr_module.html)
  - [ipadm_addrprop](https://docs.ansible.com/ansible/devel/modules/ipadm_addrprop_module.html)
  - [ipadm_if](https://docs.ansible.com/ansible/devel/modules/ipadm_if_module.html)
  - [ipadm_ifprop](https://docs.ansible.com/ansible/devel/modules/ipadm_ifprop_module.html)
  - [ipadm_prop](https://docs.ansible.com/ansible/devel/modules/ipadm_prop_module.html)
  - [imgadm](https://docs.ansible.com/ansible/devel/modules/imgadm_module.html)
  - [nictagadm](https://docs.ansible.com/ansible/devel/modules/nictagadm_module.html)
  - [pkg5](https://docs.ansible.com/ansible/devel/modules/pkg5_module.html)
  - [pkgin](https://docs.ansible.com/ansible/devel/modules/pkgin_module.html)
  - [pkgutil](https://docs.ansible.com/ansible/devel/modules/pkgutil_module.html) -- @dagwieers
    [#51651](https://github.com/ansible/ansible/pull/51651)
  - [smartos_image_facts](https://docs.ansible.com/ansible/devel/modules/smartos_image_facts_module.html)
  - [solaris_zone](https://docs.ansible.com/ansible/devel/modules/solaris_zone_module.html)
  - [svr4pkg](https://docs.ansible.com/ansible/devel/modules/srv4pkg_module.html)
  - [vmadm](https://docs.ansible.com/ansible/devel/modules/vmadm_module.html)
  - [zfs](https://docs.ansible.com/ansible/devel/modules/zfs_module.html)
  - [zfs_delegate_admin](https://docs.ansible.com/ansible/devel/modules/zfs_delegate_admin_module.html)
  - [zfs_facts](https://docs.ansible.com/ansible/devel/modules/zfs_facts_module.html)
  - [zpool_facts](https://docs.ansible.com/ansible/devel/modules/zpool_facts_module.html)

### future
- **TBD**

## Links
- [Managing Solaris 11 via Ansible](https://liquidat.wordpress.com/2016/01/04/howto-managing-solaris-11-via-ansible/) by @liquidat