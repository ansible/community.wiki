[![Github aci issues](https://img.shields.io/github/issues/ansible/ansible/aci.svg?label=aci+issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:aci)
[![Github aci PRs](https://img.shields.io/github/issues-pr/ansible/ansible/aci.svg?label=aci+PRs)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:aci)
# Ansible modules for managing Cisco ACI fabrics

## News
- **A basic set of ACI modules already ships with Ansible v2.4 !**
- **More ACI modules will ship with Ansible v2.5, contributors and contributions are welcome.**

## Community
- [Dag Wieers](https://github.com/dagwieers) (@dagwieers)
- [Swetha Chunduri](https://github.com/schunduri) (@schunduri)
- [Jacob McGill](https://github.com/jmcgill) (@jmcgill298)
- [Ramses Smeyers](https://github.com/rsmeyers) (@rsmeyers)
- [Bruno Calogero](https://github.com/brunocalogero) (@brunocalogero)

## Additional information
- [ACI Development documentation](https://github.com/ansible/community/wiki/Network:-ACI-Documentation)
- [Original ACI repository](https://github.com/datacenter/aci-ansible)
- [APIC Management Information Model reference](https://developer.cisco.com/media/mim-ref/)
- [APIC REST API Configuration Guide](https://www.cisco.com/c/en/us/td/docs/switches/datacenter/aci/apic/sw/2-x/rest_cfg/2_1_x/b_Cisco_APIC_REST_API_Configuration_Guide.html)

## Action plan
- ~**Signature-based authentication** -- @dagwieers~
  [#34451](https://github.com/ansible/ansible/pull/34451)
- **Persistent connection plugin for REST/ACI** -- @dagwieers
  - Hostname could be a list of APICs so playbooks still work if one is down or in maintenance
  - Centralize connection information (credentials, proxy, settings)
  - Add support for ports other than 80 and 443
- Add facts module(s) related to ACI, APIC, etc.
- **Create ACI Detailed Guide in upstream documentation**
  [Wiki: ACI Docs](https://github.com/ansible/community/wiki/Network:-ACI-Documentation)
- **Add proper examples for all ACI modules** -- @schunduri
- **Decide on result values and document them** -- @dagwieers
- Fix references in documentation to non-existing modules
  [aci-ansible#178](https://github.com/datacenter/aci-ansible#178)
- Remove old backup of aci-ansible repository -- @devarshishah3 @schunduri
  [aci-ansible#65](https://github.com/datacenter/aci-ansible#65)
- Integrate ACI Simulator into Shippable -- @devarshishah3
  - This is required if we want the modules to be tested automatically on every change
  - This is mandatory to guarantee quality (fit-for-purpose)
- Add proper integration tests for all ACI modules -- *See progress below* -- @schunduri
  - Not having integration tests does *not* mean the modules have not been tested, they're not tested automatically through Ansible CI (and we don't have an integrated ACI Simulator at this time anyway)
- Modules to manage users and certificates
- Look into ACI notification handlers
  - *Maybe a generic module for waiting for some event to happen*
- What is needed for ACI support in Tower ?

## Progress
### Added to Ansible v2.4 (with integration tests)
- **aci_ap** -- @schunduri
  ~[#27984](https://github.com/ansible/ansible/pull/27984)~
- **aci_bd** -- @jmcgill298 (*)
  ~[#28196](https://github.com/ansible/ansible/pull/28196)~
- aci_bd_subnet -- @jmcgill
  ~[#28202](https://github.com/ansible/ansible/pull/28202)~
- aci_config_rollback -- @jmcgill
  ~[#28784](https://github.com/ansible/ansible/pull/28784)~
- aci_config_snapshot -- @jmcgill
  ~[#28811](https://github.com/ansible/ansible/pull/28811)~
- **aci_contract** -- @dagwieers
  ~[#28093](https://github.com/ansible/ansible/pull/28093)~
- **aci_contract_subject** -- @schunduri
  ~[#28620](https://github.com/ansible/ansible/pull/28620)~
- aci_contract_subject_to_filter -- @jmcgill298
  ~[#28201](https://github.com/ansible/ansible/pull/28201)~
- **aci_epg** -- @schunduri (*)
  ~[#28207](https://github.com/ansible/ansible/pull/28207)~
- aci_epg_to_contract -- @jmcgill298
  ~[#28251](https://github.com/ansible/ansible/pull/28251)~
- aci_epg_to_domain -- @jmcgill298
  ~[#28203](https://github.com/ansible/ansible/pull/28203)~
- **aci_filter** -- @dagwieers
  ~[#28094](https://github.com/ansible/ansible/pull/28094)~
  ~[#28256](https://github.com/ansible/ansible/pull/28256)~
- aci_filter_entry -- @jmcgill298
  ~[#28200](https://github.com/ansible/ansible/pull/28200)~
- **aci_rest** -- @dagwieers
- **aci_tenant** -- @jmcgill298
  ~[#26836](https://github.com/ansible/ansible/pull/26836)~
  ~[#28090](https://github.com/ansible/ansible/pull/28090)~
  ~[#28255](https://github.com/ansible/ansible/pull/28255)~
- **aci_vrf** -- @jmcgill298
  ~[#28091](https://github.com/ansible/ansible/pull/28091)~

### Added to Ansible v2.4 (without integration tests)
- aci_aep -- @schunduri
  ~[#27987](https://github.com/ansible/ansible/pull/27987)~
  [#33996](https://github.com/ansible/ansible/pull/33996)
- aci_bd_to_l3out -- @jmcgill298
  ~[#28199](https://github.com/ansible/ansible/pull/28199)~
- aci_epg_monitoring_policy -- @dagwieers
  ~[#28140](https://github.com/ansible/ansible/pull/28140)~
- aci_intf_policy_fc -- @dagwieers
  ~[#28095](https://github.com/ansible/ansible/pull/28095)~
- aci_intf_policy_l2 -- @dagwieers
  ~[#28205](https://github.com/ansible/ansible/pull/28205)~
- aci_intf_policy_lldp -- @dagwieers
  ~[#28099](https://github.com/ansible/ansible/pull/28099)~
- aci_intf_policy_mcp -- @dagwieers
  ~[#28206](https://github.com/ansible/ansible/pull/28206)~
- aci_intf_policy_port_channel -- @dagwieers
  ~[#28141](https://github.com/ansible/ansible/pull/28141)~
- aci_intf_policy_port_security -- @dagwieers
  ~[#28142](https://github.com/ansible/ansible/pull/28142)~
- aci_l3out_route_tag_policy -- @dagwieers
  ~[#28204](https://github.com/ansible/ansible/pull/28204)~
- aci_taboo_contract -- @dagwieers
  ~[#28144](https://github.com/ansible/ansible/pull/28144)~
- aci_tenant_action_rule_profile -- @dagwieers
  ~[#28139](https://github.com/ansible/ansible/pull/28139)~
- aci_tenant_ep_retention_policy -- @schunduri
  ~[#28642](https://github.com/ansible/ansible/pull/28642)~
- aci_tenant_span_dst_group -- @dagwieers
  ~[#28143](https://github.com/ansible/ansible/pull/28143)~
- aci_tenant_span_src_group -- @jmcgill298
  ~[#28644](https://github.com/ansible/ansible/pull/28644)~
- aci_tenant_span_src_group_to_dst_group -- @jmcgill298
  ~[#28645](https://github.com/ansible/ansible/pull/28645)~

### Added in v2.5 (with integration tests)
- **aci_encap_pool** (fvns:VlanInstP) -- @jmcgill289
- **aci_encap_pool_range** (fvns:EncapBlk) -- @jmcgill298

### Needs review / changes
- aci_aaa_login_domain -- @schunduri
- **aci_aaa_user_certificate** (aaa:UserCert) -- @dagwieers
  [#34602](https://github.com/ansible/ansible/pull/34602)
- **aci_access_port_to_interface_policy_leaf_profile** - Add interface selector to interface policy profiles - (infra:AccPortP|infra:HPortS|infra:RsAccBaseGrp|infra:PortBlk) -- @brunocalogero
  [#34398](https://github.com/ansible/ansible/pull/34398)
- aci_aep_to_domain (infra:RsDomP) -- @dagwieers
  [#33942](https://github.com/ansible/ansible/pull/33942)
- **aci_domain** (*:DomP) -- @dagwieers
  [#34011](https://github.com/ansible/ansible/pull/34011)
- aci_domain_to_encap_pool (infra:RsVlanNs) -- @dagwieers
  [#34123](https://github.com/ansible/ansible/pull/34123)
- **aci_domain_to_vlan_pool** (infra:RsVlanNs) -- @dagwieers
  [#34402](https://github.com/ansible/ansible/pull/34402)
- **aci_firmware_download** (firmware:oSource) -- @dagwieers
- **aci_interface_policy_leaf_profile** - Add interface policy profile (infra:AccPortP) -- @brunocalogero
  [#34364](https://github.com/ansible/ansible/pull/34364)
- **aci_interface_selector_to_switch_policy_leaf_profile** (infra:NodeP|infra:RsAccPortP) -- @brunocalogero
  [#34098](https://github.com/ansible/ansible/pull/34098)
- **aci_switch_leaf_selector** (infra:LeafS, infra:NodeBlk, infra:RsAccNodePGrp) -- @brunocalogero
  [#34041](https://github.com/ansible/ansible/pull/34041)
- **aci_switch_policy_leaf_profile** (infra:NodeP) -- @brunocalogero
  [#33955](https://github.com/ansible/ansible/pull/33955)
- **aci_vlan_pool** - Add VLAN pools (fv:nsVlanInstP) -- @dagwieers
  [#34650](https://github.com/ansible/ansible/pull/34650)
- **aci_vlan_pool_encap_block** - Add VLAN pool encap blocks (fv:nsEncapBlk) -- @dagwieers
  [#34653](https://github.com/ansible/ansible/pull/34653)

### Needed
- **aci_aaa_user** (aaa:User) -- @dagwieers
- **aci_aaa_user_security_domain** (aaa:UserDomain) -- @dagwieers
- ~**aci_access_port_to_interface_policy_leaf_profile** - Add interface selector to interface policy profiles - infra:AccPortP|infra:HPortS|infra:RsAccBaseGrp|infra:PortBlk -- @brunocalogero~
    - ~_**aci_accessport_block** (infra:PortBlk)_~
    - ~_**aci_accessport_selector** (infra:HPortS)_~
    - ~_**aci_accessport_selector_to_policy_group** (infra:RssAccBaseGrp)_~
    - _**aci_intf_profile_to_accessport_selector** (infra:RssAccPortP)_
    - ~_**aci_leaf_interface** (infra:AccPortP)_~
- ~**aci_aep** - Add AEP - infra:AttEntityP | infra:ProvAcc (_update existing_)~
    - ~_**aci_aep_infra** (infra:ProvAcc)_~ [#33996](https://github.com/ansible/ansible/pull/33996)
    - _**aci_aep_to_policy_group** (infra:RsAttEntP)_
- aci_bd_dhcp_association
- aci_fabric_inventory
- **aci_fabric_node** (fabric:NodeIdentP) -- @dagwieers
- ~**aci_interface_selector_to_switch_policy_leaf_profile** - Add interface selector profiles to switch policy profile - infra:NodeP|infra:RsAccPortP~
- ~**aci_interface_policy_leaf_profile** - Add interface policy profile - infra:AccPortP -- @brunocalogero~
- **aci_interface_policy_leaf_policy_group**
    - Add interface policy group VPC/port-channel - infra:AccBndlGrp
    - Add interface policy group - infra:AccPortGrp
- aci_l3out
- ~**aci_leaf_selector_to_switch_policy_leaf_profile** - Add leaf selectors to switch policy profiles - 	infra:NodeP|infra:LeafS|infra:NodeBlk -- @brunocalogero~
    - ~**aci_switch_leaf_selector** (infra:LeafS)~
    - ~**aci_switch_leaf_selector_node_block** (infra:NodeBlk)~
- **aci_static_binding_to_epg** (fv:RsPathAtt) - Create static paths
- **aci_switch_policy_vpc_protection_group** - Create VPC protection group (fabric:ExplicitGEp|fabric:NodePEp)
- aci_taboo_contract_subject
- aci_vmm_controller (vmm:CtrlrP) -- @dagwieers

Any functionality that is missing from the above modules can be implemented using the **aci_rest** module which gives access to anything available in ACI.

If you feel up to it, you can implement your own ACI modules by looking at the existing ones. **We made it quite easy to create your own ACI modules.** Challenge accepted ?

***
## Proposal

### __Configuration - access policies__
- Switch Profiles (COMMON) (__aci_switch_leaf_profile__)- aci_l3out
- Interface Policy Groups (COMMON)
- Interface Profiles (VERY COMMON, creating Leaf Interface Profiles)
- Creating FEX profiles (NOT VERY COMMON)
- Interface Selectors (VERY COMMON, related to interface profile) 
- ~Domains - Physical / External Bridged / External Routed (VERY COMMON, creating + Adding physical domain - association / VMM domain association (under application EPGs)) (__aci_domain__)~
- ~Vlan Pools (COMMON, adding new vlan to existing vlan pool) (__aci_domain_to_encap_pool__)~

### __Configuration - EPGs__
- Static Bindings to EPGs ((path: tenant/application-profile/application_epgs/static-ports) (Deploy Static EPG on PC, VPC or interface), VERY COMMON)
- Removing Static Bindings to EPGs (COMMON)
- Creating EPG Subnets(adding subnets to EPG on top, NOT COMMON)

### __Configuration - Networking__
* L3Out creation (not daily -> one time thing, not necessary to be automated, although contracts and networks are more frequent (relatively common), adding and removing would be the piece of L3out would be necessary)
  - Logical Node Profiles (NOT COMMON)
  - Logical Interface Profiles (NOT COMMON)
  - Networks (COMMON)
  - Contracts (COMMON)

### __Configuration - inventory management addresses__ (COMMON)
(all these bullets are related when setting new switch up)
- when putting new switch and setting inband and oob addresses (COMMON)
- ip address Pools(COMMON)
- node management addresses (COMMON)
- managed mode connectivity groups (COMMON)
- updating of management addresses (VERY COMMON)

### __Configuration - protocol policies__ (Fabric policies)
- Date/Time (NTP) Policy (NOT COMMON, one time fab setup)
- SNMP Policy (NOT COMMON, one time fab setup)
- TACACS Policy (NOT COMMON, one time fab setup)
- BGP route reflectors (NOT COMMON, one time fab setup)
- Syslog / Monitoring Destinations (NOT COMMON, one time fab setup)
- DHCP Protocol Policy creation (NOT COMMON, one time)
- DHCP relay applied to bridge domain (COMMON) (__aci_bd_dhcp_association__)
- DNS - Global Policies (NOT COMMON, one time fab setup)

### __Operational - Queries__
- ~Query APIC Cluster health (COMMON)~ (@dagwieers)
  [Wiki Docs](https://github.com/ansible/community/wiki/Network:-ACI-Documentation#waiting-for-cluster-to-be-fully-fit)
- find ip script (VERY COMMON --> used by IDO)
- Find all endpoints in Fabric or specific switch (COMMON)
- Contract Checker (identifies all contracts between any two endpoints, source/destination and handles response(if policy allows them to talk or not)) (COMMON)
- Checking if VLAN is in use (COMMON)
- Query operations - DNQuery, ClassQuery (VERY COMMON)
- Visore type queries/filters (VERY COMMON)
- Endpoint lookups on leafs (COMMON)
- Identification of stale tunnels (COMMON)
- Interface CRC checks per switch(es) (COMMON)

### __Actions on Fabric__
(Avoided in prod., mainly used in LAB)
- Decommission APIC
- Decommission Switch
- Recommission Switch (pre-provision switch)
- Disable port(s)
- Enable port(s)
- Reload switch
- Reload APIC --> We have a playbook for this (@dagwieers)


## ACI-Lab scenarios
### Task023: Register leaves and spines
- Registering leaves and spines (fabric:NodeIdentP)

### Task031: Load ACI software
- Load software image (firmware:OSource)

### Task041: Create NXOS ACI topology scenario 1
- Create l3out (l3ext:Out)

### Task073: SCVMM step03
- ~Configure VLAN pool (fvns:VlanInstP)~
- Configure a VMM domain
  - (vmm:ProvP)
    - ~Create virtual domain (vmm:DomP)~
      - ~Bind to VLAN pool (infra:RsVlanNs)~
      - Adding VMM controller, e.g. SCVMM (vmm:CtrlrP)
- Configure switch profile
  - ~Create a switch profile (infra:NodeP)~
  - ~Create a leaf selector (infra:LeafS)~
  - ~Create a leaf selector nodeblock (infra:NodeBlk)~
  - ~Bind switch profile with ?? (infra:RsAccPortP)~
- Create an interface policy group and selector
  - (infra:AccPortP)
    - (infra:HPortS)
      - (infra:PortBlk)
      - (infra:RsAccBaseGrp)
    - (infra:RsAttEntP)
- ~Add Admin SSL certificate~
  - ~**aci_aaa_user_certificate** (aaa:UserCert)~

## aci-model role
- Create OSPFinterface policy profile (ospf:IfPol)
- ~Create switch policy profile (infra:NodeP)~
- ~Add leaf selectors to switch policy profile (infra:NodeP|infra:LeafS|infra:NodeBlk)~
- Add interface policy profiles (infra:AccPortP)
- ~Link interface selector profiles to switch policy profiles (infra:NodeP|infra:RsAccPortP)~
- Add interface selector to interface policy profiles (infra:AccPortP|infra:HPortS|infra:PortBlk|infra:RsAccBaseGrp)
- Add interface policy group VPCs (infra:AccBndlGrp|infra:RsL2*|infra:RsHIfPol|...)
- ~**aci_vlan_pool**: Add Encap pools (fvns:VlanInstP)~
- ~**aci_vlan_pool_encap_block**: Add encap blocks to VLAN pools (fvns:VlanInstP|fvns:EncapBlk)~
- ~**aci_domain**: Add physical/routed domain (infra:DomP)~
- ~**aci_aep_to_domain**: Link AEPs to domain (infra:RsDomP)~
- ~**aci_domain_to_vlan_pool**: Link domain to VLAN pool (*:DomP|infra:RsVlanNs)~
- Create static paths (fv:RsPathAtt)
- Create VPC protection group (fabric:ExplicitGEp|fabric:NodePEp)

## DONE
- ~Upstream **aci_rest** to ship with Ansible v2.4 *(@dagwieers)*
  [#26029](https://github.com/ansible/ansible/pull/26029)~
- ~Create ACI module_utils library *(@dagwieers)*
  [#27070](https://github.com/ansible/ansible/pull/27070)~
  - ~Make ACI modules idempotent *(@dagwieers)*~
  - ~Make ACI modules declarative *(@dagwieers)*~ 
  - ~Add diff-mode support *(@dagwieers)*~
- ~Upstream **aci_tenant** to ship with Ansible v2.4 *(schunduri)*
  [#26836](https://github.com/ansible/ansible/pull/26836)~
- ~Improve ACI module_utils unit tests *(@dagwieers)*~
- ~Add `use_proxy` and proxy support to ACI modules *(@dagwieers)*
  [#27735](https://github.com/ansible/ansible/pull/27735)~
- Look into certificate-handling
  - ~Parameters for authentication using certificates -- *(@dagwieers)*
    [#27738](https://github.com/ansible/ansible/pull/27738)~
- ~Check-mode support and improved idempotency -- *(jmcgill298)*~
- ~Add Travis python syntax checking, analysis and PEP8 checks -- *(@dagwieers)*~
- ~Dynamically construct payload (to avoid null-values) -- *(jmcgill298)*~
- ~Generate module documentation on [aci-ansible](https://github.com/datacenter/aci-ansible) -- *(@dagwieers)*~
- ~Subnet to BD mappings are not 1-to-1, so in order to properly manage Subnets, a separate aci_subnet module should be created~ *(jmcgill298)*
- ~Fix proper short_description and description~
- ~Set defaults as it was designed in the documentation -- *(@jmcgill298)*~
- ~Test integer values are within range -- *(@jmcgill298)*~
- ~Move development upstream -- *@dagwieers*~
