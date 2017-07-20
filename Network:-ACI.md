## Community
- Dag Wieers (@dagwieers)
- Swetha Chunduri (@schunduri)

## TODO
- ~Upstream **aci_rest** to ship with Ansible v2.4 *(dagwieers)*
  [#26029](https://github.com/ansible/ansible/pull/26029)~
- ~Create ACI module_utils library *(dagwieers)*
  [#27070](https://github.com/ansible/ansible/pull/27070)~
- Upstream **aci_tenant** to ship with Ansible v2.4 *(schunduri)*
  [#26836](https://github.com/ansible/ansible/pull/26836)
- Module idempotency using before/after checking
  - This will bring us diff-support automagically !
  - Create function *aci_query* that returns filtered JSON output
- Improve ACI module_utils unit tests
- Add `use_proxy` and `proxy` support to ACI modules
- Look into certificate-handling
  - Modules to manage users and certificates
  - Parameters for authentication using certificates
- Integrate ACI Simulator into Shippable
- Add proper integration tests for ACI modules
- Check-mode support
  - Proper check-mode support will be hard, if not impossible to get
  - *May depend on the ACI module, so we could look into basic support for simple use-cases*
- Look into ACI notification handlers
  - *Maybe a generic module for waiting for some event to happen*
- What is needed for Tower support of ACI ?