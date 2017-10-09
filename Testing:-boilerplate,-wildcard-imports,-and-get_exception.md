We're working on enabling two new tests for ansible and upping the coverage on a third to 100%.  In order to get there, we have to make many files pass the tests first.  This page tracks the progress towards the tests passing.  We're using it to coordinate effort so that we don't duplicate effort.

## The files needing changing

When you take one of these, please put your github and irc nick by the directory that you're working on so other people know to coordinate with you if they're going to work on one.  You can also talk to abadger1999 on irc.freenode.net.

Ordered by approximate work, lowest to highest

<b>Key:</b>
* [*]: import * fixes
* [!]: many get_exception fixes
* [i]: a few get_exception fixes
* [b]: Needs to have the boilerplate added and GPL header changed

**Priorities:** import*, get_exception, then boilerplate-only

* network/ios [b]
* network/eos [i][b]
* network/netvisor [b]
* network/aos [!][b]
* network/vyos [i][b]
* network/lenovo [b]
* network/panos [!][b]
* network/junos [i][b]
* network/avi [b]
* network/f5 [b]
* packaging/os [*][i]
* cloud/cloudstack [b]
* cloud/openstack [b]
* contrib   [Not a priority: these will transition to inventory plugins over time]
* cloud/ovirt [b]
* network/cloudengine [i][b]
* network/nxos [b]
* cloud/amazon [b] 
* module_utils [b]

### Currently in progress

* cloud/amazon: wildcard imports: https://github.com/ansible/ansible/pull/31451
* wildcard imports: https://github.com/ansible/ansible/pull/31457
  * cloud/cloudstack
  * network/nxos
  * network/f5
  * get_exception fixes: nxos & f5
* openstack wildcard imports: https://github.com/ansible/ansible/pull/31461
## What work needs doing

### boilerplate

We have an existing boilerplate test that makes sure we have ```from __future__ import absolute_import, division, print_function``` are in every file.  These help with python3 compatibility.  This test did not include modules and module_utils due to most futures needing python-2.6 or greater.  Now that we've dropped compat for 2.4 and 2.5, we want to change the modules and module_utils and enable the boilerplate for them.

We're also changing the GPL header from the verbose, multiline format to a one0line format as part of this.  Although this is optional in the guidelines, it makes a lot of sense for modules and module_utils as it reduces that size of files that have to be shipped across the network to the managed hosts.

The test for this lives in test/sanity/code-smell/boilerplate.sh

### wildcard imports

Wildcard imports like ```from ansible.module_utils.basic import *``` are bad style and cause problems for many static analysis tools.  To take full advantage of pylint, we want to remove wildcard imports from all files.  Due to limitations in our pylint test suite, we have to port all files to not use wildcard imports before we can enable this test.

The test for this lives in test/sanity/code-smell/no-wildcard-import.sh

### remove get_exception

get_exception is a compatibility function we maintain for compatibility with python-2.4 and python-2.5.  Since we now require python-2.6 and above, we want to get rid of get_exception() usage so that we can deprecate the function.

The test for this lives in test/sanity/code-smell/no-get-exception.sh

## How to do the work

* 27 minute asciicast that goes through the process of porting a module: https://asciinema.org/a/131481
* Notes from the tutorial: https://toshio.fedorapeople.org/ansible/cleanup-wildcard.txt

Ask abadger1999 for more information on irc.freenode.net (#ansible-devel is a good channel to ask him)

## Addendum

**Some things have changed since the ascii-cast  Read here for updates**

### 2017-08-03
* There are now three test scripts, one for each of the cleanups.  Remove ported modules from all three.

### 2017-08-02
* Addition to the boilerplate changes:  If there's no existing copyright header, add 
`# Copyright: Ansible Project`
* Use this page to track work and have latest updates to how we're working on these problems.