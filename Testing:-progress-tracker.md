[![Github test issues](https://img.shields.io/github/issues/ansible/ansible/test.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:test)
[![Github test PRs](https://img.shields.io/github/issues-pr/ansible/ansible/test.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:test)

*This document lists the progress of various ongoing cleanup actions*

At a high level this falls into

* Fix existing issues identified by existing tests (listed in skip/ignore files)
* Add more test
* Improve test Stability

# Fix issues identified by existing tests

## validate-modules
List: `test/sanity/validate-modules/ignore.txt`

### How to fix
Remove entry from file, run:
`ansible-test sanity --test validate-modules nameofmodule`

Review issue against [documenting modules](http://docs.ansible.com/ansible/devel/dev_guide/developing_modules_documenting.html)


## Window's pslint
List: `test/sanity/pslint/ignore.txt`

### How to fix
FIXME


## pylint
List: `test/sanity/pylint/ignore.txt`

### How to fix
Remove entry from ignore list
`ansible-test sanity --test pylint nameofmodule`



## Fixing broken imports
List: [test/sanity/import/skip.txt](https://github.com/ansible/ansible/blob/devel/test/sanity/import/skip.txt) defines a number of files that fail the import test `ansible-test sanity --test import`.

These can be attacked one at a time, or a group in a single PR.

They are not particularly complex, there are just a lot of them.

Progress is tracked down here: https://public.etherpad-mozilla.org/p/ansible-fixing-broken-import.

### An example (discussed [here](https://meetbot.fedoraproject.org/ansible-meeting/2017-07-13/testing_working_group.2017-07-13-17.02.log.html)):
```
$ ansible-test sanity --python 2.7 --tox --test import
[...]
ERROR: Found 1 import issue(s) on python 2.7 which need to be resolved:
ERROR: lib/ansible/modules/cloud/amazon/cloudformation.py:259:0: ImportError: No module named utils.hashing
```

`cloudformation` module imports something from outside `module_utils`: 
```
lib/ansible/modules/cloud/amazon/cloudformation.py:259:from ansible.utils.hashing import secure_hash_s
```
it probably works for most people because they run the `cloudformation` module on their local host where ansible is installed. If you ran the module on a remote host without ansible it would fail.

Therefore `ansible.utils.hashing.secure_hash_s` needs to be copied to `module_utils` or the `cloudformation` module itself. Since `ansible.utils.hashing.secure_hash_s` is only used by `cloudformation` module, it might be better to copy the code to the `cloudformation` module.

Note that `module_utils` source code is BSD licensed and `ansible.utils.hashing.secure_hash_s` is GPL licensed: the consent of all authors of `ansible.utils.hashing.secure_hash_s` must be checked. In practice an email (with complete headers) is one way to get consent, we have started to use acceptance on a Github ticket for that purpose as well.

## Testing: boilerplate, wildcard imports, and get_exception

Tracking three cleanups to the code here: https://github.com/ansible/community/wiki/Testing:-boilerplate,-wildcard-imports,-and-get_exception

Once clean we'll be able to enable test coverage for all three of them.

# Increasing test coverage

## List of important modules that don't have integration tests

Generated using:
`sqlite> select m.namespace || '/' || m.module from modules m join module_coverage mc on m.module = mc.module where m.supported_by == 'core' and m.namespace != 'windows' and mc.coverage == 0 and mc.lines > 4 order by m.module;`

- utilities/logic/async_status
- packaging/os/rhn_channel - [#26841](https://github.com/ansible/ansible/pull/26841) add unit tests (merged)
- packaging/os/rhn_register - [#26878](https://github.com/ansible/ansible/pull/26878) adds unit tests (merged)
- system/iptables - [#30762](https://github.com/ansible/ansible/pull/30762) adds unit tests (merged)
- network/eos/eos_facts - With Networking Team
- network/eos/eos_vlan - With Networking Team
- network/eos/eos_vrf - With Networking Team
- network/ios/ios_facts - With Networking Team
- network/junos/junos_interface - With Networking Team
- network/junos/junos_system - With Networking Team
- network/junos/junos_user - With Networking Team
- network/junos/junos_vlan - With Networking Team
- network/nxos/nxos_user - With Networking Team


# Improve test stability

## Tests to update to stop using requirements.txt
- filters ( `json_query` -> `jmespath`  )
- expect ( `expect` )
- htpasswd ( `passlib` )
- user ( `passlib` on OSX )
- password_hash ( `passlib` on OSX )


## Pythons' SimpleHTTPServer timeout
It appears that this is occasionally timing out.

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


## List of things that need unit tests (e.g libraries under module_utils)

                                                                 

## Tracking and fixing instability issues

## dev_guide/testing
- ~~Main pages done~~
- Codecover detail
~ Quickstart page

