[![Github azure issues](https://img.shields.io/github/issues/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure)
[![Github azure PRs](https://img.shields.io/github/issues-pr/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:azure)

**This document lists actionable items discussed in meetings or on IRC.**

## Community effort (help welcome !)

- Help with [Azure issues](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure) -- *reproduce, interact, fix/close*
- Review [Azure pull-requests](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:azure) -- *review, feedback, test*

## Easy fixes
Things we think are easy to fix and are good for new people to start looking at

## Individual actions
Current issues/PRs that people are looking at, please include a link and who is working on it

* azure_rm_virtualmachine
    * https://github.com/ansible/ansible/pull/32535 - @yuwzho Add Available set associate support
    * https://github.com/ansible/ansible/pull/32984 - @duckie Support managing instances with custom images
* azure_rm_managed_disk
    * https://github.com/ansible/ansible/pull/32711 - @yuwzo Enable attach/detach data disk to existing VM
* azure_rm_securitygroup
    * ~~https://github.com/ansible/ansible/pull/32614 - @yuwzo Update source_address_prefix~~
* azure_rm_networkinterface
    * https://github.com/ansible/ansible/pull/32882 - @yuwzho Support multiple IP configurations
* azure_rm_acr
    * https://github.com/ansible/ansible/pull/32336 - @yaweiw New module
* azure_rm_aci
    * https://github.com/ansible/ansible/pull/32025 - @zikalino New module
* azure_rm_sql_servers
    * https://github.com/ansible/ansible/pull/33077 - @zikalino New module
* azure_rm_keyvault
    * https://github.com/ansible/ansible/pull/32756 - @tripdubroot New module
* azure_rm_image
    * https://github.com/ansible/ansible/pull/32589 - @yuwzho New module
    * https://github.com/ansible/ansible/pull/32403 - @elaurijssens New module (use this for corresponding facts module)

## TODO
Put actions that need to be complete for people to start and do.

## Roadmap
Some higher level goals for Azure and Ansible

## Completed
Here are some of the stuff we have completed recently...