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

## Pull requests status
| PR | Module/element | Activity status |
|---|---|---|
| https://github.com/ansible/ansible/pull/38356 | - | Inactive
| https://github.com/ansible/ansible/pull/23775 | - | Inactive
| https://github.com/ansible/ansible/pull/43574 | - | Inactive
| https://github.com/ansible/ansible/pull/32930 | - | Inactive
| https://github.com/ansible/ansible/pull/32930 | - | Inactive
| https://github.com/ansible/ansible/pull/40535 | - | Inactive
| https://github.com/ansible/ansible/pull/41002 | - | Inactive
| https://github.com/ansible/ansible/pull/45870 | - | Inactive
| https://github.com/ansible/ansible/pull/41105 | - | Inactive
| https://github.com/ansible/ansible/pull/45521 | - | Inactive
| https://github.com/ansible/ansible/pull/33978 | - | Inactive
| https://github.com/ansible/ansible/pull/31748 | - | Inactive
| https://github.com/ansible/ansible/pull/29170 | - | Inactive
| https://github.com/ansible/ansible/pull/28365 | - | Inactive
| https://github.com/ansible/ansible/pull/34998 | - | Inactive
| https://github.com/ansible/ansible/pull/49524 | - | Inactive
| https://github.com/ansible/ansible/pull/52211 | - | Inactive
