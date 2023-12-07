[![Lockdown agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/388.svg?label=agenda+update)](https://github.com/ansible/community/issues/388)


THIS PAGE IS OLD and no longer maintained. For questions, please use the [Ansible forum](https://forum.ansible.com/).


# Lockdown Working Group

**INACTIVE, THE INFO BELOW IS IRRELEVANT**

The Lockdown Working group focuses on developing out roles that automate well known security standards. At the moment the principal focus is around hardening via STIG and CIS guidance.

|  Project | Status  |
|---|---|
| RHEL7 STIG  | [![GitHub issues](https://img.shields.io/github/issues/MindPointGroup/RHEL7-STIG.svg)](https://github.com/MindPointGroup/RHEL7-STIG/issues) [![GitHub PRs](https://img.shields.io/github/issues-pr/MindPointGroup/RHEL7-STIG.svg)](https://github.com/MindPointGroup/RHEL7-STIG/issues?q=is:open+is:pr)|
| RHEL7 CIS  | [![GitHub issues](https://img.shields.io/github/issues/MindPointGroup/RHEL7-CIS.svg)](https://github.com/MindPointGroup/RHEL7-CIS/issues) [![GitHub PRs](https://img.shields.io/github/issues-pr/MindPointGroup/RHEL7-CIS.svg)](https://github.com/MindPointGroup/RHEL7-CIS/issues?q=is:open+is:pr)|
| RHEL6 STIG  | [![GitHub issues](https://img.shields.io/github/issues/MindPointGroup/RHEL6-STIG.svg)](https://github.com/MindPointGroup/RHEL6-STIG/issues) [![GitHub PRs](https://img.shields.io/github/issues-pr/MindPointGroup/RHEL6-STIG.svg)](https://github.com/MindPointGroup/RHEL6-STIG/issues?q=is:open+is:pr)|
| Windows 2008R2 MS  STIG | [![GitHub issues](https://img.shields.io/github/issues/MindPointGroup/Windows-2008R2-Member-Server-STIG.svg)](https://github.com/MindPointGroup/Windows-2008R2-Member-Server-STIG/issues) [![GitHub PRs](https://img.shields.io/github/issues-pr/MindPointGroup/Windows-2008R2-Member-Server-STIG.svg)](https://github.com/MindPointGroup/Windows-2008R2-Member-Server-STIG/issues?q=is:open+is:pr)|
| Windows 2012 MS  STIG | [![GitHub issues](https://img.shields.io/github/issues/MindPointGroup/Windows-2012-Member-Server-STIG.svg)](https://github.com/MindPointGroup/Windows-2012-Member-Server-STIG/issues) [![GitHub PRs](https://img.shields.io/github/issues-pr/MindPointGroup/Windows-2012-Member-Server-STIG.svg)](https://github.com/MindPointGroup/Windows-2012-Member-Server-STIG/issues?q=is:open+is:pr)|

## Meetings

Every other Thursday at 4PM UTC on #ansible-lockdown

[Agenda Items](https://github.com/ansible/community/issues?q=is:open+is:issue+label:lockdown)

[Calendar iCal Link](https://raw.githubusercontent.com/ansible/community/master/meetings/ical/lockdown.ics) **(REMOVED)**

[Past Meeting Mintues and Logs](https://meetbot.fedoraproject.org/sresults/?group_id=ansible-lockdown&type=channel)

## Working Group Goals

* Auto-gen documentation per role and aggregate them in a single portal
* Migrate all testing to Molecule
* Support applying roles against containers
* Combine efforts as much as possible with the [Ansible Hardening](https://github.com/openstack/ansible-hardening) and [Compliance as Code](https://github.com/ComplianceAsCode/content) projects
* Collect new ideas (including feature reqeust, issue, scenario, documentation feedback)
* Work together and have fun
* Define action plan and track progress
* Update focus as necessary

## Project Tracking

Project status is tracked and monitored via [Lockdown GitHub Project](https://github.com/ansible/ansible-lockdown/projects/1)

## Leads

* [David Federlein](https://github.com/dfederlein), dfederlein
* [George Nalen](https://github.com/georgenalen), georgenalen
* [James Cassell](https://github.com/jamescassell), jamescassell

## Active Members
TBD

## Contact

* `#ansible-lockdown` IRC channel (refer to the [Communication guide](https://docs.ansible.com/ansible/devel/community/communication.html) for details).
* [ansible-lockdown mailing list](https://groups.google.com/forum/#!forum/ansible-lockdown) on Google Groups.
* For security-related concerns email ansible@mindpointgroup.com. A security concern would be something where the content of a role leads to a vulnerability in the targeted system.
