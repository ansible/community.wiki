[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)
[![Windows agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/420.svg?label=agenda+update)](https://github.com/ansible/community/issues/420)
[![Windows pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/208.svg?label=pinboard+update)](https://github.com/ansible/community/issues/208)

*This document lists a number of open items anyone could help contributing with*

## Fixing existing PSLint issues
Take a look at the [list of ignored PSLint issues](https://github.com/ansible/ansible/blob/devel/test/sanity/pslint/ignore.txt).

## Fixing known idempotency issues
Make all Windows modules idempotent and add check-mode !
- [ ] win_acl - jborean93 will work on this in 2.7/2.8
- [ ] win_dotnet_ngen
- [ ] win_iis_virtualdirectory
- [ ] win_iis_website
  [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93)
- [ ] win_owner - jborean93 will work on this in 2.7/2.8
  - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385)
- [ ] win_regmerge
- [ ] win_robocopy
- [ ] win_user
- [ ] win_webipcmd

## Adding diff support to selected modules
Add diff support
- [ ] win_file - jborean93 will work on this in 2.7/2.8
- [ ] win_regmerge

## Adding missing integration tests
Review all integration tests for Windows modules, add missing tests, also see the meeting agenda at [#153 (comment)](https://github.com/ansible/community/issues/153#issuecomment-306452743)

- [ ] win_diskimage
- [ ] win_dns_client
- [ ] win_domain
- [ ] win_domain_controller
- [ ] win_file_version
- [ ] win_iis_virtualdirectory
- [ ] win_iis_webapplication
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93)
- [ ] win_robocopy
- [ ] win_webipcmd

## Ensuring feature parity with python modules
- [ ] win_blockinfile vs blockinfile
- [ ] win_copy vs copy
- [ ] win_file vs file
  - Managing links [#43060](https://github.com/ansible/ansible/issues/43060)
  - Managing file attributes (archive, hidden, ...)
- [ ] win_find vs find
- [ ] win_get_url vs get_url 
  - **[#39587](https://github.com/ansible/ansible/issues/39587)**
    - ~[#19573](https://github.com/ansible/ansible/issues/19573)~ + 
      ~[#19817](https://github.com/ansible/ansible/issues/19817)~ +
      ~[#26464](https://github.com/ansible/ansible/issues/26464)~ +
      ~[#26612](https://github.com/ansible/ansible/issues/26612)~ +
      ~[#50033](https://github.com/ansible/ansible/pull/50033)~ +
      ~[#51986](https://github.com/ansible/ansible/pull/51986)~
- [ ] win_group vs group
- [ ] win_lineinfile vs lineinfile
- [ ] win_stat vs stat
- [ ] win_template vs template
- [ ] win_uri vs uri
  - ~[#36760](https://github.com/ansible/ansible/pull/36760)~ +
    ~[#37104](https://github.com/ansible/ansible/pull/37104)~ +
    [#48629](https://github.com/ansible/ansible/issues/48629)
- [ ] win_user vs user
- [ ] win_xml vs xml

## Open Pull requests status
| PR | Module/element | Activity status |
|---|---|---|
| https://github.com/ansible/ansible/pull/49701 | WinRM: Add read_timeout connection parameters | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/55013 | Update win_firewall_rule.py to include ICMP echo (ping) example | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56033 | win_iis_webapplication: add authentication parameters | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/50528 | allow using --check on win_iis_webapppool module | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/45998 | Add win_iis_webhandler | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/51595 | win_disk_facts: Adds Win32_DiskDrive object to facts  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/50864 | Add msix and appx support to win_package | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56953 | Update win_domain_group_membership.ps1  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56547 | Added Link and IO C# utils | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/25902 | win_iis_website: Add integration tests, check mode and better param support | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56677 | win_pester path behavior changed to match Pester behavior | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/52586 | Add win_blockinfile module | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/52243 | Added if for checking if the OU is existing and to avoid a cryptical  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/43666 | windows: added Ansible.IO c# code to work on paths greater than 260  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/52391 | Refactor win_domain_member.ps1 and change comments | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/55109 | adding group parameter for win_firewall_rule | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/54334 | win_domain_user: add retry logic for null user principal group  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56966 | WIP win_format - Add allocation_unit_size  | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/50417 | win_hyperv_guest: New Windows Hyper-V module | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/54759 | WIP - Windows - Add common util for web requests | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/54965 | WIP - Add unit testing with Pester for PowerShell modules | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/53148 | [WiP] Update the win_find module | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56475 | New Windows Module: win_compact | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56967 | win_domain_computer module: Fix idempotence when name != sam_account_name | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/56445 | win_service recovery actions support | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/57577 | Add full IPv6 support to win_dns_client - Fixes #55962 | Active after Mar 2019 |
| https://github.com/ansible/ansible/pull/38356 | - | Inactive |
| https://github.com/ansible/ansible/pull/23775 | - | Inactive |
| https://github.com/ansible/ansible/pull/43574 | - | Inactive |
| https://github.com/ansible/ansible/pull/32930 | - | Inactive |
| https://github.com/ansible/ansible/pull/32930 | - | Inactive |
| https://github.com/ansible/ansible/pull/40535 | - | Inactive |
| https://github.com/ansible/ansible/pull/41002 | - | Inactive |
| https://github.com/ansible/ansible/pull/45870 | - | Inactive |
| https://github.com/ansible/ansible/pull/41105 | - | Inactive |
| https://github.com/ansible/ansible/pull/45521 | - | Inactive |
| https://github.com/ansible/ansible/pull/33978 | - | Inactive |
| https://github.com/ansible/ansible/pull/31748 | - | Inactive |
| https://github.com/ansible/ansible/pull/29170 | - | Inactive |
| https://github.com/ansible/ansible/pull/28365 | - | Inactive |
| https://github.com/ansible/ansible/pull/34998 | - | Inactive |
| https://github.com/ansible/ansible/pull/49524 | - | Inactive |
| https://github.com/ansible/ansible/pull/52211 | - | Inactive |