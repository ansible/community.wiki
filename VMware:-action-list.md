<!--- There are no badges for open PRs by label yet -->
[![GitHub vmware issues](https://img.shields.io/github/issues/ansible/ansible/vmware.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:vmware)
[![GitHub vmware PRs](https://img.shields.io/github/issues-pr/ansible/ansible/vmware.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:vmware)

*This document lists actionable items discussed in meetings or on IRC.*

## Community effort (help welcome !)

- Help with [VMware issues](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:vmware)  --  *reproduce, interact, fix/close*
- Review [VMware pull-requests](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:vmware)  --  *review, feedback*
- Test [new VMware modules](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:vmware+label:new_module)  --  *test, review*

## Individual actions

- ~Implement vcenter_license to manage licenses on vCenter -- *dagwieers*
  [#25143](https://github.com/ansible/ansible/pull/25143)~
- ~Implement vcenter_folder to manage folders on vCenter -- *dagwieers*
  [#20291](https://github.com/ansible/ansible/issues/27005)~
- ~~Merge existing vmware_host PRs -- *dagwieers*
  [#25144](https://github.com/ansible/ansible/issues/25144)
  [#26326](https://github.com/ansible/ansible/issues/26326)~~
- Expand goal in VMware wiki for goals - *Akasurde*
- ~~Add a tracker page for work in progress - *Akasurde*~~ - [here](https://github.com/ansible/community/wiki/VMware%3A-Issue-Tracker)
- Add sample testcase for VMware module in wiki - *Akasurde*
- ~~Create a page for vsphere_guest deprecation - *Akasurde*~~ - [here](https://github.com/ansible/community/wiki/VMware:-progress-tracker#deprecating-vsphere_guest)
- ~List of missing things in vmware_guest and vsphere_guest in wiki page - *DMarby*~
- ~~Add page for missing update functionality - *Akasurde*~~ - [here](https://github.com/ansible/community/wiki/VMware%3A-progress-tracker#missing-idempotency)
- ~Migrate or close [open ansible-module-core issues](https://github.com/ansible/ansible-modules-core/issues?q=is:open+is:issue+label:vmware) -- *dagwieers*~
- ~Migrate or close [open ansible-modules-extras issues](https://github.com/ansible/ansible-modules-extras/issues?q=is:open+is:issue+label:vmware) -- *dagwieers*~
- Rename module vsphere_copy to vcenter_copy, refactor -- *dagwieers*
- Implement guest_resources to manage resource settings (reservations, limits, low latency, ...) of VMs -- *pdellaert*
- Implement guest_advanced_config to manage advanced configuration parameters of VMs -- *pdellaert*
- ~Implement trunk vlan, security and port policy settings in vmware_dvs_portgroup -- *pdellaert*~ - [#32298](https://github.com/ansible/ansible/pull/32298)
- Implement Floppy support on vmware_guest -- *dericcrago* [#37318](https://github.com/ansible/ansible/pull/37318)

## Roadmap

- [Roadmap](https://github.com/ansible/ansible/blob/devel/ROADMAP.rst)
  - [Roadmap v2.6](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/roadmap/ROADMAP_2_6.rst#vmware) - TBD
  - No roadmap for v2.3, v2.4, v2.5
  - [Roadmap v2.2](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/roadmap/ROADMAP_2_2.rst#vmware)
  - [Roadmap v2.1](https://github.com/ansible/ansible/blob/devel/docs/docsite/rst/roadmap/ROADMAP_2_1.rst#vmware)