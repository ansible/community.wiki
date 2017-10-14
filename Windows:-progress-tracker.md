[![Github windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![Github windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)

*This document lists the progress of various ongoing cleanup actions*

## Missing idempotency
Make all Windows modules idempotent and add check-mode !
- [ ] win_acl
- [x] win_acl_inheritance  --
  [#25382](https://github.com/ansible/ansible/pull/25382) (jborean93)
- [ ] win_chocolatey
- [ ] win_dotnet_ngen
- [x] win_firewall_rule  --
  [#23162](https://github.com/ansible/ansible/pull/23162) ([[@dagwieers]])
- [ ] win_iis_virtualdirectory
- [x] win_iis_webapplication  --
  [#26082](https://github.com/ansible/ansible/pull/26082) ([[@dagwieers]])
- [x] win_iis_webapppool  --
  [#25869](https://github.com/ansible/ansible/pull/25869) (jborean93)
- [ ] win_iis_webbinding - in progress (jborean93)
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [x] win_msi  --
  [#26086](https://github.com/ansible/ansible/pull/26086) ([[@dagwieers]])
- [ ] win_nssm  --  [[@dagwieers]] currently working on this
- [ ] win_owner
  - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385)
- [x] win_package  --
  [#27470](https://github.com/ansible/ansible/pull/27470) (jborean93)
- [ ] win_regmerge
- [ ] win_robocopy
- [ ] win_scheduled_task  --
  ~[#22611](https://github.com/ansible/ansible/pull/22611) ([[@dagwieers]])~
  - Still not idempotent (e.g. change in arguments does not trigger a change)
- [x] win_share  --
  [#25691](https://github.com/ansible/ansible/pull/25691) (jborean93)
- [x] win_unzip  --
  [#25335](https://github.com/ansible/ansible/pull/25335) ([[@dagwieers]])
- [ ] win_updates
- [ ] win_uri
- [ ] win_user
- [ ] win_webipcmd

## Missing diff support
Add diff support
- [ ] win_file
- [x] win_firewall_rule
- [x] win_lineinfile
- [ ] win_regmerge

## Missing integration tests
Review all integration tests for Windows modules, add missing tests, also see the meeting agenda at [#153 (comment)](https://github.com/ansible/community/issues/153#issuecomment-306452743)

- [ ] win_acl (core)  --  jborean93 currently working on tests
  - Waiting on [#22969](https://github.com/ansible/ansible/pull/22969) to be merged before creating tests
- [x] win_acl_inheritance (core)  --
  [#25382](https://github.com/ansible/ansible/pull/25382) (jborean93)
- [x] win_chocolatey  --
  [#21930](https://github.com/ansible/ansible/pull/21930) ([[@dagwieers]])
- [ ] win_diskimage
- [ ] win_dns_client
- [ ] win_domain
- [ ] win_domain_controller
- [x] win_domain_membership~
- [x] win_dotnet_ngen~
- [x] win_environment  --
  [#25064](https://github.com/ansible/ansible/pull/25064) (jborean93)
- [ ] win_file_version
- [x] win_firewall  --
  [#25127](https://github.com/ansible/ansible/pull/25127) ([[@dagwieers]])
- [x] win_firewall_rule  --
  [#23162](https://github.com/ansible/ansible/pull/23162) ([[@dagwieers]])
- [ ] win_iis_virtualdirectory
- [ ] win_iis_webapplication
- [x] win_iis_webapppool  --
  [#25869](https://github.com/ansible/ansible/pull/25869) ([[@dagwieers]])
- [ ] win_iis_webbinding
- [ ] win_iis_website  --
  [#25902](https://github.com/ansible/ansible/pull/25902) (jborean93)
- [x] win_msg  --
  [#26126](https://github.com/ansible/ansible/pull/26126) ([[@dagwieers]])
- [ ] win_nssm  --  [[@dagwieers]] currently working on this
- [x] win_owner  --
  [#25088](https://github.com/ansible/ansible/pull/25088) (jborean93)
- [x] win_psexec  --
  [#23422](https://github.com/ansible/ansible/pull/23422) ([[@dagwieers]])
- [ ] win_reboot  --  *This one is tested by win_region, may be sufficient ?*
- [ ] win_robocopy
- [x] win_say  --
  [#26089](https://github.com/ansible/ansible/pull/26089) ([[@dagwieers]])
- [x] win_scheduled_task  --
  [#22833](https://github.com/ansible/ansible/pull/22833) ([[@dagwieers]])
- [x] win_share (core)  --
  [#25691](https://github.com/ansible/ansible/pull/25691) (jborean93)
- [x] win_tempfile  --
  [#25069](https://github.com/ansible/ansible/pull/25069) (jborean93)
- [x] win_timezone  --
  [#25284](https://github.com/ansible/ansible/pull/25284) ([[@dagwieers]])
- [x] win_unzip  --
  [#25335](https://github.com/ansible/ansible/pull/25335) ([[@dagwieers]])
- [ ] win_updates (core)
- [ ] win_uri  --  dagwieers is currently working on tests
- [ ] win_webipcmd

## Feature parity with python modules
- [x] command and win_command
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
- [x] ping and win_ping  --
  [#26028](https://github.com/ansible/ansible/pull/26028) ([[@dagwieers]])
- [x] shell and win_shell
- [ ] stat and win_stat
- [x] tempfile and win_tempfile --
  [#21623](https://github.com/ansible/ansible/pull/21623) ([[@dagwieers]])
- [ ] template and win_template
- [x] uri and win_uri  --
  [#25373](https://github.com/ansible/ansible/pull/25373) ([[@dagwieers]])
- [ ] user and win_user
- [x] wakeonlan and win_wakeonlan
  [#26232](https://github.com/ansible/ansible/pull/26232) ([[@dagwieers]])
- [ ] xml and win_xml