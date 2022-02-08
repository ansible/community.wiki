Status: **PLANNED**

*This is an uncommitted roadmap for 2021 Jun-Dec (some things might get dropped or added over the period).* 

Feedback welcome in `#ansible-network` on IRC Libera.chat or on [Slack](https://join.slack.com/t/ansiblenetwork/shared_invite/enQtNTU4ODIyNzA1MDkyLWM1YWU2YzUyNjc5ZGIxZjU0YWY2OGYzMGJkMzZmYjE4MzU0YzEyNDVhMDAzYzFmYWQ4NDAwM2ZiMTUxMDYyZTY).

## Ansible Network Working Group:

[Network Group](https://github.com/ansible/community/wiki/Network).

## Follow our progress:

[GitHub Project Board](https://github.com/orgs/ansible-collections/projects/3).

## Network Platform Collections: 
[EOS](https://github.com/ansible-collections/eos), [NXOS](https://github.com/ansible-collections/nxos), [IOS](https://github.com/ansible-collections/ios), [IOS-XR](https://github.com/ansible-collections/iosxr), [JUNOS](https://github.com/ansible-collections/junos), [VYOS](https://github.com/ansible-collections/vyos).

### New network resource modules:
* eos_snmp_server
* eos_hostname
* eos_banner_global
* eos_spanning_tree
* ios_snmp_server
* ios_hostname
* ios_banner_global
* ios_spanning_tree
* nxos_snmp_server
* nxos_hostname
* nxos_banner_global
* nxos_spanning_tree
* junos_snmp_server
* junos_hostname
* junos_banner_global
* junos_spanning_tree
* iosxr_snmp_server
* iosxr_hostname
* iosxr_banner_global
* iosxr_spanning_tree
* vyos_snmp_server
* vyos_hostname
* vyos_banner_global
* vyos_spanning_tree

### Network resource module enhancements:
* Modify fact gathering logic into resource module code path - Gather facts ends up as an action plugin, Derive argspec from doc string

## ansible.netcommon collection:
[NETCOMMON](https://github.com/ansible-collections/ansible.netcommon).

* Move Base terminal/cliconf plugin to netcommon from core.
* Make libssh default connection plugin
* Enable “import modules” default
* GRPC connection plugin work
* Opt-in sensitive value masking feature to replace AnsibleModule’s no_log 
* GRPC connection plugin work 
* log_messages enhancement to get messages to the controller faster (related https://github.com/ansible/ansible/pull/76430)


## ansible.utils collection:
[UTILS](https://github.com/ansible-collections/ansible.UTILS).

* validate config action plugin
* ip filter test plugins
* Recursive plugins
* fact_diff as filter/lookup plugin

## ansible-pylibssh:
[PYLIBSSH](https://github.com/ansible/pylibssh).

* Make libssh default connection plugin

## ansible_plugin_builder collection:
[ansible_plugin_builder] (https://github.com/ansible-collections/ansible.plugin_builder)

## community.yang collection:
[yang] (https://github.com/ansible-collections/community.yang)

* Create and release ansible.yang collection
* Improve unit test/integration test coverages
* Plugin to list yang modules dependency for a given yang module
* RESTCONF plugin support
