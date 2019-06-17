# VMware ReST HTTPAPI Design Specification

## Overview
This document describes the design philosophy, milestones and objectives to create a VMware ecosystem based on the new ReST API introduced in vSphere 6.x, using the HTTPAPI connection plugin, developed by Ansible's Networking Team. We will be listing all ReST API related requirements. Feel free to edit this page.

## Requirements
* Develop a REST API infrastructure in Ansible for dealing with VMware infrastructure
* Develop guidelines, design specifications with community to drive this effort
* Write documentation for installation and user scenarios for httpapi plugin
* Try to target modules related to Content library, tagging etc. as part of this effort
* Develop a role like network-engine for Ansible VMware
* Unit testing for VMware REST API infrastructure.
* Create a Mock server in Flask or something as `GOVCSIM` does not  support REST APIs

## General
1. GET or queries will default to retrieve multiple objects if the filter specs warrant it.
2. Any other command, such as PUT, POST or DELETE, or any state other than query, such as 'present' or 'absent', will default to assert a single object.
    a. Should the filter specs result in an operand of more than one object, the command will fail.
    b. This behavior can be modified by setting 'allow_multiples' to True on a per-command basis.
3. The new module library will be divided up into sections. Each section will be maintained in its own directory 
    g. Library - manipulate and process libraries and their items. This may not be needed depending on Core coverage
    h. Licensing - manage VMware licensing in vCenter
    i. Network - generic networking tasks
    j. Network.NSX - networking tasks specific to NSX and NSX-T
    k. PCloud - 
    l. Session - manage vCenter sessions 
    m. Stat - managing statistics from vCenter
    n. SRM - modules 
    o. Storage - generic storage tasks, working with datastores and datastore clusters
    p. Storage.ISCSI - storage tasks specific to ISCSI
    q. Storage.VSAN - storage tasks specific to VSAN
    r. vApp - managing vApps
    s. vCD - interfacing with vCloud Director
    t. VM - management of VMs, individually or in groups
    u. VMHost - management of ESXi hosts, individually or in groups
    v. vRO - interfacing with vRealize Orchestrator

## Library
### Core
* Direct implementation of VMware ReST API commands
* Consists of a single vmware_commands module implementing all VMware ReSTful APIs, and individual modules that map, one for one to the VMware ReST items listed in Swagger
### Access
* Administer permissions or grant access to areas of vSphere or vCenter
### Alarm
* Manipulate vCenter Alarms
### Cluster
* Perform cluster-wide operations, such as capacity checking or rolling reboots
### Event
* Manipulate vCenter tasks and events
### Inventory
* Manipulate vCenter inventory, including metadata such as tags
### Library
### Licensing
### Network
### Network.NSX
### PCloud
### Session
### Stat
### SRM
### Storage
### Storage.ISCSI
### Storage.VSAN
### vApp
### vCD
### VM
### VMHost

## Action Items
* ~[Akasurde]: Create a wiki page for collaboration~
* ~[Akasurde]: Push VMware httpapi plugin upstream for review~
* []: Start design specification document for VMware httpapi plugin
* [Paul Knight]: Review this doc and add comments


