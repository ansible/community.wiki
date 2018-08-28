[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)

*This document lists the progress of various ongoing cleanup actions*

## Missing idempotency
Make all Windows modules idempotent and add check-mode !
- [ ] win_acl
- [ ] win_chocolatey
- [ ] win_dotnet_ngen
- [ ] win_iis_virtualdirectory
- [ ] win_iis_website
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [x] win_nssm
  [#44755](https://github.com/ansible/ansible/pull/44755) (ksubileau)
- [ ] win_owner
  - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385)
- [ ] win_regmerge
- [ ] win_robocopy
- [ ] win_uri
- [ ] win_user
- [ ] win_webipcmd

## Missing diff support
Add diff support
- [ ] win_file
- [ ] win_regmerge

## Missing integration tests
Review all integration tests for Windows modules, add missing tests, also see the meeting agenda at [#153 (comment)](https://github.com/ansible/community/issues/153#issuecomment-306452743)

- [ ] win_acl (core)  --  jborean93 currently working on tests
  - Waiting on [#22969](https://github.com/ansible/ansible/pull/22969) to be merged before creating tests
  - See [#43054](https://github.com/ansible/ansible/pull/43054)
- [ ] win_diskimage
- [ ] win_dns_client
- [ ] win_domain
- [ ] win_domain_controller
- [ ] win_file_version
- [ ] win_iis_virtualdirectory
- [ ] win_iis_webapplication
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [x] win_nssm
  [#44755](https://github.com/ansible/ansible/pull/44755) (ksubileau)
- [ ] win_robocopy
- [ ] win_webipcmd

## Feature parity with python modules
- [ ] win_copy vs copy
- [ ] win_file vs file
  - [#43060](https://github.com/ansible/ansible/issues/43060)
- [ ] win_find vs find
- [ ] win_get_url vs get_url
  - [#39587](https://github.com/ansible/ansible/issues/39587)
  - ~[#26464](https://github.com/ansible/ansible/issues/26464)~ +
    ~[#26612](https://github.com/ansible/ansible/issues/26612)~
  - See ~[#19573](https://github.com/ansible/ansible/issues/19573)~ + 
    [#19817](https://github.com/ansible/ansible/issues/19817)
- [ ] win_group vs group
- [ ] win_lineinfile vs lineinfile
- [ ] win_stat vs stat
- [ ] win_template vs template
- [ ] win_uri vs uri
  - See ~[#36760](https://github.com/ansible/ansible/36760)~ +
    ~[#37104](https://github.com/ansible/ansible/pull/37104)~
- [ ] win_user vs user