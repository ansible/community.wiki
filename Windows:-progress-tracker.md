[![GitHub windows issues](https://img.shields.io/github/issues/ansible/ansible/windows.svg?label=issues)](https://github.com/ansible/ansible/issues?q=is:open+is:issue+label:windows)
[![GitHub windows PRs](https://img.shields.io/github/issues-pr/ansible/ansible/windows.svg?label=pull+requests)](https://github.com/ansible/ansible/issues?q=is:open+is:pr+label:windows)
[![Windows agenda](https://img.shields.io/github/issues/detail/last-update/ansible/community/420.svg?label=agenda+update)](https://github.com/ansible/community/issues/420)
[![Windows pinboard](https://img.shields.io/github/issues/detail/last-update/ansible/community/208.svg?label=pinboard+update)](https://github.com/ansible/community/issues/208)

*This document lists a number of open items anyone could help contributing with*

## Ideas / Issues to fix
| Module / Element | Category | Comment |
|---|---|---|
| All | PSLint errors | [list of ignored PSLint issues](https://github.com/ansible/ansible/blob/devel/test/sanity/pslint/ignore.txt)|
| win_acl | Idempotency | jborean93 will work on this in 2.7/2.8 |
| win_dotnet_ngen | Idempotency | |
| win_iis_virtualdirectory | Idempotency | |
| win_iis_website | Idempotency | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| win_owner | Idempotency | jborean93 will work on this in 2.7/2.8 - See comment on [#21385 (comment)](https://github.com/ansible/ansible/pull/21385) |
| win_regmerge | Idempotency | |
| win_robocopy | Idempotency | |
| win_user | Idempotency | |
| win_webipcmd | Idempotency | |
| win_file| diff support | jborean93 will work on this in 2.7/2.8 |
| win_regmerge| diff support | |
| win_diskimage | Integration tests | |
| win_dns_client | Integration tests | |
| win_domain | Integration tests | |
| win_domain_controller | Integration tests | |
| win_file_version | Integration tests | |
| win_iis_virtualdirectory | Integration tests | |
| win_iis_webapplication | Integration tests | |
| win_iis_website | Integration tests | [#25902](https://github.com/ansible/ansible/pull/25902) (@jborean93) |
| win_robocopy | Integration tests | |
| win_webipcmd | Integration tests | |
| win_blockinfile | feature parity with python | vs blockinfile |
| win_copy | feature parity with python | vs copy |
| win_file | feature parity with python | vs file, <br /><ul><li>Managing links [#43060](https://github.com/ansible/ansible/issues/43060)</li><li>Managing file attributes (archive, hidden, ...)</li></ul> |
| win_find | feature parity with python | vs find |
| win_get_url | feature parity with python | vs get_url, **[#39587](https://github.com/ansible/ansible/issues/39587)** |
| win_lineinfile | feature parity with python | vs lineinfile |
| win_template | feature parity with python | vs template |
| win_uri | feature parity with python | vs uri, [#48629](https://github.com/ansible/ansible/issues/48629) |
| win_xml | feature parity with python | vs xml |


## Open Issues
| Issue | Title / Module | Last comment |
|---|---|---|
| [44738](https://github.com/ansible/ansible/issues/44738) |   | 07/07/2019 |
| [44757](https://github.com/ansible/ansible/issues/44757) | win_domain_user | 01/06/2019 |
| [45188](https://github.com/ansible/ansible/issues/45188) | *  win_get_url,*  win_uri | 02/06/2019 |
| [45291](https://github.com/ansible/ansible/issues/45291) | win_iis_website,win_iis_webapppool | 04/06/2019 |
| [45298](https://github.com/ansible/ansible/issues/45298) | win_domain_user | 05/07/2019 |
| [45617](https://github.com/ansible/ansible/issues/45617) | PSRP Doc Request | 07/07/2019 |
| [45869](https://github.com/ansible/ansible/issues/45869) | setup.ps1 module  | 22/04/2019 |
| [45950](https://github.com/ansible/ansible/issues/45950) | win_package | 30/05/2019 |
| [46108](https://github.com/ansible/ansible/issues/46108) | win_chocolatey | 31/05/2019 |
| [46300](https://github.com/ansible/ansible/issues/46300) |   | 10/06/2019 |
| [46540](https://github.com/ansible/ansible/issues/46540) | win_acl | 01/06/2019 |
| [46809](https://github.com/ansible/ansible/issues/46809) | windows_firewall_rule | 16/07/2019 |
| [46952](https://github.com/ansible/ansible/issues/46952) | win_updates | 01/06/2019 |
| [47110](https://github.com/ansible/ansible/issues/47110) | win_updates | 01/06/2019 |
| [47229](https://github.com/ansible/ansible/issues/47229) | win_reboot | 17/05/2019 |
| [47251](https://github.com/ansible/ansible/issues/47251) | win_scheduled_task | 01/06/2019 |
| [47497](https://github.com/ansible/ansible/issues/47497) | win_domain_membership | 07/07/2019 |
| [47653](https://github.com/ansible/ansible/issues/47653) | module: win_domain_user | 01/06/2019 |
| [47707](https://github.com/ansible/ansible/issues/47707) | winrm | 23/11/2018 |
| [47810](https://github.com/ansible/ansible/issues/47810) | win_domain_membership | 01/06/2019 |
| [47813](https://github.com/ansible/ansible/issues/47813) | setup.ps1 | 28/06/2019 |
| [47821](https://github.com/ansible/ansible/issues/47821) | win_chocolatey | 04/06/2019 |
| [48327](https://github.com/ansible/ansible/issues/48327) | win_file | 01/06/2019 |
| [48577](https://github.com/ansible/ansible/issues/48577) | win_copy | 11/06/2019 |
| [48629](https://github.com/ansible/ansible/issues/48629) | win_uri | 01/06/2019 |
| [48660](https://github.com/ansible/ansible/issues/48660) | win_defrag | 27/06/2019 |
| [49567](https://github.com/ansible/ansible/issues/49567) | lib/ansible/plugins/connection/winrm.py | 01/02/2019 |
| [49708](https://github.com/ansible/ansible/issues/49708) | Manage Windows printers | 03/04/2019 |
| [49828](https://github.com/ansible/ansible/issues/49828) | `wait_for_connection` | 09/07/2019 |
| [49837](https://github.com/ansible/ansible/issues/49837) | Fetch module ansible | 07/07/2019 |
| [49874](https://github.com/ansible/ansible/issues/49874) | win_updates | 29/05/2019 |
| [50094](https://github.com/ansible/ansible/issues/50094) | win_font | 31/05/2019 |
| [50407](https://github.com/ansible/ansible/issues/50407) | win_iis_website | 17/05/2019 |
| [50566](https://github.com/ansible/ansible/issues/50566) | win_pagefile | 29/05/2019 |
| [50569](https://github.com/ansible/ansible/issues/50569) | win_find | 03/06/2019 |
| [50585](https://github.com/ansible/ansible/issues/50585) | script. | 05/07/2019 |
| [50601](https://github.com/ansible/ansible/issues/50601) | When condition evaluation, facts gathering | 02/06/2019 |
| [50688](https://github.com/ansible/ansible/issues/50688) | lib/ansible/executor/powershell/become_wrapper.ps1 | 16/01/2019 |
| [50765](https://github.com/ansible/ansible/issues/50765) | win_package | 29/05/2019 |
| [50778](https://github.com/ansible/ansible/issues/50778) | win_package | 02/06/2019 |
| [51032](https://github.com/ansible/ansible/issues/51032) | win_disk_facts | 31/05/2019 |
| [51634](https://github.com/ansible/ansible/issues/51634) | win_scheduled_task | 31/05/2019 |
| [51714](https://github.com/ansible/ansible/issues/51714) | win_updates | 05/06/2019 |
| [51770](https://github.com/ansible/ansible/issues/51770) | win_disk_facts | 02/06/2019 |
| [51865](https://github.com/ansible/ansible/issues/51865) | setup -> win_setup | 16/06/2019 |
| [51967](https://github.com/ansible/ansible/issues/51967) | win_iis_webbinding | 27/06/2019 |
| [52470](https://github.com/ansible/ansible/issues/52470) | win_route | 17/05/2019 |
| [52471](https://github.com/ansible/ansible/issues/52471) | win_route | 07/07/2019 |
| [53127](https://github.com/ansible/ansible/issues/53127) | win_updates | 02/06/2019 |
| [53737](https://github.com/ansible/ansible/issues/53737) | win_user | 30/05/2019 |
| [53847](https://github.com/ansible/ansible/issues/53847) | win_msg integration test | 21/05/2019 |
| [54113](https://github.com/ansible/ansible/issues/54113) | win_unzip | 31/05/2019 |
| [54250](https://github.com/ansible/ansible/issues/54250) | win_service module | 07/07/2019 |
| [54331](https://github.com/ansible/ansible/issues/54331) | win_domain_user | 28/05/2019 |
| [54545](https://github.com/ansible/ansible/issues/54545) | win_get_url | 12/07/2019 |
| [54658](https://github.com/ansible/ansible/issues/54658) | win_uri | 03/06/2019 |
| [54669](https://github.com/ansible/ansible/issues/54669) | win_psmodule, Install-PackageProvider | 05/06/2019 |
| [54723](https://github.com/ansible/ansible/issues/54723) | `win_disk_image` | 03/06/2019 |
| [54784](https://github.com/ansible/ansible/issues/54784) | win_reboot | 03/07/2019 |
| [54896](https://github.com/ansible/ansible/issues/54896) |   | 12/07/2019 |
| [55129](https://github.com/ansible/ansible/issues/55129) | win_nssm | 05/06/2019 |
| [55170](https://github.com/ansible/ansible/issues/55170) | - `win_disk_facts_module` | 07/07/2019 |
| [55734](https://github.com/ansible/ansible/issues/55734) | win_pester | 01/06/2019 |
| [55736](https://github.com/ansible/ansible/issues/55736) | win_pester | 01/06/2019 |
| [55844](https://github.com/ansible/ansible/issues/55844) | win_updates module | 01/06/2019 |
| [55873](https://github.com/ansible/ansible/issues/55873) | `win_chocolatey` | 01/06/2019 |
| [55962](https://github.com/ansible/ansible/issues/55962) | win_dns_client | 08/06/2019 |
| [56051](https://github.com/ansible/ansible/issues/56051) | win_chocolatey | 01/06/2019 |
| [56084](https://github.com/ansible/ansible/issues/56084) | win_scoop | 04/05/2019 |
| [56124](https://github.com/ansible/ansible/issues/56124) |  | 30/05/2019 |
| [56218](https://github.com/ansible/ansible/issues/56218) | win_chocolatey | 02/06/2019 |
| [56221](https://github.com/ansible/ansible/issues/56221) | ansible/lib/ansible/modules/windows/win_psexec.py | 30/05/2019 |
| [56633](https://github.com/ansible/ansible/issues/56633) | `lib/ansible/module/windows` | 31/05/2019 |
| [56712](https://github.com/ansible/ansible/issues/56712) | win_find | 23/05/2019 |
| [56910](https://github.com/ansible/ansible/issues/56910) | win_partition | 22/06/2019 |
| [56961](https://github.com/ansible/ansible/issues/56961) | win_format | 03/06/2019 |
| [57405](https://github.com/ansible/ansible/issues/57405) | win_chocolatey | 05/06/2019 |
| [57607](https://github.com/ansible/ansible/issues/57607) | win_domain,vmware_tools | 10/06/2019 |
| [57753](https://github.com/ansible/ansible/issues/57753) | win_acl | 13/06/2019 |
| [57815](https://github.com/ansible/ansible/issues/57815) | (these are my best guesses),lib/ansible/modules/windows/win_environment.ps1,lib/ansible/modules/windows/win_path.ps1,lib/ansible/plugins/connection/ssh.py,lib/ansible/plugins/shell/powershell.py | 26/06/2019 |
| [57917](https://github.com/ansible/ansible/issues/57917) | win_chocolatey | 16/06/2019 |
| [57974](https://github.com/ansible/ansible/issues/57974) | lib/modules/windows/setup.ps1 | 09/07/2019 |
| [58006](https://github.com/ansible/ansible/issues/58006) | Windows modules. | 19/06/2019 |
| [58044](https://github.com/ansible/ansible/issues/58044) | win_package | 19/06/2019 |
| [58246](https://github.com/ansible/ansible/issues/58246) | win_domain_user | 25/06/2019 |
| [58302](https://github.com/ansible/ansible/issues/58302) | win_format | 03/07/2019 |
| [58415](https://github.com/ansible/ansible/issues/58415) | windows | 02/07/2019 |
| [58463](https://github.com/ansible/ansible/issues/58463) | win_find.ps1 | 27/06/2019 |
| [58497](https://github.com/ansible/ansible/issues/58497) | setup module | 28/06/2019 |
| [58511](https://github.com/ansible/ansible/issues/58511) | win_find.py | 05/07/2019 |
| [58567](https://github.com/ansible/ansible/issues/58567) | `lib/ansible/modules/windows/__init__.py`,`lib/ansible/plugins/action/__init__.py` | 10/07/2019 |
| [58572](https://github.com/ansible/ansible/issues/58572) | win_psrepository | 01/07/2019 |
| [58714](https://github.com/ansible/ansible/issues/58714) | PSRP,lib/ansible/plugins/connection/psrp.py | 07/07/2019 |
| [58763](https://github.com/ansible/ansible/issues/58763) | delegate_to | 05/07/2019 |
| [58919](https://github.com/ansible/ansible/issues/58919) | Chocolatey package split package name from version. | 10/07/2019 |
| [58940](https://github.com/ansible/ansible/issues/58940) | win_domain_group_membership | 10/07/2019 |
| [58958](https://github.com/ansible/ansible/issues/58958) | win_dns_client module | 15/07/2019 |
| [59056](https://github.com/ansible/ansible/issues/59056) | ````,win_updates,```` | 14/07/2019 |
| [59100](https://github.com/ansible/ansible/issues/59100) | - win_nssm,- win_service | 16/07/2019 |

## Pull Requests
| PR | Title / Module | Last comment |
|---|---|---|
| [23775](https://github.com/ansible/ansible/pull/23775) | wait_for_connection,ansible.plugins.connection.accelerate,ansible.plugins.connection.ssh,ansible.plugins.connection.paramiko_ssh,ansible.plugins.connection.winrm | 05/06/2019 |
| [25902](https://github.com/ansible/ansible/pull/25902) | win_iis_website | 30/05/2019 |
| [28365](https://github.com/ansible/ansible/pull/28365) | lib/ansible/modules/windows/win_file.ps1 | 19/06/2019 |
| [29170](https://github.com/ansible/ansible/pull/29170) | powershell/ | 02/06/2019 |
| [31748](https://github.com/ansible/ansible/pull/31748) | win_nssm AppEnvironmentExtra support | 19/06/2019 |
| [32930](https://github.com/ansible/ansible/pull/32930) | Windows Setup Facts | 19/06/2019 |
| [33978](https://github.com/ansible/ansible/pull/33978) |  win_firewall  | 18/06/2019 |
| [34998](https://github.com/ansible/ansible/pull/34998) | win_iis_webapplication | 19/06/2019 |
| [37798](https://github.com/ansible/ansible/pull/37798) | win_disk_facts | 31/05/2019 |
| [40535](https://github.com/ansible/ansible/pull/40535) | ConfigureRemotingForAnsible.ps1 | 15/05/2019 |
| [41002](https://github.com/ansible/ansible/pull/41002) | setup.ps1 | 18/06/2019 |
| [41105](https://github.com/ansible/ansible/pull/41105) | win_service | 18/06/2019 |
| [43574](https://github.com/ansible/ansible/pull/43574) | contrib/inventory/cloudforms.py | 18/06/2019 |
| [43666](https://github.com/ansible/ansible/pull/43666) | lib/ansible/module_utils/powershell/Ansible.ModuleUtils.FileUtil.psm1,lib/ansible/module_utils/powershell/Ansible.ModuleUtils.LinkUtil.psm1,win_stat,win_command,win_shell,win_wait_for | 01/06/2019 |
| [44430](https://github.com/ansible/ansible/pull/44430) | win_file | 05/06/2019 |
| [45521](https://github.com/ansible/ansible/pull/45521) | win_iis_logs,_This is still a work-in-progress_ and I'm open to input on the interface / public methods. | 18/06/2019 |
| [45870](https://github.com/ansible/ansible/pull/45870) | setup module for Windows hosts setup.ps1 | 07/07/2019 |
| [45998](https://github.com/ansible/ansible/pull/45998) | win_iis_webhandler | 22/05/2019 |
| [49524](https://github.com/ansible/ansible/pull/49524) | win_git | 19/06/2019 |
| [49652](https://github.com/ansible/ansible/pull/49652) | connection/aws_ssm | 02/05/2019 |
| [49701](https://github.com/ansible/ansible/pull/49701) | winrm | 05/03/2019 |
| [50417](https://github.com/ansible/ansible/pull/50417) | win_hyperv_guest | 01/07/2019 |
| [50528](https://github.com/ansible/ansible/pull/50528) | win_iis_webapppool | 15/05/2019 |
| [50864](https://github.com/ansible/ansible/pull/50864) | win_package | 29/05/2019 |
| [51595](https://github.com/ansible/ansible/pull/51595) | win_disk_facts | 08/07/2019 |
| [52007](https://github.com/ansible/ansible/pull/52007) | win_updates.py | 27/06/2019 |
| [52211](https://github.com/ansible/ansible/pull/52211) | win_msp | 19/06/2019 |
| [52243](https://github.com/ansible/ansible/pull/52243) | win_domain_membership | 01/06/2019 |
| [52391](https://github.com/ansible/ansible/pull/52391) | win_domain_member.ps1 | 01/06/2019 |
| [52586](https://github.com/ansible/ansible/pull/52586) | win_blockinfile | 31/05/2019 |
| [53115](https://github.com/ansible/ansible/pull/53115) | win_chocolatey | 21/06/2019 |
| [53148](https://github.com/ansible/ansible/pull/53148) | win_find | 05/06/2019 |
| [54334](https://github.com/ansible/ansible/pull/54334) | win_domain_user | 03/06/2019 |
| [54759](https://github.com/ansible/ansible/pull/54759) | win_get_url,win_uri | 15/07/2019 |
| [54965](https://github.com/ansible/ansible/pull/54965) | ansible-test,windows | 05/06/2019 |
| [54966](https://github.com/ansible/ansible/pull/54966) | win_command,win_shell,Ansible.Process.cs,Ansible.ModuleUtils.CommandUtil.psm1 | 12/07/2019 |
| [55013](https://github.com/ansible/ansible/pull/55013) |   | 12/05/2019 |
| [55109](https://github.com/ansible/ansible/pull/55109) | `win_firewall_rule` | 08/07/2019 |
| [56033](https://github.com/ansible/ansible/pull/56033) | win_iis_webapplication | 07/06/2019 |
| [56445](https://github.com/ansible/ansible/pull/56445) | win_service.py | 04/06/2019 |
| [56475](https://github.com/ansible/ansible/pull/56475) | win_compact | 17/06/2019 |
| [56547](https://github.com/ansible/ansible/pull/56547) | windows file and link utils | 29/05/2019 |
| [56677](https://github.com/ansible/ansible/pull/56677) | win_pester | 31/05/2019 |
| [56953](https://github.com/ansible/ansible/pull/56953) | win_domain_group_membership | 23/06/2019 |
| [56966](https://github.com/ansible/ansible/pull/56966) | win_format | 03/06/2019 |
| [56967](https://github.com/ansible/ansible/pull/56967) | win_domain_computer | 28/05/2019 |
| [57577](https://github.com/ansible/ansible/pull/57577) | win_dns_client | 10/06/2019 |
| [57641](https://github.com/ansible/ansible/pull/57641) | win_domain | 10/06/2019 |
| [57661](https://github.com/ansible/ansible/pull/57661) | vmware_tools | 02/07/2019 |
| [57662](https://github.com/ansible/ansible/pull/57662) | winrm,psrp | 11/06/2019 |
| [57804](https://github.com/ansible/ansible/pull/57804) | win_acl | 13/06/2019 |
| [57902](https://github.com/ansible/ansible/pull/57902) | win_defrag.ps1 | 27/06/2019 |
| [58089](https://github.com/ansible/ansible/pull/58089) | win_package.ps1 | 01/07/2019 |
| [58225](https://github.com/ansible/ansible/pull/58225) | win_partition | 05/07/2019 |
| [58234](https://github.com/ansible/ansible/pull/58234) | win_domain_controller | 11/07/2019 |
| [58259](https://github.com/ansible/ansible/pull/58259) | lib/ansible/plugins/connection/ssh.py,lib/ansible/plugins/shell/powershell.py | 09/07/2019 |
| [58331](https://github.com/ansible/ansible/pull/58331) | win_netbios | 03/07/2019 |
| [58383](https://github.com/ansible/ansible/pull/58383) | win_domain_user,_OT side note I just learned, that GitHub does not allow to reopen PRs after you force pushed t the branche._ | 03/07/2019 |
| [58466](https://github.com/ansible/ansible/pull/58466) | win_find.ps1 | 27/06/2019 |
| [58483](https://github.com/ansible/ansible/pull/58483) | modules/windows/setup.ps1 | 11/07/2019 |
| [58600](https://github.com/ansible/ansible/pull/58600) | win_hosts | 01/07/2019 |
| [58611](https://github.com/ansible/ansible/pull/58611) | win_domain_user | 02/07/2019 |
| [58617](https://github.com/ansible/ansible/pull/58617) | win_initialize_disk | 16/07/2019 |
| [58631](https://github.com/ansible/ansible/pull/58631) | modules/win_updates | 02/07/2019 |
| [58680](https://github.com/ansible/ansible/pull/58680) | win_find.ps1 | 05/07/2019 |
| [58681](https://github.com/ansible/ansible/pull/58681) | win_linux_copy | 03/07/2019 |
| [58739](https://github.com/ansible/ansible/pull/58739) | win_get_url.ps1 | 05/07/2019 |
| [58790](https://github.com/ansible/ansible/pull/58790) | [win_pester](https://docs.ansible.com/ansible/latest/modules/win_pester_module.html) | 12/07/2019 |
| [58887](https://github.com/ansible/ansible/pull/58887) | setup.ps1 | 10/07/2019 |
| [58943](https://github.com/ansible/ansible/pull/58943) | win_domain_group_membership .ps1 | 10/07/2019 |
| [59009](https://github.com/ansible/ansible/pull/59009) | ansible-test,powershell | 15/07/2019 |
| [59037](https://github.com/ansible/ansible/pull/59037) | win_find.ps1,win_find.py,win_lineinfile.ps1,win_lineinfile.py,win_wait_for.ps1,win_wait_for.py | 12/07/2019 |
| [59124](https://github.com/ansible/ansible/pull/59124) | `win_hotfix` | 16/07/2019 |