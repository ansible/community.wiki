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
- Check-mode support and improved idempotency -- *(jmcgill298)* [Solution provided Tuesday morning, waiting feedback]
- Dynamically construct payload (to avoid null-values) -- *(jmcgill298)* [Solution provided Tuesday morning, waiting feedback]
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
