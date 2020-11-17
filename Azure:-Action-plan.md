[![GitHub azure issues](https://img.shields.io/github/issues/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure)
[![GitHub azure PRs](https://img.shields.io/github/issues-pr/ansible/ansible/azure.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:azure)

**This document lists actionable items discussed in meetings or on IRC.**

## Community effort (help welcome !)

- Help with [Azure issues](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:azure) -- *reproduce, interact, fix/close*
- Review [Azure pull-requests](https://github.com/ansible/ansible/pulls?q=is:open+is:pr+label:azure) -- *review, feedback, test*

## Roadmap
Some higher level goals for Azure and Ansible

#### Ansible 2.8 Planning

New modules: 

- Big data (e.g. HDInsight) 

- Middleware services  (e.g. Redis Cache)

- More networking capabilities (e.g. Peering, CDN)

Key Vault + MSI integration

Dynamic Inventory for VMSS and Availability Set

More integration stories for Ansible + Jenkins and Ansible + Terraform on Azure

## Easy fixes
Things we think are easy to fix and are good for new people to start looking at

## Individual actions
Current issues/PRs that people are looking at, please include a link and who is working on it

## TODO
Put actions that need to be complete for people to start and do.

## Completed

#### Ansible 2.7

Azure Web Apps: Create and configure your Azure Web Apps hosting web applications, REST APIs, and mobile backends using Ansible.

azure_rm_appserviceplan

azure_rm_appserviceplan_facts

azure_rm_webapp

azure_rm_webapp_facts

Azure Traffic Manager: Create and configure Azure Traffic Manager to distribute traffic optimally to services across global Azure regions using Ansible.

azure_rm_trafficmanagerendpoint

azure_rm_trafficmanagerendpoint_facts

azure_rm_trafficmanagerprofile

azure_rm_trafficmanagerprofile_facts

Azure Database: Create and configure an Azure Database for SQL/MySQL/PostgreSQL server using Ansible.

azure_rm_mysqldatabase_facts

azure_rm_mysqlserver_facts

azure_rm_postgresqldatabase_facts

azure_rm_postgresqlserver_facts

azure_rm_sqlfirewallrule

Azure Route: Create and configure your own routes to override Azure's default routing using Ansible.

azure_rm_routetable

azure_rm_routetable_facts

azure_rm_route

Azure Applicate Gateway: Create and configure an Azure Application Gateway to manage web traffic using Ansible.

azure_rm_appgateway

Azure Autoscale: Create and configure Azure autoscale to help applications perform their best when demand changes using Ansible.

azure_rm_autoscale

azure_rm_autoscale_facts

Additional facts module for VM and ACR: Get information about virtual machines or Azure container registry for further configuration using Ansible.

azure_rm_virtualmachine_facts

azure_rm_containerregistry_facts

#### Ansible 2.6
azure_rm_resource:Create, update or delete any Azure resource using Azure REST API.

azure_rm_aks: Create, update and delete a managed Azure Container Service (AKS) Instance.

Critical bug fixes for azure networking and VMSS (Virtual Machine Scale Set). 