# Dag Wieers
*Freelance Open Source consultant, mostly doing Ansible these days*

- **Email:** dag@wieers.com
- **Github:** [@dagwieers](https://github.com/dagwieers)
- **IRC:** dag/Freenode

## Personal TODO list
- Add integration tests for mail module (needs a way to send and test emails)
- Implement "this" variable with task result in task context --
  [proposals/#74](https://github.com/ansible/proposals/issues/74)
  [#30957](https://github.com/ansible/ansible/pull/30957)
- Refactor win_nssm -- *Windows WG*
- Implement platform-independent reboot action plugin
- Get rid of PEP8 ignore list -- *ongoing*
- ~Implement Github badges for Ansible community pages~ --
  [badges#1020](https://github.com/badges/shields/pull/1020)
- Implement yaml2ical for one-off events and merged ical calendars -- *Community WG*
- Automated virtualized VCSA and ESXi installation -- *VMware WG*
- Implement Cisco listify Jinja2 filter (transform nested dicts into a list of dicts) -- *Network WG*
- Implement vcenter_folder -- *VMware WG*
- Get sleep action plugin accepted upstream --
  [#26889](https://github.com/ansible/ansible/pull/26889)
- Make WinRM more resilient to issue, ie Connection Refused, HTTP 500 --
  [pywinrm#174](https://github.com/diyan/pywinrm/pull/174/) *Windows WG*
- ~New mail callback plugin to escalate playbook failures~
- Implement vcenter_host_ntp to work on standalone ESXi servers
- Implement vmware_guest_boot (old vmware_boot from ansible-provisioning)
- Implement imc_facts and imc_boot modules (ansible-provisioning)
- ~Review datacenter.aci-model role~

## Working Group involvement
- Community
- Networking/ACI
- VMware
- Windows