Status: **PLANNED**

*This is an uncommitted roadmap for 2021 Spring Release (some things might get dropped before the final release).* 

Feedback welcome in `#ansible-network` on IRC Freenode or on [slack](https://join.slack.com/t/ansiblenetwork/shared_invite/enQtNTU4ODIyNzA1MDkyLWM1YWU2YzUyNjc5ZGIxZjU0YWY2OGYzMGJkMzZmYjE4MzU0YzEyNDVhMDAzYzFmYWQ4NDAwM2ZiMTUxMDYyZTY).

## Ansible Network Working Group:

[Network Group](https://github.com/ansible/community/wiki/Network).

## Follow our progress:

[GitHub Project Board](https://github.com/orgs/ansible-collections/projects/3).

## Network Platform Collections: 
[EOS](https://github.com/ansible-collections/eos), [NXOS](https://github.com/ansible-collections/nxos), [IOS](https://github.com/ansible-collections/ios), [IOS-XR](https://github.com/ansible-collections/iosxr), [JUNOS](https://github.com/ansible-collections/junos), [VYOS](https://github.com/ansible-collections/vyos), [OPENVSWITCH](https://github.com/ansible-collections/openvswitch.openvswitch).

### New network resource modules:
* eos_bgp_global
* eos_bgp_address_family
* eos_route_maps
* eos_prefix_lists
* nxos_bgp_global
* nxos_bgp_address_family
* iosxr_bgp_neighbor_address_family
* nxos_route_maps
* nxos_prefix_lists
* ios_bgp_global
* ios_bgp_address_family
* ios_route_maps
* ios_prefix_lists
* junos_bgp_global
* junos_bgp_address_family
* junos_route_maps
* junos_prefix_lists
* vyos_bgp_global
* vyos_bgp_address_family
* vyos_route_maps
* vyos_prefix_lists
* iosxr_bgp_global
* iosxr_bgp_address_family
* iosxr_bgp_neighbor_address_family
* iosxr_route_policy
* iosxr_prefix_sets

### Network resource module enhancements:
* Introduce ‘available_network_resources’ key in facts modules.
* States for Resource modules: merged, replaced, overridden, deleted, gathered, rendered, parsed, purged.


## ansible.netcommon collection:
[NETCOMMON](https://github.com/ansible-collections/ansible.netcommon).

* Enable caching capabilities throughout a session.
* Direct Execution - Introduce a new connection parameter ‘ansible_network_import_modules’.
* Libssh (SCP, GSSAPI) related support in the connection plugin.
* Move sub_plugin to plugins/sub_plugins directory.

 
## ansible-pylibssh:
[PYLIBSSH](https://github.com/ansible/pylibssh).

* SCP API library support.
* GSSAPI based authentication support.


## ansible.utils collection:
[UTILS](https://github.com/ansible-collections/ansible.utils).

* Move sub_plugin to plugins/sub_plugins directory.
* 23 new dns, ip and network test plugins.
* cli_parse plugin.

## ansible.network collection:

* Meta Collection group installer for supported network collections.