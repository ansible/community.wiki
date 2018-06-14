[![Github meraki issues](https://img.shields.io/github/issues/ansible/ansible/meraki.svg?label=meraki+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:meraki)
[![Github meraki PRs](https://img.shields.io/github/issues-pr/ansible/ansible/meraki.svg?label=meraki+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:meraki)
# Ansible modules for managing Meraki equipment

## Community
- [Kevin Breit](https://github.com/kbreit/) (@kbreit)
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)

## Open Issues
- Modules do not respect Meraki’s rate limiting of 5 requests per second, per organization 

## API Issues
- Using HTTP (no SSL) turns PUT/POST/DELETE in to GET requests (on purpose?)
- API does not enforce Organizations to have unique names
- API idempotency issues
  - Requires POST for creating and PUT (id) for updating
  - DELETE is not idempotent, only works when exists

## Action Plan
### 2.6
- Merged
  * Meraki module_utils  [#38773](https://github.com/ansible/ansible/pull/38773)
  * Organizations [#38773](https://github.com/ansible/ansible/pull/38773)
      * List organizations the user has privileges on
      * Return an organization
      * Update an organization
      * Create a new organization
      * Create a new organization by cloning the addressed organization

  * SNMP [#39882](https://github.com/ansible/ansible/pull/39882)
      * Return the SNMP settings for an organization - In development
      * Update the SNMP settings for an organization - In development

  * Networks (basic manipulation of networks) [#39782](https://github.com/ansible/ansible/pull/39782)
      * List networks in an organization - In development
      * Return a network -  In development
      * Update a network -  In development
      * Create a network -  In development
      * Delete a network - In development

  * Administrators [39837](https://github.com/ansible/ansible/pull/39837)
      * List the dashboard administrators in an organization - In development
      * Create a new dashboard administrator - In development
      * Update an administrator - In development
      * Revoke all access for an administrator within an organization - In development

### 2.7
  * Configuration templates
     * Query configuration templates - In development
     * Remove configuration template - In development

  * Networks
      * Bind a network to a template - In development
      * Unbind a network from a template - In development

  * REST interface [#36701](https://github.com/ansible/ansible/pull/36701)

  * Group policies
      * Query group policies for a network - In development

  * Devices
      * List devices in a network - In development
      * Return a single device - In development
      * Return an array containing the uplink information for a device - In development
      * Update the attributes of a device - In development
      * Claim a device into a network - In development
      * Remove a single device - In development
      * List LLDP and CDP information for a device - In development

  * VLAN
     * List VLANs in network - In development
     * Return a single VLAN - In development
     * Create a new VLAN - In development
     * Update a VLAN - In development
     * Delete a VLAN - In development

### Future
* Develop Meraki connection plugin (uncertain)
* Create modules for the following categories:
  * Clients
  * MR L3 firewall
  * MX L3 firewall
  * MX VPN firewall
  * Network VPN settings
  * Switchport
  * Static routes
  * SSID