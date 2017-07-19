*This document lists various items discussed for future development*

## Module development
- Deprecate **vsphere_guest** when **vmware_guest** is feature complete *(jctanner)*
- Implement **vcenter_folder** module to manage folders on vCenter *(dagwieers)*
- What to do with the Ansible modules from VMware at https://github.com/vmware/ansible-modules-extras-gpl3 *(dagwieers)*

## Documentation

## Clean up actions
- Start tracking which modules do no have integration tests yet - [Tracker](https://github.com/ansible/community/wiki/VMware%3A-progress-tracker)
- Start tracking which modules should be adapted to latest capabilities of module_utils/vmware.py

## Testing
- vcsim is lacking license management support *(dagwieers)*