# Ansible modules for managing Meraki equipment

## Open Issues
* Decide whether to use official Python API libraries or develop custom ones

## Action Plan
2.6:
* Create basic `meraki_rest` module for flexibility in making RESTful calls to Meraki's Dashboard API
* Create modules for the following categories:
  * Organizations
  * Networks (basic manipulation of networks)
  * Devices
  * Administrators
* Develop meraki module utility functions

2.7:
* Create modules for the following categories:
  * Clients
  * Group policies
  * Configuration templates

2.8:
* Create modules for the following categories:
  * MR L3 firewall
  * MX L3 firewall
  * MX VPN firewall
  * Network VPN settings


## Community
* [Kevin Breit](https://github.com/kbreit/) (@kbreit)

