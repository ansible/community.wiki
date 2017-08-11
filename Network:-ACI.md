## Community
- [[Dag Wieers|https://github.com/dagwieers]] (@dagwieers)
- [[Swetha Chunduri|https://github.com/schunduri]] (@schunduri)
- [[Jacob McGill|https://github.com/jmcgill]] (@jmcgill298)

## Action plan
- ~Upstream **aci_rest** to ship with Ansible v2.4 *(dagwieers)*
  [#26029](https://github.com/ansible/ansible/pull/26029)~
- ~Create ACI module_utils library *(dagwieers)*
  [#27070](https://github.com/ansible/ansible/pull/27070)~
  - ~Make ACI modules idempotent *(dagwieers)*~
  - ~Make ACI modules declarative *(dagwieers)*~ 
  - ~Add diff-mode support *(dagwieers)*~
- ~Upstream **aci_tenant** to ship with Ansible v2.4 *(schunduri)*
  [#26836](https://github.com/ansible/ansible/pull/26836)~
- ~Improve ACI module_utils unit tests *(dagwieers)*~
- Convert and upstream [[Cisco's ACI modules|https://github.com/datacenter/aci-ansible]] one-by-one *(schunduri)*
- ~Add `use_proxy` and proxy support to ACI modules *(dagwieers*)
  [#27735](https://github.com/ansible/ansible/pull/27735)~
- Look into certificate-handling
  - Modules to manage users and certificates
  - ~Parameters for authentication using certificates -- *(dagwieers)*
    [#27738](https://github.com/ansible/ansible/pull/27738)~
- ~Check-mode support and improved idempotency -- *(jmcgill298)*~
- ~Dynamically construct payload (to avoid null-values) -- *(jmcgill298)*~
- Make tenant names optional when querying objects -- *See aci_vrf as example*
- Use tenant name when provided when querying objects -- *See aci_vrf as example*
- Add proper integration tests for ACI modules
- Integrate ACI Simulator into Shippable
- Subnet to BD mappings are not 1-to-1, so in order to properly manage Subnets, a separate aci_subnet module should be created.

## Ideas
- Look into ACI notification handlers
  - *Maybe a generic module for waiting for some event to happen*
- What is needed for ACI support in Tower ?
- Add support for ports other than 80 and 443
- Add support for provider
- Add facts module

## Progress
- ~aci_rest.py -- @dagwieers~
- aci_fabric_inventory.py -- *Special case* -- @schunduri
- ~aci_tenant.py -- @jmcgill~ ~[[#26836|https://github.com/ansible/ansible/pull/26836]]~
- ~aci_context.py -- @jmcgill~
- aci_bridge_domain.py -- @jmcgill *Special case*
- aci_anp.py -- @schunduri -- [[#27984|https://github.com/ansible/ansible/pull/27984]]
- ~aci_filter.py -- @dagwieers~
- aci_contract.py -- @dagwieers
- aci_epg.py -- *Special case* -- @schunduri
- aci_contract_subjects.py -- @schunduri
- aci_filter_entry.py -- @jmcgill
- aci_aep.py -- @schunduri [[#27987|https://github.com/ansible/ansible/pull/27987]]
- aci_action_rule_profile.py
- aci_dhcp_association.py
- aci_epg_domain_binding.py
- aci_epr.py -- @schunduri
- aci_fiber_channel_policy -- @dagwieers
- aci_l2_interface_policy.py -- @dagwieers
- aci_l3Out.py
- aci_lldp_interface_policy.py -- @dagwieers
- aci_login_domain.py -- @schunduri
- aci_mcp_interface.py --@schunduri
- aci_monitoring_policy.py -- @dagwieers
- aci_port_channel_interface.py -- @schunduri
- aci_port_security.py -- @schunduri
- aci_route_tag_policy.py -- @dagwieers
- aci_span_dst_group.py
- aci_span_src_group.py
- aci_taboo_contracts.py 