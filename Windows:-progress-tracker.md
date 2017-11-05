[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)

*This document lists the progress of various ongoing cleanup actions*

## Missing idempotency
Make all Windows modules idempotent and add check-mode !
- [ ] win_acl
- [ ] win_chocolatey
- [ ] win_dotnet_ngen
- [ ] win_iis_virtualdirectory
- [ ] win_iis_webbinding - in progress (jborean93)
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [ ] win_nssm
- [ ] win_owner
  - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385)
- [ ] win_regmerge
- [ ] win_robocopy
- [ ] win_updates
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
- [ ] win_diskimage
- [ ] win_dns_client
- [ ] win_domain
- [ ] win_domain_controller
- [ ] win_file_version
- [ ] win_iis_virtualdirectory
- [ ] win_iis_webapplication
- [ ] win_iis_webbinding
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [ ] win_nssm  --  [[@dagwieers]] currently working on this
- [ ] win_reboot  --  *This one is tested by win_region, may be sufficient ?*
- [ ] win_robocopy
- [ ] win_updates (core)
- [ ] win_uri  --  dagwieers is currently working on tests
- [ ] win_webipcmd

## Feature parity with python modules
- [ ] copy and win_copy
- [ ] file and win_file
- [ ] find and win_find
- [ ] get_url and win_get_url --
  ~[#26464](https://github.com/ansible/ansible/issues/26464)~ +
  ~[#26612](https://github.com/ansible/ansible/issues/26612)~ ([[@dagwieers]])
  - See ~[#19573](https://github.com/ansible/ansible/issues/19573)~ + 
    [#19817](https://github.com/ansible/ansible/issues/19817)
- [ ] group and win_group
- [ ] lineinfile and win_lineinfile
- [ ] stat and win_stat
- [ ] template and win_template
- [ ] user and win_user
- [ ] xml and win_xml