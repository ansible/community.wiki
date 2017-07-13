*This document lists the progress of various ongoing cleanup actions*

## Tests to update to stop using requirements.txt
- filters ( `json_query` -> `jmespath`  )
- expect ( `expect` )
- htpasswd ( `passlib` )
- user ( `passlib` on OSX )
- password_hash ( `passlib` on OSX )


## Tests that use external dependencies, and therefore are occasionally unstable
A number of pull data over http(s) (and other protocols) occasionally these fail due to unrelated issues.
The integration test should setup what it needs locally.
We shouldn't add more into `httptester` for the reasons stated in https://github.com/ansible/ansible/issues/16864

Files pulled from `ansible-ci-files.s3.amazonaws.com/` are OK.

- apt
- apt_repository
- get_url
- git
- yum
- yum_repository
- zipper_repository
- and others

- List of tests here, and what should be used instead

## List of important modules that don't have integration tests

Generated using:
`sqlite> select m.namespace || '/' || m.module from modules m join module_coverage mc on m.module = mc.module where m.supported_by == 'core' and m.namespace != 'windows' and mc.coverage == 0 and mc.lines > 4 order by m.module;`

- files/acl
- utilities/logic/async_status
- packaging/os/rhn_channel
- packaging/os/rhn_register
- packaging/os/rpm_key
- system/iptables
- system/seboolean
- system/selinux
- network/eos/eos_facts - With Networking Team
- network/eos/eos_vlan - With Networking Team
- network/eos/eos_vrf - With Networking Team
- network/ios/ios_facts - With Networking Team
- network/junos/junos_interface - With Networking Team
- network/junos/junos_system - With Networking Team
- network/junos/junos_user - With Networking Team
- network/junos/junos_vlan - With Networking Team
- network/nxos/nxos_user - With Networking Team


## List of things that need unit tests (e.g libraries under module_utils)

## Fixing broken imports
https://github.com/ansible/ansible/blob/devel/test/sanity/import/skip.txt defines a number of files that fail the import test `ansible-test sanity --test import`

These can be attacked one at a time, or a group in a single PR

They are not particularly complex, there are just a lot of them.

## Tracking and fixing instability issues

## dev_guide/testing
- ~~Main pages done~~
- Codecover detail
~ Quickstart page