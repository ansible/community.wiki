*This document lists the progress of various ongoing cleanup actions*

## New module Development

| Module name   | PR Link       | Test support |
| ------------- | ------------- | ------------ |
| vcenter_folder |  [#27005](https://github.com/ansible/ansible/pull/27005) | |
| vmware_spbm | [#26558](https://github.com/ansible/ansible/pull/26558) | |
| vmware_host_facts| [#26492](https://github.com/ansible/ansible/pull/26492) | |
| vcenter_license| [#25143](https://github.com/ansible/ansible/pull/25143) | |
| vmware_cfg_backups| [#21070](https://github.com/ansible/ansible/pull/21070) | |
| vmware_add_nic |  [#19394](https://github.com/ansible/ansible/pull/19394) | |

## Missing idempotency

| Module name   | Missing functionality | Contributor Needed | 
| ------------- | -------------  | -------------  |
| vmware_portgroup | Update portgroup | Yes | 
| vmware_vswitch | Update vswitch | Yes | 
| vmware_dvswitch | Update dvswitch | Yes | 
| vmware_dvs_portgroup | Update dvs_portgroup | Yes |

## Missing integration tests - Total: 30, In-Progress: 2, Done: 8, Exceptions: 4, Pending - 16

 - vca_fw
 - vca_nat
 - vca_vapp
 - ~~vmware_cluster - Done - akasurde - [#26281](https://github.com/ansible/ansible/pull/26281)~~
 - ~~vmware_datacenter - Done - akasurde - [#26133](https://github.com/ansible/ansible/pull/26133)~~
 - vmware_dns_config
 - vmware_dvs_host
 - vmware_dvs_portgroup
 - ~~vmware_dvswitch - Done - akasurde - [#26193](https://github.com/ansible/ansible/pull/26193)~~
 - ~~vmware_guest - Done - jctanner - [#26511](https://github.com/ansible/ansible/pull/26511)~~
 - ~~vmware_guest_facts - Done - akasurde - [#26873](https://github.com/ansible/ansible/pull/26873)~~
 - ~~vmware_guest_find - Done - jctanner - [#24260](https://github.com/ansible/ansible/pull/24260)~~
 - vmware_guest_snapshot
 - vmware_host - In Progress - akasurde - [#26326](https://github.com/ansible/ansible/pull/26326)
 - vmware_local_user_manager - Exception from vcsim - [see Limitations of vcsim](https://github.com/ansible/community/wiki/VMware%3A-testing-efforts#limitations-of-vcsim)
 - vmware_maintenancemode - Exception from vcsim - [see Limitations of vcsim](https://github.com/ansible/community/wiki/VMware%3A-testing-efforts#limitations-of-vcsim)
 - vmware_migrate_vmk
 - vmware_portgroup - Exception from vcsim - [see Limitations of vcsim](https://github.com/ansible/community/wiki/VMware%3A-testing-efforts#limitations-of-vcsim)
 - vmware_resource_pool - In Progress - akasurde - [#26859](https://github.com/ansible/ansible/pull/26859)
 - vmware_target_canonical_facts
 - ~~vmware_vm_facts - - Done - akasurde - [#26342](https://github.com/ansible/ansible/pull/26342)~~
 - vmware_vm_shell
 - vmware_vm_vss_dvs_migrate
 - vmware_vmkernel - Exception from vcsim - [see Limitations of vcsim](https://github.com/ansible/community/wiki/VMware%3A-testing-efforts#limitations-of-vcsim)
 - vmware_vmkernel_ip_config
 - vmware_vmotion
 - vmware_vsan_cluster
 - ~~vmware_vswitch - Done - akasurde - [#26076](https://github.com/ansible/ansible/pull/26076)~~
 - vsphere_copy
 - vsphere_guest