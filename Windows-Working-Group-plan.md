# ANSIBLE WINDOWS COMMUNITY PLAN

More information regarding the Windows Working Group is available from: https://github.com/ansible/community/tree/master/sig-windows

**This page needs to be reformatted and merged with https://github.com/ansible/community/issues/153**

## MODULE DEVELOPMENT
- Good sources of info for picking up powershell
- Thoughts on good practices for module writing (e.g. coding standard 
  https://github.com/ansible/community/issues/153#issuecomment-291019646
- ~Select a Windows reference module (win_environment) https://github.com/ansible/ansible/issues/20505~
- Document how to debug now that KEEP_REMOTE_FILES no longer works (or Matt might be working on fixing this?)
- Consider moving the ConfigureRemotingForAnsible.ps1 into a proper PS module which we could publish on the Powershell Gallery? That would allow us to break it down into manageable chunks and would also ease setup for nodes on PSv5 and higher (with access to the gallery). We'd need a very simple CI pipeline for this.
  - `Install-module AnsibleSystemPrep -force;invoke-ansiblesystemprep`
- CI testing on Windows 10 and Windows 2016 !

## DOCUMENTATION
- Ansible Windows Powershell 'cookbook' / 1 liners
  - Would be great to capture some community experience as there are some things that are neatly achieved using a little powershell that don't necessarily have exact equivalents.  
  - For example this trick for importing a .pfx certificate into Window's certificate store: https://github.com/ansible/ansible/issues/14387#issuecomment-271366101
  - I guess making into a galaxy role is always an option but might be overkill for simple 1-liners like the above.

- Decent Examples for Windows Usage on Document Page, when i started with Ansible(working in mostly windows company) we where pretty much building always our on module stuff because the aviable Galaxyroles and Modules are not feature complete or extreme buggy.
  - Would help if someone will tell me where to put, we are in the same situation that most stuff avil not realy works for us, and we building custom roles and so on(@daBONDi)

- Maybe a community wiki for it, mostly stuff for windows is shooting out a ps command to the host and there are not really feature complete roles for it, i always found something really annoying missing.

- Mutually reference Windows and non-Windows modules in their documentation
https://github.com/ansible/ansible/pull/25482 (dagwieers)


## MODULE CLEAN UP
- Bug/PR triage (lots of bugs are waiting for feedback or PRs for review)
  - ~All open issues in ansible-modules-core and ansible-modules-extras have been reviewed, closed or migrated to ansible/ansible~
  - Open issues/PRs in ansible/ansible keep growing steadily :-(
    - From my PoV the Issues are not getting closed, we need more ppl with Rights to close issues, every time i got some sparetime i scan trough it but cannot find anything i could work on :-), most of them Open and waiting for answers of the issuer (@daBONDi)
    - Agreed, there are a lot of older issues that either are not relevant anymore or duplicated issues, probably need a cleanup at some point.

- Improve module_utils/powershell.ps1
  - ~Implement -type "dict" and -type "omap" (and use it for win_nssm)  -->  Deferred~
  - Bring it more in line with the Python library
    - failifempty -> required
    - validateset -> choices
    - add no_log option

- Make all Windows modules idempotent and add check-mode !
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

- Add diff support
  - win_file
  - ~win_firewall_rule~
  - ~win_lineinfile~
  - win_regmerge

- Review all integration tests for Windows modules, add missing tests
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
  - win_iis_webapppool  --  PR for tests - https://github.com/ansible/ansible/pull/25869 (jborean93)
  - win_iis_webbinding
  - win_iis_website -- PR for tests https://github.com/ansible/ansible/pull/25902 (jborean93)
  - win_msg :-)
  - win_nssm
  - ~win_owner  --  https://github.com/ansible/ansible/pull/25088 (jborean93)~
  - ~win_psexec  --  https://github.com/ansible/ansible/pull/23422 (dagwieers)~
  - win_reboot  --  *This one is tested by win_region, may be sufficient ?*
  - win_robocopy  --  https://github.com/ansible/ansible/pull/25410 (dagwieers)
  - win_say :-)
    - Somewhat tricky to integration test I think
    - Get a microphone in AWS and record sounds from the servers :)
  - win_scheduled_task  --  https://github.com/ansible/ansible/pull/22833 (dagwieers)
  - win_share (core)  --  https://github.com/ansible/ansible/pull/25691 (jborean93)
  - ~win_tempfile  --  https://github.com/ansible/ansible/pull/25069 (jborean93)~
  - ~win_timezone  --  https://github.com/ansible/ansible/pull/25284 (dagwieers)~
  - win_unzip  --  PR for tests - https://github.com/ansible/ansible/pull/25335 (dagwieers)
  - win_updates (core)
  - win_uri  --  dagwieers is currently working on tests
  - win_webipcmd

- Feature parity with python modules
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


## ROLE CLEANUP

- Windows role by popularity: https://galaxy.ansible.com/list#/roles?tags=windows&autocomplete=Windows&order=-download_count,name


## THE FUTURE

- What do we do for Group Policies ?
- How about a library of registry keys to modify Windows system settings ? -- ~https://github.com/ansible/ansible/pull/20992#issuecomment-277385149~
- ~Running Ansible on Windows (WSL) as control master~
- Using SSH as a transport for Windows
- Using Powershell on Unix/Linux (for DSC resources)
- DSC-based modules
  - Ship ~win_dsc5, win_lcm,~ win_oneget as default, but need a little rewrite  -- ~https://github.com/ansible/ansible/pull/24872~
  - There should be very little reason to adjust the LCM since the *-DscResrouce cmdlets no longer requires it
DSC Module to Execute a Hole configuration, so you could jinja2 a dsc config out and execute it on the client
  - Focus on DSC i think it will be a good call because looks like microsoft is forcing it,  with current Powershell Integration in Ansible, is like writing a DSC Resource on its own for Ansible, maybe make a strong Support for DSC
What i found out, also most DSC Modules are also buggy as hell, and need constant fixing. And the NDA Stuff on Github for this Microsoft DSC Modules, also don't help them, but the Ecosystem is surly a GOTO.(@daBONDi]