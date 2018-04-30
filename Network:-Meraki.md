[![Github meraki issues](https://img.shields.io/github/issues/ansible/ansible/meraki.svg?label=meraki+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:meraki)
[![Github meraki PRs](https://img.shields.io/github/issues-pr/ansible/ansible/meraki.svg?label=meraki+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:meraki)
# Ansible modules for managing Meraki equipment

## Community
- [Kevin Breit](https://github.com/kbreit/) (@kbreit)
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)

## Open Issues
- Decide whether to use official Python API libraries or develop custom ones
- Modules do not respect Meraki’s rate limiting of 4 requests per second, per organization 

## API Issues
- Using HTTP (no SSL) turns PUT/POST/DELETE in to GET requests (on purpose?)
- API does not enforce Organizations to have unique names
- API idempotency issues
  - Requires POST for creating and PUT (id) for updating
  - DELETE is not idempotent, only works when exists

## Action Plan
### 2.6
- Create modules for the following categories:

  * Meraki module_utils  [#38773](https://github.com/ansible/ansible/pull/38773)
  * REST interface [#36701](https://github.com/ansible/ansible/pull/36701)
  * Organizations
      * List organizations the user has privileges on - In development [#38773](https://github.com/ansible/ansible/pull/38773)
      * Return an organization - In development [#38773](https://github.com/ansible/ansible/pull/38773)
      * Update an organization - In development [#38773](https://github.com/ansible/ansible/pull/38773)
      * Create a new organization - In development [#38773](https://github.com/ansible/ansible/pull/38773)
      * Create a new organization by cloning the addressed organization - In development [#38773](https://github.com/ansible/ansible/pull/38773)

  * Devices
      * Claim device, license key, or order into an organization - Planned
      * Return license state for an organization - Planned
      * Return the inventory for an organization - Planned

  * SNMP
      * Return the SNMP settings for an organization - Planned
      * Update the SNMP settings for an organization - Planned

  * Networks (basic manipulation of networks)
      * List networks in an organization - In development
      * Return a network -  In development
      * Update a network -  In development
      * Create a network -  In development
      * Delete a network - Planned
      * Bind a network to a template - Planned
      * Unbind a network from a template - Planned

  * Devices
      * List devices in a network - Planned
      * Return a single device - Planned
      * Return an array containing the uplink information for a device - Planned
      * Update the attributes of a device - Planned
      * Claim a device into a network - Planned
      * Remove a single device - Planned
      * List LLDP and CDP information for a device - Planned

  * Administrators
      * List the dashboard administrators in an organization - In development
      * Create a new dashboard administrator - In development
      * Update an administrator - In development
      * Revoke all access for an administrator within an organization - In development

### Future
* Develop Meraki connection plugin (uncertain)
* Create modules for the following categories:
  * Clients
  * Group policies
  * Configuration templates
  * MR L3 firewall
  * MX L3 firewall
  * MX VPN firewall
  * Network VPN settings