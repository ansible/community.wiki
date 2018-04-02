[![Github vmware issues](https://img.shields.io/github/issues/ansible/ansible/vmware.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:vmware)
[![Github vmware PRs](https://img.shields.io/github/issues-pr/ansible/ansible/vmware.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:vmware)

*This document lists the progress of various ongoing cleanup actions*

## New module Development - [Link](https://github.com/ansible/ansible/pulls?q=is%3Aopen+is%3Apr+label%3Avmware+label%3Anew_module)

| Module name   | PR Link       | Test support | Status | 
| ------------- | ------------- | ------------ | ------------| 
| vcenter_folder |  [#27005](https://github.com/ansible/ansible/pull/27005) | No | Closed |
| vmware_spbm | [#36640](https://github.com/ansible/ansible/pull/36640) | No | Pending on contributor |
| vmware_host_facts| [#26492](https://github.com/ansible/ansible/pull/26492) | Yes | Merged |
| vmware_cfg_backups| [#21070](https://github.com/ansible/ansible/pull/21070) | Yes | Merged |
| vmware_add_nic |  [#19394](https://github.com/ansible/ansible/pull/19394) | No | Closed due to contributor inactivity | 
| vmware_register | [#31137](https://github.com/ansible/ansible/pull/31137) | No | Pending on contributor |
| vmware_fetch | [#31128](https://github.com/ansible/ansible/pull/31128) | No | Pending on contributor |
| vmware_vm_host_drs_rule | [#35300](https://github.com/ansible/ansible/pull/35300) | No | Pending on contributor |
| vmware_guest_disk | [#36165](https://github.com/ansible/ansible/pull/36165) | Yes | Pending on review |
| vmware_guest_vnc | [#36282](https://github.com/ansible/ansible/pull/36282) | No | Pending on contributor |
| vmware_host_powerstate | [#36577](https://github.com/ansible/ansible/pull/36577) | Yes | Pending on review |
| vmware_portgroup_facts | [#36740](https://github.com/ansible/ansible/pull/36740) | Yes | Pending on review |
| vmware_cluster_facts | [#37105](https://github.com/ansible/ansible/pull/37105) | Yes | Pending on review |
| vmware_local_user_facts | [#37167](https://github.com/ansible/ansible/pull/37167) | Yes | Pending on review |
| vmware_vswitch_facts | [#37176](https://github.com/ansible/ansible/pull/37176) | Yes | Pending on review | 
| vmware_tag | [#37261](https://github.com/ansible/ansible/pull/37261) | Yes | Pending on review | 
| vmware_guest_attribute | [#38114](https://github.com/ansible/ansible/pull/38114) | Yes | Pending on review |
| vmware_guest_attribute_defs | [#38144](https://github.com/ansible/ansible/pull/38144) | Yes | Pending on review |


## Missing idempotency

| Module name   | Missing functionality | Contributor Needed | 
| ------------- | -------------  | -------------  |
| vmware_portgroup | Update portgroup | Yes | 
| vmware_vswitch | Update vswitch | Yes | 
| vmware_dvswitch | Update dvswitch | Yes | 
| vmware_dvs_portgroup | Update dvs_portgroup | Yes |

## Missing integration tests 

Total: 30, In-Progress: 1, Done: 9, Exceptions: 4, Pending - 16

| Module name   | Test status | Contributor Needed | comment | 
| ------------- | -------------  | -------------  | -------- |
| vca_fw | Missing | Yes | | 
| vca_nat | Missing | Yes | | 
| vca_vapp | Missing | Yes | | 
| vmware_dns_config | Missing | Yes |   | 
| vmware_dvs_host | Missing | Yes | | 
| vmware_dvs_portgroup | Done - pellaert | [#32298](https://github.com/ansible/ansible/pull/32298) | | 
| vmware_guest_snapshot | Missing | Yes | | 
| vmware_migrate_vmk | Missing | Yes | | 
| vmware_target_canonical_facts | Missing | Yes | | 
| vmware_vm_shell | Missing | Yes | | 
| vmware_vm_vss_dvs_migrate | Missing | Yes | | 
| vmware_vmkernel_ip_config | Missing | Yes | | 
| vmware_vmotion | Missing | Yes | | 
| vmware_vsan_cluster | Missing | Yes | | 
| vsphere_copy | Missing | Yes | | 
| vsphere_guest | Missing | Yes | | 
| vmware_cluster | Done - akasurde | [#26281](https://github.com/ansible/ansible/pull/26281) | | 
| vmware_datacenter | Done - akasurde | [#26133](https://github.com/ansible/ansible/pull/26133) |  | 
| vmware_dvswitch | Done - akasurde | [#26193](https://github.com/ansible/ansible/pull/26193) |  | 
| vmware_guest |  Done - jctanner | [#26511](https://github.com/ansible/ansible/pull/26511) | | 
| vmware_guest_facts | Done - akasurde | [#26873](https://github.com/ansible/ansible/pull/26873) |  | 
| vmware_guest_find | Done - jctanner | [#24260](https://github.com/ansible/ansible/pull/24260)|  | 
| vmware_vswitch | Done - akasurde | [#26076](https://github.com/ansible/ansible/pull/26076) | | 
| vmware_vm_facts | Done - akasurde | [#26342](https://github.com/ansible/ansible/pull/26342) | | 
| vmware_host | Done - akasurde, dag | [#26326](https://github.com/ansible/ansible/pull/26326) | | 
| vmware_maintenancemode | Done - akasurde | [#31146](https://github.com/ansible/ansible/pull/31146) |  | 
| vmware_resource_pool | Done - akasurde | [#26859](https://github.com/ansible/ansible/pull/26859) |  | 
| vcenter_license | VCSIM: LicenseManager:LicenseManager does not implement: AddLicense | [vcsim#818](https://github.com/vmware/govmomi/issues/818) |  | 
| vmware_local_user_manager | VCSIM: managed object not found: UserDirectory:UserDirectory | [vcsim#821](https://github.com/vmware/govmomi/issues/821) |  | 
| vmware_portgroup | VCSIM: HostNetworkSystem:hostnetworksystem-85 does not implement: UpdateNetworkConfig | [vcsim#819](https://github.com/vmware/govmomi/issues/819) | | 
| vmware_vmkernel | VCSIM: HostNetworkSystem:hostnetworksystem-85 does not implement: UpdateNetworkConfig | [vcsim#822](https://github.com/vmware/govmomi/issues/822) | | 