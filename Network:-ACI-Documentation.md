# ACI Documentation

## Using the ACI modules
*Examples for a simple ACI setup*

## ACI authentication

### Username/password authentication

### Client certificate authentication
*Explain how client certificate authentication works with ACI*
*Explain the issues related to repeated logins and anti-DoS measures*

## Using ACI REST with Ansible
*Explain how to use aci_rest*
*Include various examples from the official ACI REST documentation*

## Operational examples
*Show playbooks snippets for various common use-cases*
*- How to wait for the cluster to become fully-fit*

## Developing ACI modules
*Include Jacob's documentation*

## Testing ACI modules
You can test your `construct_url()` and `payload()` arguments without accessing APIC hardware by using the following python script:

```python
#!/usr/bin/python
import json
from ansible.module_utils.network.aci.aci import ACIModule, aci_argument_spec
from ansible.module_utils.basic import AnsibleModule

# Just another class mimicking a bare AnsibleModule class for construct_url and payload methods
class AltModule():
    params = dict(
        hostname='dummy',
        protocol='https',
        method='post', state='present',                                                                                                                     
    )

# A sub-class of ACIModule to overload __init__ (we don't need to log in)
class AltACIModule(ACIModule):
    def __init__(self):
        self.result = dict(changed=False)
        self.module = AltModule()

# Instantiate ACI module
aci = AltACIModule()

# Define the variables you need below
aep = 'AEP'
aep_domain = 'uni/phys-DOMAIN'

# Below test the construct_url arguments to see if it produced correct results
aci.construct_url(
    root_class=dict(
        aci_class='infraAttEntityP',
        aci_rn='infra/attentp-{}'.format(aep),
        filter_target='eq(infraAttEntityP.name, "{}")'.format(aep),
        module_object=aep,
    ),
    subclass_1=dict(
        aci_class='infraRsDomP',
        aci_rn='rsdomP-[{}]'.format(aep_domain),
        filter_target='eq(infraRsDomP.tDn, "{}")'.format(aep_domain),
        module_object=aep_domain,
    ),
)

# Below test the payload arguments to see if it produced correct results
aci.payload(
    aci_class='infraRsDomP',
    class_config=dict(tDn=aep_domain),
)

print json.dumps(aci.result, indent=4)
```

This will result in:
```json
{
    "url": "https://dummy/api/mo/uni/infra/attentp-AEP/rsdomP-[phys-DOMAIN].json", 
    "changed": false, 
    "filter_string": "?rsp-prop-include=config-only", 
    "proposed": {
        "infraRsDomP": {
            "attributes": {
                "tDn": "phys-DOMAIN"
            }
        }
    }
}
```

## Testing for sanity checks
You can run from your fork something like:

    $ test/runner/ansible-test sanity --python 2.7 lib/ansible/modules/network/aci/aci_aep.py