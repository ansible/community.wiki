[![Github meraki issues](https://img.shields.io/github/issues/ansible/ansible/meraki.svg?label=meraki+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:meraki)
[![Github meraki PRs](https://img.shields.io/github/issues-pr/ansible/ansible/meraki.svg?label=meraki+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:meraki)
# Ansible modules for managing Meraki equipment

## Community
- [Kevin Breit](https://github.com/kbreit/) (@kbreit)
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)

## Open Issues
- Decide whether to use official Python API libraries or develop custom ones
- Fix redirect handling of HTTP 308 in urllib (py2 and py3) in Ansible's `fetch_url`
  [#36809](https://github.com/ansible/ansible/pull/36809)
- Modules do not respect Meraki’s rate limiting of 4 requests per second, per organization 

## API Issues
- Using HTTP (no SSL) turns PUT/POST/DELETE in to GET requests (on purpose?)
- API does not enforce Organizations to have unique names
- API idempotency issues
  - Requires POST for creating and PUT (id) for updating
  - DELETE is not idempotent, only works when exists

## Action Plan
### 2.6
- Create **meraki_rest** module for making RESTful calls to Meraki's Dashboard API
  [#36701](https://github.com/ansible/ansible/pull/36701)
  - Support YAML content
- Develop Meraki module_utils functions [#37801](https://github.com/ansible/ansible/pull/37801)
- Create modules for the following categories:
  * Organizations
  * Networks (basic manipulation of networks)
  * Devices
  * Administrators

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