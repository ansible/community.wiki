# Testing Efforts

## Limitations of VCSIM

Following section discusses about various limitations of VCSIM (VMware vCenter Simulator)

* vmware_guest - unable to set bootOrder

vmware/govmomi issue : [#970](https://github.com/vmware/govmomi/issues/970)

* vmware_guest_snapshot - Failed to get snapshot 

vmware/govmomi issue : [#968](https://github.com/vmware/govmomi/issues/968)

* vmware_guest - Mark Template raises following error

  ```
  2017/12/14 19:05:29 VirtualMachine:vm-61 does not implement: MarkAsTemplate
  ```
vmware/govmomi issue : [#965](https://github.com/vmware/govmomi/issues/965)

* vmware_vmkernel - Adding new vmkernel raises following error 

  ```
  HostNetworkSystem:hostnetworksystem-85 does not implement: UpdateNetworkConfig
  ```

vmware/govmomi issue : [#822](https://github.com/vmware/govmomi/issues/822)


## Resolved issues

* vmware_maintenancemode - Entering hostsystem in maintenance mode raises following error

  ```
  HostSystem:hostsystem-88 does not implement: EnterMaintenanceMode_Task
  ```

vmware/govmomi issue : [#820](https://github.com/vmware/govmomi/issues/820)

* vcenter_license - adding a license raises an error, using govc:
  ```
  govc: ServerFaultCode: LicenseManager:LicenseManager does not implement: AddLicense
  ```

vmware/govmomi issue : [#818](https://github.com/vmware/govmomi/issues/818)

* vmware_portgroup - addition of Portgroup raises following error
  ```
  HostNetworkSystem:hostnetworksystem-85 does not implement: UpdateNetworkConfig
  ```

vmware/govmomi issue : [#819](https://github.com/vmware/govmomi/issues/819)

* vmware_local_user_manager - Adding new user raises following error

  ```
  managed object not found: UserDirectory:UserDirectory
  ```

vmware/govmomi issue : [#821](https://github.com/vmware/govmomi/issues/821)

* vmware/govmomi issue : [#947](https://github.com/vmware/govmomi/issues/947)
