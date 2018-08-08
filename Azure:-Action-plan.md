[![Github azure issues](https://img.shields.io/github/issues/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure)
[![Github azure PRs](https://img.shields.io/github/issues-pr/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:azure)

**This document lists actionable items discussed in meetings or on IRC.**

## Community effort (help welcome !)

- Help with [Azure issues](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure) -- *reproduce, interact, fix/close*
- Review [Azure pull-requests](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:azure) -- *review, feedback, test*

## Roadmap
Some higher level goals for Azure and Ansible

#### Ansible 2.7 Planning
Dynamic inventory for VMSS

Enhance existing module for Azure Key Vault

New modules for Web App scenario (Web App, App service plan, CDN)

New module for Route Table

New module for Application Gateway

### Future

New modules for Big Data scenario (HDInsight)



## Easy fixes
Things we think are easy to fix and are good for new people to start looking at

## Individual actions
Current issues/PRs that people are looking at, please include a link and who is working on it

## TODO
Put actions that need to be complete for people to start and do.

## Completed
Here are some of the stuff we have completed recently...

#### Ansible 2.6
azure_rm_resource:Create, update or delete any Azure resource using Azure REST API.

azure_rm_aks: Create, update and delete a managed Azure Container Service (AKS) Instance.

Critical bug fixes for azure networking and VMSS (Virtual Machine Scale Set). 