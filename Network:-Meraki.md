[![Github meraki issues](https://img.shields.io/github/issues/ansible/ansible/meraki.svg?label=meraki+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:meraki)
[![Github meraki PRs](https://img.shields.io/github/issues-pr/ansible/ansible/meraki.svg?label=meraki+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:meraki)
# Ansible modules for managing Meraki equipment

## News
- **Ansible v2.7 now ships with [11 Meraki modules](https://docs.ansible.com/ansible/devel/modules/list_of_network_modules.html#meraki) !**
- Feedback is very much appreciated.

## Community
- [Kevin Breit](https://github.com/kbreit/) (@kbreit)
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)

## Feedback
I am *very* much looking for feedback on how you use, or would use, these modules. Please submit issues on the [Ansible New Issues page](https://github.com/ansible/ansible/issues/new/choose) if you would like to see functionality changed or enhanced.

## Open Issues
- Modules do not respect Meraki’s rate limiting of 5 requests per second, per organization 

## API Issues
- Using HTTP (no SSL) turns PUT/POST/DELETE in to GET requests (on purpose?)
- API does not enforce Organizations to have unique names
- API idempotency issues
  - Requires POST for creating and PUT (id) for updating
  - DELETE is not idempotent, only works when exists
- VLANs are not enabled by default on a network. Ansible 2.8 or 2.9 will have support for enabling and disabling VLANs via the API. In the meantime, a network must have VLANs enabled via the Dashboard web interface.

## Public Modules
- [meraki_organization](https://docs.ansible.com/ansible/latest/modules/meraki_organization_module.html#meraki-organization-module)
- [meraki_network](https://docs.ansible.com/ansible/latest/modules/meraki_network_module.html#meraki-network-module)
- [meraki_admin](https://docs.ansible.com/ansible/latest/modules/meraki_admin_module.html#meraki-admin-module)
- [meraki_snmp](https://docs.ansible.com/ansible/latest/modules/meraki_snmp_module.html#meraki-snmp-module)

## Action Plan
### Future
* Develop Meraki connection plugin (uncertain)
* Create modules for the following categories:
  * Clients
  * Static route
  * MX VPN firewall
  * MX cellular firewall
  * Network VPN settings
  * Wireless health facts
  * Syslog server configuration
  * BLE
  * Webhook HTTP configuration
  * Service access controls
* Add support for new features
  * Network alert configuration
  * Enable/disable VLANs on network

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