*This document lists the progress of various ongoing cleanup actions*

## Missing idempotency
Make all Windows modules idempotent and add check-mode !
- win_acl
- ~win_acl_inheritance  --  https://github.com/ansible/ansible/pull/25382 (jborean93)~
- win_chocolatey
- win_dotnet_ngen
- ~win_firewall_rule  --  https://github.com/ansible/ansible/pull/23162~
- win_iis_virtualdirectory
- win_iis_webapplication
- win_iis_webapppool  --  https://github.com/ansible/ansible/pull/25869 (jborean93)
- win_iis_webbinding
- win_iis_website  --  https://github.com/ansible/ansible/pull/25902 (jborean93)
- win_msi
- win_nssm
- win_owner
  - See comment on https://github.com/ansible/ansible/pull/21385
- win_package  --  https://github.com/ansible/ansible/pull/25398 (dagwieers)
- win_regmerge
- win_robocopy  --  https://github.com/ansible/ansible/pull/25410 (dagwieers)
- ~win_scheduled_task  --  https://github.com/ansible/ansible/pull/22611 (dagwieers)~
- win_share  --  PR for idempotency/checkmode- https://github.com/ansible/ansible/pull/25691 (jborean93)
- win_unzip  --  checkmode: https://github.com/ansible/ansible/pull/25335 (dagwieers)
- win_updates
- win_uri
- win_user
- win_webipcmd

## Missing diff support
Add diff support
- win_file
- ~win_firewall_rule~
- ~win_lineinfile~
- win_regmerge

## Missing integration tests
Review all integration tests for Windows modules, add missing tests
- win_acl (core)  --  jborean93 currently working on tests
  - Waiting on https://github.com/ansible/ansible/pull/22969 to be merged before creating tests
- ~win_acl_inheritance (core)  --  https://github.com/ansible/ansible/pull/25382 (jborean93)~
- ~win_chocolatey  --  https://github.com/ansible/ansible/pull/21930 (dagwieers)~
- win_diskimage
- win_dns_client
- win_domain_controller
- win_domain_membership
- win_domain
- win_dotnet_ngen
- ~win_environment  --  https://github.com/ansible/ansible/pull/25064 (jborean93)~
- win_file_version
- ~win_firewall  --  https://github.com/ansible/ansible/pull/25127 (dagwieers)~
- ~win_firewall_rule  --  https://github.com/ansible/ansible/pull/23162 (dagwieers)~
- win_iis_virtualdirectory
- win_iis_webapplication
- win_iis_webapppool  --  https://github.com/ansible/ansible/pull/25869 (jborean93)
- win_iis_webbinding
- win_iis_website -- https://github.com/ansible/ansible/pull/25902 (jborean93)
- win_msg :-)
- win_nssm
- ~win_owner  --  https://github.com/ansible/ansible/pull/25088 (jborean93)~
- ~win_psexec  --  https://github.com/ansible/ansible/pull/23422 (dagwieers)~
- win_reboot  --  *This one is tested by win_region, may be sufficient ?*
- win_robocopy  --  https://github.com/ansible/ansible/pull/25410 (dagwieers)
- win_say :-)
  - Somewhat tricky to integration test I think
  - Get a microphone in AWS and record sounds from the servers :)
  - Actually even if there was just a capabilities check (which would fail in AWS) you could have a test which at least demonstrates how it behaves on hardware without sound capabilties.
- win_scheduled_task  --  https://github.com/ansible/ansible/pull/22833 (dagwieers)
- win_share (core)  --  https://github.com/ansible/ansible/pull/25691 (jborean93)
- ~win_tempfile  --  https://github.com/ansible/ansible/pull/25069 (jborean93)~
- ~win_timezone  --  https://github.com/ansible/ansible/pull/25284 (dagwieers)~
- win_unzip  --  https://github.com/ansible/ansible/pull/25335 (dagwieers)
- win_updates (core)
- win_uri  --  dagwieers is currently working on tests
- win_webipcmd

## Feature parity with python modules
- ~command and win_command~
- copy and win_copy
- file and win_file
- find and win_find
- get_url and win_get_url
  - https://github.com/ansible/ansible/issues/19573
  - https://github.com/ansible/ansible/issues/19817
- group and win_group
- lineinfile and win_lineinfile
- ping and win_ping  --  https://github.com/ansible/ansible/pull/26028
- ~shell and win_shell~
- stat and win_stat
- ~tempfile and win_tempfile~
- template and win_template
- ~uri and win_uri  --  https://github.com/ansible/ansible/pull/25373~
- user and win_user