[![GitHub meraki issues](https://img.shields.io/github/issues/ansible/ansible/meraki.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:meraki)
[![GitHub meraki PRs](https://img.shields.io/github/issues-pr/ansible/ansible/meraki.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:meraki)

THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).

# Ansible modules for managing Meraki equipment

## News
- Ansible 2.9 is likely to be a release with lots of changes to the Meraki modules. They may break your playbooks so keep an eye on this page for details on all changes.
- **Ansible v2.8 now ships with [14 Meraki modules](https://docs.ansible.com/ansible/devel/modules/list_of_network_modules.html#meraki) !**
- Feedback is very much appreciated.

## Community
|Name               |GitHub (+ IRC)                                    |Role      |Affiliation   |
|:------------------|:-------------------------------------------------|:---------|:-------------|
|**Kevin Breit**    |[kbreit](https://github.com/kbreit) / mrproper    |Lead      |              |

*Add yourself to this list as a [Reviewer (help review PRs)](https://github.com/ansible/community/wiki/Roles#reviewer)
or as a [Member (discuss issues/roadmap)](https://github.com/ansible/community/wiki/Roles#member).*

## Feedback
I am *very* much looking for feedback on how you use, or would use, these modules. Please submit issues on the [Ansible New Issues page](https://github.com/ansible/ansible/issues/new/choose) if you would like to see functionality changed or enhanced.

## Open Issues
- Modules do not respect Meraki’s rate limiting of 5 requests per second, per organization. Do not use Ansible forking or async with Meraki until the rate limiting is supported.

## API Issues
- Using HTTP (no SSL) turns PUT/POST/DELETE in to GET requests (on purpose?)
- API does not enforce Organizations to have unique names
- API idempotency issues
  - Requires POST for creating and PUT (id) for updating
  - DELETE is not idempotent, only works when exists
- VLANs are not enabled by default on a network. Ansible 2.9 will have support for enabling and disabling VLANs via the API. In the meantime, a network must have VLANs enabled via the Dashboard web interface.

## Public Modules
- [meraki_organization](https://docs.ansible.com/ansible/latest/modules/meraki_organization_module.html#meraki-organization-module)
- [meraki_network](https://docs.ansible.com/ansible/latest/modules/meraki_network_module.html#meraki-network-module)
- [meraki_admin](https://docs.ansible.com/ansible/latest/modules/meraki_admin_module.html#meraki-admin-module)
- [meraki_snmp](https://docs.ansible.com/ansible/latest/modules/meraki_snmp_module.html#meraki-snmp-module)
- [meraki_config_template](https://docs.ansible.com/ansible/latest/modules/meraki_config_template_module.html#meraki-config-template-module)
- [meraki_device](https://docs.ansible.com/ansible/latest/modules/meraki_device_module.html#meraki-device-module)
- [meraki_mr_l3_firewall](https://docs.ansible.com/ansible/latest/modules/meraki_mr_l3_firewall_module.html#meraki-mr-l3-firewall-module)
- [meraki_mx_l3_firewall](https://docs.ansible.com/ansible/latest/modules/meraki_mx_l3_firewall_module.html#meraki-mx-l3-firewall-module)
- [meraki_snmp](https://docs.ansible.com/ansible/latest/modules/meraki_snmp_module.html#meraki-snmp-module)
- [meraki_ssid](https://docs.ansible.com/ansible/latest/modules/meraki_ssid_module.html#meraki-ssid-module)
- [meraki_switchport](https://docs.ansible.com/ansible/latest/modules/meraki_switchport_module.html#meraki-switchport-module)
- [meraki_vlan](https://docs.ansible.com/ansible/latest/modules/meraki_vlan_module.html#meraki-vlan-module)
- [meraki_syslog](https://docs.ansible.com/ansible/latest/modules/meraki_syslog_module.html)
- [meraki_content_filtering](https://docs.ansible.com/ansible/latest/modules/meraki_content_filtering_module.html)
- [meraki_static_route](https://docs.ansible.com/ansible/latest/modules/meraki_static_route_module.html)

## Action Plan

For details of Meraki related issues and pull request status, please see the [Ansible Meraki Trello board](https://trello.com/b/EGuIYHRI/ansible).

### 2.9
**Completed**
* Modules always return data. Make it actually idempotent.

**In Progress**
* Convert returned data from camelCase to snake_case
* Develop Meraki connection plugin (uncertain)
* Enable/disable VLANs on network
* Massive bugfix and code quality improvements
* Add support for check mode
* Create modules for the following categories:
  * MX layer 7 firewall rules
  * MX malware protection settings
  * Clients
  * MX VPN firewall
  * MX cellular firewall
  * Network VPN settings

### Future
* Support for forthcoming BulkAction API, if appropriate
* Wireless health facts
* BLE
  * Webhook HTTP configuration
  * Service access controls
* Add support for new features
  * Network alert configuration

## Integration Tests
Each Meraki module includes a suite of integration tests which help validate module functionality. Running the test is easy once you do a couple of setup steps.

1. Setup your development environment as described at the [Ansible Module Development](https://docs.ansible.com/ansible/latest/dev_guide/developing_modules_general.html) web page. If you've already done this, run `$ . venv/bin/activate && . hacking/env-setup` from the root directory of the Ansible code base.
2. Rename the template file located at `/test/integration/inventory.networking.template` to `/test/integration/inventory.networking`.
3. Edit the `inventory.networking` file with the following variables:
  * `auth_key` - Authentication key as provided by the Meraki Dashboard. Required for all modules.
  * `test_org_name` - Name of organization which your tests will be conducted in. Required for most modules.
  * `test_org_id` - ID number of the organization which your tests will be conducted in. Required for some modules. Use the meraki_organization module to find the ID for the organization as this information isn't available in the dashboard.
  * `test_net_name` - Name of the network which your tests will be conducted in. Required for most modules.
  * `test_net_id` - ID number of the network which your tests will be conducted in. Required for some modules. Use the meraki_network module to find the ID of the network as this information isn't available in the dashboard.